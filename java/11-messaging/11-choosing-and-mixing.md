# 第 11 章：選型與混用

<!-- toc -->

[← 回到本站目錄](README.md)

<details>
<summary>本章目錄</summary>

- [11.1 學習目標](#111-學習目標)
- [11.2 完整決策表 ★★★](#112-完整決策表-)
- [11.3 什麼場景 RabbitMQ 明顯省事](#113-什麼場景-rabbitmq-明顯省事)
- [11.4 什麼場景非 Kafka 不可](#114-什麼場景非-kafka-不可)
- [11.5 同一個專案裡兩個都用](#115-同一個專案裡兩個都用)
- [11.6 從 RabbitMQ 遷到 Kafka 要付多少錢](#116-從-rabbitmq-遷到-kafka-要付多少錢)
- [11.7 什麼時候兩個都不要用 ★★★](#117-什麼時候兩個都不要用-)
- [11.8 常見誤區](#118-常見誤區)
- [11.9 本站小結](#119-本站小結)
- [11.10 結業](#1110-結業)

</details>

<!-- /toc -->

> **前十一章教你怎麼用。這一章教你怎麼決定用不用、用哪一個。**
>
> [00 章 0.4.4](./00-course-map-why-message-queue.md) 給過一張很小的表，並且欠了一句：
>
> > 📌 **這張表在 11 章會擴充成完整的決策表**（加上維運成本、團隊熟悉度、既有系統）。
>
> **這一章還這筆帳** —— 而且擴充的部分不是憑感覺寫的，
> 是十一章下來累積的實測數字。
>
> ---
>
> **三個這一章新量的東西**：
>
> **一、事後才加的第三個消費者。**
> 00 章那張表說「新消費者可以補跑歷史，RabbitMQ 做不到」。
> 11.4.1 實測：同樣送 100 則、同樣事後加第三個訂閱者 ——
> **RabbitMQ 的新佇列收到 `0` 則，Kafka 的新 group 收到 `100` 則**，
> 而差別只在 `auto.offset.reset` 那一個字串。
>
> **二、⚠️ 路由這件事，RabbitMQ 也沒有你想的那麼贏。**
> 11.3.2 實測：「VIP 專線」這種**路由鍵表達得出來**的條件，
> RabbitMQ **白讀 0%**、Kafka **白讀 97.5%**。
> 但「金額 > 10 萬」這種**要看 payload** 的條件，
> **RabbitMQ 白讀 82.4%、Kafka 白讀 87.5%** —— 兩邊都輸。
>
> **三、⚠️ 本章最重要的一節：什麼時候兩個都不要用。**
> [00 章 0.5.6](./00-course-map-why-message-queue.md) 說
> 「如果一張表加一個輪詢能解決，就用那個」。
> 11.7 把那句話的邊界量出來：
> 那張表**每秒 6,000 則**（MQ 是 27,000 與 118,000），
> **但它真正的代價不是吞吐，是延遲** ——
> `fixedDelay = 5000` 的 p50 是 **2,250 ms**，而 RabbitMQ 是 **2 ms**。

---

## 11.1 學習目標

完成本章後，你應該可以：

- 用一張十二個面向的表做選型，而且**每一格都說得出實測數字**（11.2.1）。
- 對一個新需求走完三步驟決策流程，並**寫出一份說得出代價的選型文件**（11.2.4 ～ 11.2.6）。
- 說出「維運成本」具體包含哪幾件事，以及它為什麼常常是決定性的那一項（11.2.2）。
- 說出三個「RabbitMQ 明顯省事」的場景，並解釋省在哪裡（11.3）。
- ⚠️ 說出 RabbitMQ 的路由**贏在哪裡、不贏在哪裡**（11.3.2）。
- 說出三個「非 Kafka 不可」的場景，並解釋為什麼 RabbitMQ 做不到（11.4）。
- 設計一個兩者共存的架構，並說出切分的原則與橋接器的三個代價（11.5）。
- 估算「從 RabbitMQ 遷到 Kafka」的成本，並說出**哪些不用付、哪六筆一定要付**（11.6）。
- ⚠️ 判斷一個需求**該不該用 MQ**，並說得出「一張表 + 一個輪詢」的吞吐與延遲上限（11.7）。
- 說出這一站十二章的主線（11.9）。

---

## 11.2 完整決策表 ★★★

### 11.2.1 十二個面向

[00 章 0.4.4](./00-course-map-why-message-queue.md) 那張表有六列，
而且每一列的理由都只有一句話。**這是完整版**，每一格都連到本站量過的數字。

| # | 面向 | RabbitMQ | Kafka | 出處 |
|---|---|---|---|---|
| ① | **語意** | 派工：做完就消失 | 事實：寫進去就留著 | [00 章 0.4](./00-course-map-why-message-queue.md) |
| ② | **順序** | ⚠️ `concurrency > 1` → **49% 訂單最終狀態錯** | ✅ 同 key 同分區 → **0 / 200 錯** | [05 章 5.5.2](./05-rabbitmq-reliability.md) / [07 章 7.3.2](./07-kafka-basics-and-producer.md) |
| ③ | **全域順序的價碼** | 單一活躍消費者（吞吐鎖死在一條執行緒） | 消費端 **78 vs 387 則/秒**，而且⚠️ **失去水平擴充** | [05 章 5.5.5](./05-rabbitmq-reliability.md) / [07 章 7.4.3](./07-kafka-basics-and-producer.md) |
| ④ | **擴容** | ✅ **一個佇列可以掛任意多個消費者，沒有「分區數」這種上限** | ⚠️ **卡在分區數**（`concurrency=8` / 6 分區 → 只有 6 條在做事） | [08 章 8.2.1、8.6.1](./08-kafka-consumer-group-and-offset.md) |
| ⑤ | **路由** | ✅ binding，**「路由鍵表達得出來」的條件白讀 0%** | ❌ 沒有路由，**白讀 97.5%** | **11.3.2** |
| ⑥ | **扇出 + 事後補歷史** | ❌ **新佇列收到 0 則** | ✅ **新 group 收到 100 則** | **11.4.1** |
| ⑦ | **重放** | ⚠️ 手動搬，搬的過程中可能消失 | ✅ **改一個數字**，還能用影子 group 先試跑 | [06 章 6.2.4](./06-rabbitmq-retry-delay-and-cluster.md) / [08 章 8.7](./08-kafka-consumer-group-and-offset.md) |
| ⑧ | **延遲訊息** | ⚠️ TTL + DLX（**head-of-line blocking：延遲 1 秒的等了 8,044 ms**）或外掛 | ❌ **沒有。要自己做時間輪** | [06 章 6.4](./06-rabbitmq-retry-delay-and-cluster.md) |
| ⑨ | **毒藥訊息** | ✅ DLX **一行**（11,191 次 → 1 次） | ⚠️ **自己寫**（[10 章](./10-error-handling-and-observability.md) 一整節） | [06 章 6.2](./06-rabbitmq-retry-delay-and-cluster.md) / [10 章 10.2](./10-error-handling-and-observability.md) |
| ⑩ | **改拓撲 / 改形狀** | ⚠️ 改佇列參數 → **整批宣告一起死、卡 12 秒** | ⚠️ 加分區 → **67% 的 key 搬家**，而且 producer 還用舊分區數送 5 分鐘 | [04 章 4.6.1](./04-rabbitmq-basics-and-topology.md) / [07 章 7.7](./07-kafka-basics-and-producer.md) |
| ⑪ | **消費者當掉多久被發現** | ✅ `unacked` 立刻回 `ready`；⚠️ **但「凍住」要 180 秒** | ⚠️ **8,134 ms**（`session.timeout.ms`） | [05 章 5.7](./05-rabbitmq-reliability.md) / [08 章 8.5.4](./08-kafka-consumer-group-and-offset.md) |
| ⑫ | **吞吐**（本站環境、單一消費者） | **約 27,000 則/秒** | **約 118,000 則/秒** | **11.7.1** |

⚠️ **④ 與 ② 要一起看**，因為它們是同一個取捨的兩面：

> **RabbitMQ 用「放棄順序」換到「無上限的擴容」。**
> **Kafka 用「綁死在分區數」換到「同 key 有序」。**
>
> 這不是誰比較好 —— 是**同一個物理限制的兩種解法**。
> [06 章 6.12](./06-rabbitmq-retry-delay-and-cluster.md) 已經指出：
> 在 RabbitMQ 上認真解決順序問題（`x-consistent-hash` 分片），
> **你做出來的東西就是一個陽春版的 Kafka**。

### 11.2.2 第十三個面向：維運成本

**前十二個面向是「它能不能做到」，這一個是「你養不養得起」** ——
而在真實專案裡，**這一項常常是決定性的**。

| 維運項目 | RabbitMQ | Kafka |
|---|---|---|
| 最小可用部署 | 1 台（正式環境 3 台 quorum） | 1 台（KRaft）／正式 3 台 + RF=3 |
| 要懂的核心概念 | exchange / queue / binding / ack / prefetch | topic / partition / offset / consumer group / ISR / retention |
| **管理介面** | ✅ **內建，而且很好用**（[00 章 0.6.1](./00-course-map-why-message-queue.md)） | ❌ **沒有。要另外裝**（AKHQ / Redpanda Console / CMAK） |
| 日常維運指令 | `rabbitmqctl` / `rabbitmq-diagnostics`（[06 章 6.8](./06-rabbitmq-retry-delay-and-cluster.md) 四個就夠） | `kafka-topics` / `kafka-consumer-groups` / `kafka-configs` / `kafka-dump-log` |
| **監控** | 佇列深度 + unacked + consumers + DLQ（[10 章 10.4.6](./10-error-handling-and-observability.md)，**四個數字**） | ⚠️ **要裝 exporter**，而且客戶端 metric 會騙你（[10 章 10.4.2](./10-error-handling-and-observability.md)） |
| **磁碟規劃** | 佇列空的時候就是空的 | ⚠️ **retention 決定磁碟**，而且 `retention.bytes` 是**每個分區**（[09 章 9.5.2](./09-kafka-exactly-once-and-retention.md)） |
| 「不小心打錯字」的後果 | ⚠️ 無聲丟棄或立刻炸（[04 章 4.7.2](./04-rabbitmq-basics-and-topology.md)） | ⚠️ **靜默建出一個 1 分區 RF=1 的 topic**（[07 章 7.8.1](./07-kafka-basics-and-producer.md)） |
| 改錯一個參數的後果 | ⚠️ 整批宣告一起死（[04 章 4.6.1](./04-rabbitmq-basics-and-topology.md)） | ⚠️ 分區數改不回去（[07 章 7.7](./07-kafka-basics-and-producer.md)） |
| 半夜被叫起來的原因 | 佇列爆掉、記憶體警戒、消費者凍住 | lag 追不上、反覆 rebalance、retention 到期（[09 章 9.5.3](./09-kafka-exactly-once-and-retention.md)） |

📌 **一句話**：

> **RabbitMQ 的維運是「看得懂的」**：一個管理介面、四個數字、佇列空了就是做完了。
> **Kafka 的維運是「要學的」**：沒有內建介面、五個以上的數字、
> 而且[10 章 10.4.4](./10-error-handling-and-observability.md) 列的**五種 lag 假象**每一種都要知道。

⚠️ **不要低估這一項。**
一個五人團隊、沒有專職 SRE、每天 50 萬則訊息的系統，
**RabbitMQ 省下來的維運心力常常比 Kafka 省下來的伺服器多。**

### 11.2.3 第十四、十五個面向：團隊與既有系統

這兩項沒有數字，但它們會推翻前面全部：

| 面向 | 問題 | 怎麼影響決定 |
|---|---|---|
| **團隊熟悉度** | 團隊裡有幾個人**修過**（不是「用過」）這套系統？ | 出事的時候，「有人知道 `unacked` 是什麼」比「架構最佳」重要得多 |
| **既有系統** | 公司裡已經有一套在跑嗎？誰在維運？ | 加一套 = 多一套要監控、備份、升級、輪憑證的東西 |
| **下游是誰** | 跨團隊 / 跨語言嗎？ | Kafka 的客戶端生態較廣；⚠️ 但 [10 章 10.2.8](./10-error-handling-and-observability.md) 的**死信是客戶端行為**，每種語言都要重做一次 |
| **雲端託管** | 你用得到 MSK / Confluent Cloud / Amazon MQ 嗎？ | 託管把「維運成本」那一整欄砍掉大半，可能直接翻轉結論 |

⚠️ **「既有系統」這一項有一個常見的誤判**：

> 「我們已經有 Kafka 了，所以這個寄信的功能也走 Kafka。」
>
> 這句話**通常是對的**（省掉一套系統的維運），
> 但如果那個功能需要**延遲訊息**（⑧）或**每一則獨立重試**（⑨），
> 你會在 Kafka 上重寫 [06 章](./06-rabbitmq-retry-delay-and-cluster.md) 的一半。
> **先算那個成本，再決定。**

### 11.2.4 一個三步驟的決策流程

```
  第一步：這個需求需要 MQ 嗎？                          ← 11.7
     ├─ 使用者在等答案            → ❌ 不要用（同步做）
     ├─ 一天幾千筆、延遲容忍 5 秒  → ❌ 一張表 + 一個輪詢
     └─ 有削峰 / 扇出 / 重讀 / 跨團隊的需求 → 繼續

  第二步：這個訊息的語意是「派工」還是「事實」？         ← 11.2.1 ①
     ├─ 派工（做完就沒事，通常一個消費者）       → 偏 RabbitMQ
     └─ 事實（多個人想知道，未來還會多）         → 偏 Kafka

  第三步：有沒有任何一條「硬需求」？                     ← 11.3 / 11.4
     ├─ 要延遲訊息 / 複雜路由 / 每則獨立重試     → RabbitMQ（11.3）
     ├─ 要重讀 / 要事後補歷史 / 同 key 有序並行  → Kafka（11.4）
     ├─ 兩邊都有硬需求                          → 共存（11.5）
     └─ 都沒有 → 用團隊熟的那一個（11.2.3）
```

📌 **「都沒有硬需求 → 用團隊熟的那一個」不是偷懶。**
沒有硬需求的時候，兩者的差異在「維運成本」與「出事時修得多快」上 ——
而那兩項**完全由團隊熟悉度決定**。

### 11.2.5 走一次流程：三個真實需求

**表看得懂不代表用得出來。這一節把 11.2.4 的三個步驟各走一次。**

---

**需求 A：「使用者改了 email，要寄一封驗證信」**

```
  第一步：需要 MQ 嗎？
     一天大概 200 封。使用者不在等信（改完就回 200 了）。
     延遲 10 秒完全可以接受。
     → ❌ 不需要。一張 outbox 表 + @Scheduled(fixedDelay = 5000)
        11.7.1：一張表撐得住 6,000 則/秒，你要 0.002 則/秒
        11.7.2：fixedDelay=5000 的 p50 是 2,250 ms，遠低於「10 秒」
```

⚠️ **這個需求最常被過度設計**。「寄信」聽起來很適合 MQ，
但 [00 章 0.5.6](./00-course-map-why-message-queue.md) 那句話在這裡完全適用：
**一張表 + 一個輪詢，50 行程式碼，而且連 [02 章](./02-outbox-and-transactional-consistency.md)
的雙寫問題都一起解決了。**

📌 **什麼時候要重新評估**：寄信量變成一天 50 萬封，或者「改 email」這個事件
開始有第三個、第四個消費者要用。

---

**需求 B：「訂單成立之後，通知、出貨、風控、BI 都要知道」**

```
  第一步：需要 MQ 嗎？
     四個消費者，而且產品說之後還要接會員點數。
     → ✅ 需要（扇出，而且還在增加）

  第二步：派工還是事實？
     「訂單成立」是一個已經發生的事實，不是「請你做某事」。
     → 事實 → 偏 Kafka

  第三步：有硬需求嗎？
     ⚠️ 風控說「我們上線之後要補跑過去三個月」。
     → 11.4.1：RabbitMQ 的新佇列收到 0 則，Kafka 的新 group 收到 100 則
     → ✅ Kafka，而且這一條是決定性的
```

📌 **注意第三步那個「補跑歷史」是怎麼冒出來的**：
它不在最初的需求裡，是問「未來還會不會有新的消費者」問出來的。
⚠️ **選型的時候一定要問這個問題** —— 因為 11.4.1 那個 `0 則`
是**上線之後才會痛，而且補不回來**。

---

**需求 C：「下單 30 分鐘後沒付款就取消」**

```
  第一步：需要 MQ 嗎？
     一天幾千筆。延遲要求是「30 分鐘 ± 1 分鐘」—— 非常寬鬆。
     → ⚠️ 先別急著選 MQ

     方案一：一張表 + 每分鐘掃一次
        SELECT * FROM orders
         WHERE status = 'PENDING' AND created_at < NOW() - INTERVAL 30 MINUTE
        11.7.2：fixedDelay = 60000 → p50 約 30 秒、p99 約 60 秒，完全夠
        ✅ 而且「還有哪些訂單在等」是一個 SELECT 就查得到的事

     方案二：RabbitMQ 的 TTL + DLX
        ⚠️ 06 章 6.4.1：head-of-line blocking（延遲 1 秒的等了 8,044 ms）
        ⚠️ 要繞就要「每一級延遲一個佇列」或裝外掛
        ⚠️ 而且「還有哪些訂單在等」你看不到 —— 那是佇列裡的一堆二進位

     方案三：Kafka
        ❌ 沒有延遲訊息。要自己做時間輪
```

> 📌 **這個需求的答案是方案一，而且不接近。**
>
> ⚠️ **「延遲任務」這個詞會讓人自動想到延遲佇列，但延遲佇列的可觀測性很差**：
> 你沒辦法回答「現在有幾筆在等」「這一筆什麼時候會被檢查」「能不能取消」——
> 而那三個問題在一張表上都是一個 `SELECT`。
>
> **延遲佇列真正該用的場合是「延遲很短（秒級）而且量很大」**
> —— 例如 [06 章 6.3.2](./06-rabbitmq-retry-delay-and-cluster.md) 的失敗重試退避。

---

📌 **三個需求，三個不同的答案，而且其中兩個的答案是「不要用 MQ」。**
這不是巧合 —— **大部分「看起來很適合 MQ」的需求，其實只是「不想同步做」**，
而那個需求一張表就滿足了。

### 11.2.6 把結論寫成一份選型文件

[README](./README.md) 的「產出」第四項要的就是這個。**一份合格的選型文件只要回答五個問題**：

```markdown
# 訂單事件的訊息系統選型

## 1. 需求（不要寫技術，寫業務）
- 訂單成立後有 4 個下游要知道，而且產品規劃還會再加 1～2 個。
- 風控上線時要補跑過去 3 個月的資料。
- 尖峰每秒 800 筆，平均每秒 30 筆。
- 同一張訂單的事件要有序；不同訂單之間可以並行。

## 2. 選了什麼，以及決定性的那一條
**Kafka。** 決定性的是「風控要補跑歷史」——
RabbitMQ 的新佇列拿不到綁定之前的任何訊息（實測 0 則 vs 100 則）。
其次是「同一張訂單有序 + 不同訂單並行」：
RabbitMQ 上 concurrency > 1 會讓 49% 的訂單最終狀態錯。

## 3. 這個選擇讓我們付了什麼（⚠️ 這一節最重要）
- 分區數（12）現在就要定，之後加分區會讓約 67% 的 key 換分區。
- 消費者的水平擴充上限 = 分區數。超過之後加機器完全無效。
- 死信要自己做（DefaultErrorHandler + DLT），而且每一種語言的客戶端都要做一次。
- 沒有延遲訊息。「30 分鐘未付款」另外用排程表做。
- 要部署 lag exporter，並且要懂 lag 的五種假象。
- 要規劃 retention 與磁碟（目前設 14 天）。

## 4. 換成另一個要付什麼
換 RabbitMQ 的話：
- 補跑歷史這件事直接做不到，風控要改成「從資料庫撈」。
- 順序要靠 x-consistent-hash 外掛，擴容時約 13% 的 key 會搬家。
- 換來的是：死信一行設定、延遲訊息內建、內建管理介面。

## 5. 什麼情況下我們會重新評估
- 下游消費者掉到 1 個，而且不再需要重讀 → 改回 RabbitMQ 或直接用排程表。
- 尖峰掉到每秒 50 筆以下且無扇出需求 → 評估退回「一張表 + 輪詢」。
- 團隊沒有人能維運 Kafka → 評估託管服務或換系統。
```

📌 **第 3 節與第 5 節是多數選型文件缺的兩節，也是最有價值的兩節**：

| 節 | 為什麼重要 |
|---|---|
| **3. 付了什麼** | 半年後有人問「為什麼加機器沒有變快」，這一節就是答案（11.2.1 ④） |
| **5. 什麼時候重新評估** | 讓這份決定**可以被推翻** —— 沒有這一節，選型就變成不能討論的教條 |

⚠️ **不要寫「Kafka 吞吐比較高」這種理由。**
11.7.1 量出來是 118,000 對 27,000 —— **如果你只需要每秒 800 筆，這個差距不是理由。**
**寫決定性的那一條，而且要寫得夠具體，讓半年後的人看得懂。**

---

## 11.3 什麼場景 RabbitMQ 明顯省事

### 11.3.1 派工：做完就沒事

```
  「寄這封確認信」「產這張 PDF」「呼叫金流的退款 API」
```

**這類需求的三個特徵**，RabbitMQ 每一個都直接命中：

| 特徵 | RabbitMQ | Kafka |
|---|---|---|
| 做完就不需要留著 | ✅ ack 掉就消失，**積壓 = 待辦量，一眼看懂** | ⚠️ 留著（要設 retention），lag 不等於待辦量 |
| 每一則獨立，沒有順序 | ✅ 加消費者就分得更細 | ⚠️ 卡在分區數（11.2.1 ④） |
| 個別重試、個別失敗 | ✅ 每則有自己的 `delivery_tag`，**分開 ack** | ❌ **位移是一個數字，不是一份清單**（[08 章 8.4.3](./08-kafka-consumer-group-and-offset.md)） |

⚠️ **第三列是最實際的差距。**
「1,000 封信裡有 3 封寄失敗」在 RabbitMQ 上是三則訊息進 DLQ、其他 997 則正常 ack；
在 Kafka 上，[10 章 10.2](./10-error-handling-and-observability.md) 那一整節就是在處理這件事。

### 11.3.2 實測：路由 —— 但 RabbitMQ 也沒有你想的那麼贏

[00 章 0.4.4](./00-course-map-why-message-queue.md) 的那一列：

> | 「複雜路由：VIP 訂單走這條、一般訂單走那條、金額 > 10 萬額外通知風控」 | **RabbitMQ** | topic exchange 一行 binding（04 章）。Kafka 得自己在消費端過濾 |

**這一節把「自己在消費端過濾」的成本量出來** —— 順便量出一件 00 章沒說的事。

```java
/** 四種訂單事件，比例刻意不平均 */
record Evt(String routingKey, String body) { }

static List<Evt> events() {
    List<Evt> es = new ArrayList<>();
    for (int i = 0; i < N; i++) {
        if (i % 40 == 0)      es.add(new Evt("order.created.vip",    "{\"id\":" + i + ",\"amount\":250000}"));
        else if (i % 8 == 0)  es.add(new Evt("order.created.normal", "{\"id\":" + i + ",\"amount\":180000}"));
        else if (i % 3 == 0)  es.add(new Evt("order.cancelled",      "{\"id\":" + i + ",\"amount\":900}"));
        else                  es.add(new Evt("order.created.normal", "{\"id\":" + i + ",\"amount\":900}"));
    }
    return es;
}
```

**輸出**：

```
═══ 11.3.2 「VIP 走這條、一般走那條、金額 > 10 萬額外通知風控」═══
  送 2,000 則訂單事件，三個消費者各自只要其中一部分

  ── RabbitMQ（topic exchange + 三個 binding）──
     消費者                            實際收到       真正要的       白讀的比例
     VIP 專線（order.created.vip）      50         50         0.0%
     稽核（order.#）                    2000       2000       0.0%
     風控（金額 > 10 萬）                  1417       250        82.4%
     ⚠️ 風控那一條 binding 也是「白讀」—— 因為金額不在 routing key 上

  ── Kafka（一個 topic，三個 group 各自全收全濾）──
     消費者                            實際收到       真正要的       白讀的比例
     VIP 專線                         2000       50         97.5%
     稽核                             2000       2000       0.0%
     風控（金額 > 10 萬）                  2000       250        87.5%

  📌 Kafka 上每一個消費者都要讀完整份 —— 沒有 binding 這個東西
     三個消費者合計讀了 6,000 則，其中 3,700 則是白讀的

  ── 如果 Kafka 要「不白讀」──
     只有一條路：拆成多個 topic，讓生產者自己決定寫哪一個
     ⚠️ 代價：① 路由規則從 broker 搬到生產者的程式碼裡
              ② 加一種新的分流 = 生產者要改程式 + 重新部署
              ③ 跨 topic 沒有順序保證（07 章 7.3）
```

📌 **三個結論**：

**① VIP 那一列是 RabbitMQ 完勝**：`0.0%` 對 `97.5%`。
一個 binding 就讓消費者只拿到它要的 50 則。Kafka 那一側要讀 2,000 則才挑得出 50 則。

**② ⚠️ 但風控那一列，兩邊都輸：`82.4%` 對 `87.5%`。**

**這是 00 章那張表沒說的事**：

> **RabbitMQ 的路由只贏在「routing key 表達得出來」的條件。**
>
> `order.created.vip` 是一個**標籤**，可以放進 routing key。
> `amount > 100000` 是一個**述詞**，routing key 上沒有這個東西 ——
> 你只能綁 `order.created.*` 然後在消費端自己判斷。

⚠️ 想把金額放進 routing key（例如 `order.created.big`）也可以，
**但那代表「什麼叫大額」這個業務規則被寫死在生產者裡** ——
風控要改門檻，得請生產者改程式重新部署。**那就跟 Kafka 拆 topic 是同一件事了。**

**③ 「白讀」到底貴不貴？**

在本站的量級（2,000 則、每則幾十 bytes）完全不痛。
**它變貴是在兩種情況**：

| 情況 | 為什麼痛 |
|---|---|
| 訊息很大 | 讀 2,000 則 × 1 MB = **2 GB 的網路與反序列化**，只為了挑出 50 則 |
| 消費者很多 | 十個消費者各讀一遍 = **十倍的網路出口** |

📌 **Kafka 的標準解法不是「忍受白讀」，是拆 topic**。
而拆 topic 的代價在輸出的最後三行 —— **路由規則從 broker 搬進了生產者的程式碼**。

### 11.3.3 延遲訊息

```
  「下單 30 分鐘後，如果還沒付款就取消」
```

| | RabbitMQ | Kafka |
|---|---|---|
| 做法 | TTL + DLX，或 `delayed-message` 外掛 | ❌ **沒有原生支援** |
| 程式碼量 | 一組宣告 | 自己做時間輪，或用外部排程表 |
| ⚠️ 陷阱 | **head-of-line blocking：延遲 1 秒的訊息 8,044 ms 才到**（[06 章 6.4.1](./06-rabbitmq-retry-delay-and-cluster.md)） | —— |
| 繞法 | 每一級延遲一個佇列（[06 章 6.4.2](./06-rabbitmq-retry-delay-and-cluster.md)），或裝外掛 | —— |

⚠️ **這一列要誠實**：RabbitMQ 的延遲訊息**不是免費的**，
[06 章 6.4](./06-rabbitmq-retry-delay-and-cluster.md) 花了整整一節在講它的三個坑。
**但它至少有答案** —— Kafka 這一側你要自己從零做一個。

📌 **而且有第三個選項**：
如果只是「30 分鐘後檢查一次」，
**11.7 那張表 + 一個 `@Scheduled` 可能才是最省事的**
（`SELECT * FROM orders WHERE status='PENDING' AND created_at < NOW() - INTERVAL 30 MINUTE`）。
**不要因為手上有 MQ 就什麼都丟進去。**

### 11.3.4 毒藥訊息與「每一則獨立」

| | RabbitMQ | Kafka |
|---|---|---|
| 死信 | ✅ **broker 的功能**，一行設定 | ⚠️ **你的程式碼**（[10 章 10.2](./10-error-handling-and-observability.md)） |
| 換一種語言的客戶端 | ✅ 死信照常運作 | ❌ **每種語言都要重做一次** |
| 「重試幾次了」 | ✅ `x-death.count`（broker 維護，**兩種寫法都有**） | ⚠️ **看你用哪一套**：`@RetryableTopic` 有 `retry_topic-attempts`，`DeadLetterPublishingRecoverer` 沒有（[10 章 10.2.5 ⑤](./10-error-handling-and-observability.md)） |
| 忘了設會怎樣 | ⚠️ **很吵**：11,191 次/3 秒（[00 章 0.5.2](./00-course-map-why-message-queue.md)） | ⚠️ **很安靜**：訊息消失、`lag = 0`（[10 章 10.2.1](./10-error-handling-and-observability.md)） |

⚠️ **最後一列請記住**：兩邊「忘了設」都會出事，
但 **RabbitMQ 的那種你當天就會發現，Kafka 的那種可能三個月後才有人問「為什麼這張訂單沒出貨」。**

### 11.3.5 所以：三句話

> **① 語意是「派工」而不是「事實」→ RabbitMQ。**
> **② 需要延遲訊息 → RabbitMQ**（Kafka 要自己做時間輪）。
> **③ 需要「一批裡只有一則失敗」的處理 → RabbitMQ**（Kafka 的位移是一個數字）。
>
> 再加上一個不在功能表上的：
> **④ 團隊小、沒有專職維運 → RabbitMQ**（內建管理介面 + 四個數字就夠，11.2.2）。

---

## 11.4 什麼場景非 Kafka 不可

### 11.4.1 實測：三個月後才加進來的那個消費者 ★★★

**這是「broker 模型 vs log 模型」在實務上最貴的一個差別。**

場景：訂單服務已經上線三個月，「訂單已成立」事件有兩個消費者（通知、出貨）。
**今天風控說他們也要這份事件，而且要補跑前面三個月的。**

```java
/**
 * 11.4：「同一個事實，五個人想知道，而且未來還會多」。
 * 00 章 0.4.4 說「新消費者可以補跑歷史，RabbitMQ 做不到」—— 這一節把它量出來。
 */
@SpringBootTest
class R1FanoutReplayTest {
    // RabbitMQ：fanout exchange + 兩個佇列 → 送 100 則 → 事後綁第三個佇列
    // Kafka   ：一個 topic + 兩個 group   → 送 100 則 → 事後建第三個 group
}
```

**輸出**：

```
═══ 11.4.1 「上線三個月後，風控說他們也要這份事件」═══
  兩邊各送 100 則「訂單已成立」，兩個消費者已經在收了。
  然後加第三個消費者 —— 它要補跑前面那 100 則。

  ── RabbitMQ（fanout exchange + 三個佇列）──
     q1（一開始就在）        : 100 則
     q2（一開始就在）        : 100 則
     q3（事後才綁上去）      : 0 則  ← 前面那 100 則呢？
     再送 10 則之後 q3       : 10 則
     ⚠️ 那 100 則對 q3 來說從來沒有存在過 —— exchange 不留訊息

  ── Kafka（一個 topic + 三個 consumer group）──
     group g1（一開始就在）   : 100 則
     group g2（一開始就在）   : 100 則
     group g3（事後才建，earliest）: 100 則  ← 全部補跑到了
     group g3b（事後才建，latest） : 0 則  ← 只想要新的也可以
     📌 差別只在 auto.offset.reset 那一個字串

  ── 加第三個消費者要改什麼 ──
     RabbitMQ : 宣告佇列 + 綁 binding + ⚠️ 歷史資料要請上游重送
     Kafka    : 換一個 group.id，其他一行都不用改
```

📌 **`0 則` 對 `100 則`。**

⚠️ **這不是 RabbitMQ 的 bug，是它的定義**：
exchange **不儲存訊息**，它只是一張路由表。
訊息在被送出的那一刻就被複製到當時存在的每一個佇列 ——
**還不存在的佇列拿不到任何東西，永遠。**

**那在 RabbitMQ 上真的要補歷史怎麼辦？** 三條路，每一條都很痛：

| 做法 | 代價 |
|---|---|
| 請上游重送 | ⚠️ 上游要有那份資料（通常是資料庫），要寫一支一次性的補送程式，**而且其他兩個消費者會重複收到** |
| 事先預留空佇列 | ⚠️ 要預知未來的消費者；而且沒人消費的佇列會一直長（[05 章 5.6](./05-rabbitmq-reliability.md)） |
| 綁一個 `#` 的稽核佇列先存著 | ⚠️ [04 章 4.4.1](./04-rabbitmq-basics-and-topology.md) 的 4.4.1c 實測過：**綁 `#` 的稽核佇列會讓 `publisher-returns` 失效** |

⚠️ **而 `g3b` 那一行同樣重要**：Kafka 不是「一定要重跑歷史」。
`auto.offset.reset: latest` 就只拿新的 —— **兩種都做得到，而且是一個字串的差別。**

### 11.4.2 同一個 key 有序 + 不同 key 並行

**這是 [06 章 6.12](./06-rabbitmq-retry-delay-and-cluster.md) 留下的那個問題**：

> **「同一個 orderId 的事件要有序，但不同訂單之間可以並行。」**

| 做法 | 結果 | 出處 |
|---|---|---|
| RabbitMQ `concurrency: 3` | ⚠️ **200 張訂單，49% 的最終狀態是錯的** | [05 章 5.5.2](./05-rabbitmq-reliability.md) |
| RabbitMQ 業務層版本號 | ⚠️ 擋得住「寫錯狀態」，**擋不住副作用**（信已經寄了） | [05 章 5.5.4](./05-rabbitmq-reliability.md) |
| RabbitMQ `x-single-active-consumer` | ✅ 對，**但吞吐鎖死在一條執行緒** | [05 章 5.5.5](./05-rabbitmq-reliability.md) |
| RabbitMQ `x-consistent-hash` 分片 | ✅ 對，⚠️ **要裝外掛、要自己做部署規劃、擴容時 13% 的 key 會搬家** | [05 章 5.5.6](./05-rabbitmq-reliability.md) |
| **Kafka 給 key** | ✅ **0 / 200 錯，而且 1 → 6 個消費者吞吐 78 → 391 則/秒** | [07 章 7.3.2](./07-kafka-basics-and-producer.md) |
| **Kafka `concurrency: 8`** | ✅ **0 / 200 錯，5.23 倍** | [08 章 8.6.1](./08-kafka-consumer-group-and-offset.md) |

📌 **[05 章 5.5.6](./05-rabbitmq-reliability.md) 那句話在這裡變成選型依據**：

> **「在 RabbitMQ 上認真做分片佇列 = 你要的東西是 Kafka。」**

`x-consistent-hash` 要你自己做的事 —— 決定分片數、把消費者對應到分片、
處理擴容時的 key 搬家 —— **就是 Kafka 的 partition + consumer group 內建做完的那些。**

⚠️ **判斷方法很簡單**：
如果你發現自己在 RabbitMQ 上開始畫「哪個消費者負責哪些 orderId」的表，**停下來，那是 Kafka。**

### 11.4.3 重放

| 你想做 | RabbitMQ | Kafka |
|---|---|---|
| 「昨天那批訂單重跑一次」 | ⚠️ 只能請上游重送 | ✅ `--reset-offsets --to-datetime`（[08 章 8.7.2](./08-kafka-consumer-group-and-offset.md)） |
| 「先試跑看看會怎樣」 | ❌ 做不到 | ✅ **影子 group**（[08 章 8.7](./08-kafka-consumer-group-and-offset.md)） |
| 「新版的計算邏輯，把三個月的資料重算」 | ❌ 做不到 | ✅ 新 group + `--to-earliest` |
| 重放到一半掛掉 | ⚠️ **拿走了還沒處理的會消失** | ✅ 沒 commit 就重來 |

⚠️ **「先試跑看看」這一列被嚴重低估。**
影子 group 讓你可以**在正式環境的正式資料上**跑新版消費者，
而**完全不影響現有的 group** —— 這在 RabbitMQ 上沒有對應物。

### 11.4.4 量級

| | RabbitMQ | Kafka |
|---|---|---|
| 本站實測（單一消費者、no-op） | **約 27,000 則/秒** | **約 118,000 則/秒**（11.7.1） |
| 瓶頸在哪 | 每一則都要 ack、每一則都是一個 AMQP frame | 批次 + 順序寫檔 + 零複製 |
| 壓縮 | ❌ 沒有內建 | ✅ **zstd 比不壓縮快 2 倍以上，又省 14.2 倍磁碟**（[07 章 7.6.4](./07-kafka-basics-and-producer.md)） |
| 積壓很大的時候 | ⚠️ 記憶體壓力（[05 章 5.6](./05-rabbitmq-reliability.md)） | ✅ **積壓本來就在磁碟上，那是它的正常狀態** |

📌 **最後一列比吞吐數字更重要。**

RabbitMQ 的佇列「積了一百萬則」是一個**異常狀態**，
它會吃記憶體、會觸發流控、[05 章 5.6](./05-rabbitmq-reliability.md) 花了一整節在講怎麼撐過去。
Kafka 的 topic「有一百萬則還沒被消費」是**完全正常的** ——
它們本來就躺在磁碟上，消費者慢慢追就好。

⚠️ **所以「削峰」這個需求在兩邊的形狀不一樣**：
RabbitMQ 的削峰是「撐一下」，Kafka 的削峰是「本來就這樣設計的」。

### 11.4.5 所以：三句話

> **① 同一份事件有 3 個以上的消費者，而且還會增加 → Kafka**（11.4.1）。
> **② 需要重讀 / 重放 / 補跑歷史 → Kafka**（11.4.3）。
> **③ 同 key 有序 + 不同 key 並行 → Kafka**（11.4.2）。
>
> 再加上：
> **④ 峰值是平均的 20 倍以上、積壓會到百萬則 → Kafka**（11.4.4）。

---

## 11.5 同一個專案裡兩個都用

### 11.5.1 怎麼切

**不要用「哪個比較新」或「哪個團隊喜歡」來切。用 11.2.4 的第二步：語意。**

```
   ┌─────────────────────────────────────────────────────────┐
   │  訂單服務                                                │
   │    ① 交易裡寫 orders + 寫 outbox（02 章）                 │
   └───────────────┬─────────────────────────────────────────┘
                   │ 輪詢器讀 outbox
         ┌─────────┴──────────┐
         ▼                    ▼
   ┌───────────────┐   ┌──────────────────────────────┐
   │  Kafka        │   │  RabbitMQ                    │
   │  事實         │   │  派工                         │
   │  order.created│   │  notify.email                │
   │  order.paid   │   │  invoice.generate            │
   │  order.shipped│   │  payment.refund（要延遲重試） │
   └───────┬───────┘   └──────────────┬───────────────┘
           │                          │
    多個 group 各自讀            單一佇列、多個 worker
    通知 / 出貨 / 風控 / BI      做完就消失、失敗進 DLQ
    ⚠️ 未來還會多                ⚠️ 每一則要能個別重試
```

📌 **切分的一句話**：

> **「這件事發生了」→ Kafka。「請你做這件事」→ RabbitMQ。**

**具體對照**：

| 訊息 | 去哪 | 為什麼 |
|---|---|---|
| `order.created` | Kafka | 一個事實，四個消費者，而且還會增加（11.4.1） |
| `order.paid` | Kafka | 同上，而且風控要能重跑歷史 |
| `notify.email` | RabbitMQ | 派工。做完就沒事，失敗要能個別重試（11.3.1） |
| `invoice.generate` | RabbitMQ | 派工。有大有小，要靠 prefetch 做公平分配（[05 章 5.4.3](./05-rabbitmq-reliability.md)） |
| `payment.refund.retry` | RabbitMQ | ⚠️ 需要**延遲重試**（[06 章 6.3.2](./06-rabbitmq-retry-delay-and-cluster.md)），Kafka 要自己做 |

### 11.5.2 實測：一個 RabbitMQ → Kafka 的橋接器

**共存最常見的形狀不是「兩套各做各的」，是「既有系統在 RabbitMQ 上，新需求要 Kafka」。**

```java
package com.example.lab11.messaging;

import java.nio.charset.StandardCharsets;
import java.util.concurrent.TimeUnit;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.springframework.amqp.AmqpException;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.rabbit.listener.api.ChannelAwareMessageListener;
import org.springframework.kafka.core.KafkaTemplate;

public class RabbitKafkaBridge implements ChannelAwareMessageListener {
    private final KafkaTemplate<Object, Object> kafka;
    public RabbitKafkaBridge(KafkaTemplate<Object, Object> kafka) { this.kafka=kafka; }
    @Override
    public void onMessage(Message msg, com.rabbitmq.client.Channel channel) {
        String id=msg.getMessageProperties().getMessageId();
        if (id==null || id.isBlank()) throw new AmqpException("bridge requires stable messageId");
        String body=new String(msg.getBody(), StandardCharsets.UTF_8);
        int separator=body.indexOf(':');
        if (separator<=0) throw new AmqpException("expected orderId:payload");
        // 此小實驗格式為 orderId:payload；正式 JSON 請解析 orderId，不拿 routing key 當業務 key
        ProducerRecord<Object,Object> record=new ProducerRecord<>("order.bridge.v1", body.substring(0,separator), msg.getBody());
        record.headers().add("eventId", id.getBytes(StandardCharsets.UTF_8));
        Object trace=msg.getMessageProperties().getHeaders().get("X-Trace-Id");
        if (trace!=null) record.headers().add("X-Trace-Id", trace.toString().getBytes(StandardCharsets.UTF_8));
        try {
            kafka.send(record).get(5, TimeUnit.SECONDS); // 確認 Kafka 成功後，AUTO 才能 ACK Rabbit
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new AmqpException("bridge interrupted", e);
        } catch (java.util.concurrent.ExecutionException | java.util.concurrent.TimeoutException e) {
            throw new AmqpException("Kafka failed or outcome unknown", e);
        }
    }
}
```

將 listener 接到獨立 bridge queue 的 `SimpleMessageListenerContainer`，使用 AUTO，
`defaultRequeueRejected=false`，並為該 queue 配置 06 章的安全 DLX／parking。
Kafka template 沿用 10.7.1 的 bytes／JSON serializer，`acks=all`；來源訊息為 persistent，queue durable。

失敗必須向外拋，交由 DLX 保留原訊息並告警；修復後人工重放。
需要自動退避可沿用 06 章的**確認轉送與有限次數**模式，或先把訊息寫進本地 Inbox／Outbox，
提交後再 ACK 來源，不能無限立即 requeue。

這個版本在目標確認成功後才 ACK，所以在上述儲存、重放與維運前提下提供至少一次傳遞。
若 Kafka 已接收、來源 ACK 前崩潰，仍會重送；下游以 eventId 去重。
`send()` 回傳 future 並不表示目標已接收，直接回傳會有來源已 ACK、目標稍後失敗的遺失窗口。
等待只限制 future，`send()` 另受 max.block.ms 限制；它也不會取消已在途的訊息。

舊的非同步橋接量測無法證明可靠傳遞，其吞吐／延遲不再作為此版本驗收數字。
驗證應先暫停 Kafka future，確認 Rabbit 訊息仍為 unacked；再讓目標成功或失敗，
分別檢查來源 ACK 或 parking。效能需對修正版另測，可增加實例或採 Outbox 提升吞吐。

### 11.5.3 ⚠️ 不要做的四件事

**① 不要讓生產者同時送兩邊。**

```java
// ❌ 錯的
kafka.send("order.created", evt);
rabbit.convertAndSend("orders", "order.created", evt);
```

**這是 [02 章 2.2](./02-outbox-and-transactional-consistency.md) 的雙寫問題，只是換了對象**：
一邊成功一邊失敗的時候，你沒有任何機制修復它。
📌 **正確做法**：生產者只送一邊（或只寫 outbox），另一邊用橋接器接。

**② 不要讓橋接器做業務邏輯。**

橋接器只做三件事：**取出來、換格式、送出去**。
一旦它開始「順便扣個庫存」，它就變成一個沒有人知道的服務，
而且它掛掉的時候你會同時失去橋接與那段業務。

**③ 不要雙向橋接。**

```
   RabbitMQ ──→ Kafka ──→ RabbitMQ      ❌
```

⚠️ 這幾乎一定會做出訊息迴圈，而且**非常難查**。
真的需要雙向，就用兩個明確不同的 topic / queue，並且在訊息上標來源。

**④ 不要因為「反正都有了」就把東西丟到錯的那一邊。**

11.2.3 講過這個誤判。共存架構的價值在於**每一種訊息都在對的地方**，
一旦開始「這個功能隨便放哪都行」，你就同時付了兩套的維運成本卻沒有拿到好處。

---

## 11.6 從 RabbitMQ 遷到 Kafka 要付多少錢

### 11.6.1 先說不用付的

**很多人以為序列化格式是遷移的大工程。實測不是。**

```
═══ 11.6.1 同一個事件物件，兩邊的線路格式 ═══
  04 章 4.5 那兩顆地雷（Java 序列化與 __TypeId__）在 Kafka 上是什麼樣子

  ── RabbitMQ（Jackson2JsonMessageConverter）──
     body       : {"orderId":"ORD-9527","amount":250000}
     body 長度   : 38 bytes
     contentType: application/json
     header __TypeId__   = com.example.lab11.ch11.R4MigrationTest$OrderCreated

  ── Kafka（spring-kafka 的 JsonSerializer）──
     value      : {"orderId":"ORD-9527","amount":250000}
     value 長度  : 38 bytes
     key        : ORD-9527  ← RabbitMQ 沒有這個東西
     header __TypeId__   = com.example.lab11.ch11.R4MigrationTest$OrderCreated

  📌 body 一模一樣，會咬你的是旁邊那幾個欄位
```

📌 **`38 bytes` 對 `38 bytes`，連 `__TypeId__` 這顆地雷都長一樣。**

[04 章 4.5.2](./04-rabbitmq-basics-and-topology.md) 那個「上游改個套件名，下游全部炸掉」
在 Kafka 上**一字不差地重演** —— 兩邊的 Spring 都用同一個 header 名稱傳類別全名，
所以 [04 章 4.5.6](./04-rabbitmq-basics-and-topology.md) 那份事件物件相容性規則**原封不動可以用**。

⚠️ **唯一多出來的是 `key`** —— 而那正是要付錢的第一筆。

### 11.6.2 真正要付的六筆

| # | 要付什麼 | 為什麼 | 出處 |
|---|---|---|---|
| **①** | **每一則訊息要決定 key** | RabbitMQ 的 routing key 是「給誰」，Kafka 的 key 是「哪個分區」。**兩個不是同一件事** | [07 章 7.3.4](./07-kafka-basics-and-producer.md) |
| **②** | **分區數要一次決定對** | ⚠️ 加分區 → **67% 的 key 搬家**，而且 producer 還用舊分區數送 5 分鐘 | [07 章 7.7](./07-kafka-basics-and-producer.md) |
| **③** | **死信要重寫** | DLX 的一行設定變成 [10 章 10.2](./10-error-handling-and-observability.md) 的一整套 | [10 章 10.2.8](./10-error-handling-and-observability.md) |
| **④** | **延遲訊息要重做** | Kafka 沒有。TTL + DLX 的那一組要換成時間輪或外部排程 | [06 章 6.4](./06-rabbitmq-retry-delay-and-cluster.md) |
| **⑤** | **監控要重學** | 佇列深度 → lag，而 lag **有五種假象** | [10 章 10.4](./10-error-handling-and-observability.md) |
| **⑥** | **retention 要規劃** | RabbitMQ 消費完就沒了，Kafka 要決定留多久、佔多少磁碟 | [09 章 9.5](./09-kafka-exactly-once-and-retention.md) |

⚠️ **①、③、④ 是「要改程式」，②、⑤、⑥ 是「要改習慣」** ——
而後面三筆常常比前面三筆貴，因為它們會在上線三個月後才咬你
（[09 章 9.5.3](./09-kafka-exactly-once-and-retention.md) 那個「lag 從 500 萬瞬間變 0」就是 ⑥ 沒做好）。

📌 **還有一筆不在表上的**：
**RabbitMQ 的「消費者可以無上限地加」這個習慣要改掉**（11.2.1 ④）。
遷過去之後，「積壓了？加機器」這句話會在超過分區數之後完全失效，
而且**沒有任何錯誤訊息告訴你這件事** —— [08 章 8.2.1](./08-kafka-consumer-group-and-offset.md)
實測過，多出來的那個消費者拿到的是 `[]`。

### 11.6.3 遷移 SOP

```
  ── 遷移前 ──
  ① 列出所有佇列，逐一判斷「派工還是事實」        ← 派工的那些「不要遷」（11.5.1）
  ② 對每一個要遷的，決定 key 與分區數              ← ①②，一次決定對
  ③ 把消費者改成冪等的（如果還不是）               ← 03 章。Kafka 這邊重複的形狀不一樣
  ④ 補上 10 章的死信 / traceId / lag 監控          ← ③⑤

  ── 遷移中（雙寫雙讀，不要一次切）──
  ⑤ 生產端：outbox 的輪詢器同時送兩邊              ← ⚠️ 不是應用程式雙寫（11.5.3 ①）
  ⑥ 消費端：Kafka 那一側先用影子 group 只讀不做    ← 08 章 8.7，比對兩邊收到的則數
  ⑦ 確認兩邊則數一致、順序符合預期，再切流量
  ⑧ RabbitMQ 那一側保留至少一個 retention 週期

  ── 遷移後 ──
  ⑨ 確認 lag 的時間跨度、rebalance 次數都正常      ← 10 章 10.4
  ⑩ 拆掉橋接器與雙寫，並把 RabbitMQ 的佇列刪掉
```

⚠️ **⑥ 是這份 SOP 的核心**：
**Kafka 的影子 group 讓你可以在正式流量上「只讀不做」** —— 這是 RabbitMQ 沒有的能力，
而它剛好可以用來驗證自己的遷移。**用它。**

---

## 11.7 什麼時候兩個都不要用 ★★★

[00 章 0.5.6](./00-course-map-why-message-queue.md) 說過：

> ⚠️ **判斷準則**：
> **如果「一張表 + 一個輪詢」能解決，而且你的量級在可見的未來都不會撐爆它 —— 就用那個。**
> 這不是偷懶，這是正確的工程判斷。

**那句話裡有一個沒有交代的詞：「撐爆」。** 這一節把它量出來。

### 11.7.1 實測：一張表 + 一個輪詢，到底能撐到多少

```java
/** 02 章 2.5 的輪詢器：SELECT ... FOR UPDATE SKIP LOCKED → 處理 → UPDATE */
int pollOnce(Connection c) throws Exception {
    c.setAutoCommit(false);
    List<Long> ids = new ArrayList<>();
    try (PreparedStatement ps = c.prepareStatement(
            "SELECT id FROM ch11_jobs WHERE status='PENDING' ORDER BY id LIMIT " + BATCH + " FOR UPDATE SKIP LOCKED");
         ResultSet rs = ps.executeQuery()) {
        while (rs.next()) ids.add(rs.getLong(1));
    }
    if (ids.isEmpty()) { c.commit(); return 0; }
    // ... UPDATE status='DONE'
    c.commit();
    return ids.size();
}
```

**輸出**：

```
═══ 11.7.1 一張表 + 一個輪詢，到底能撐到多少 ═══
  同樣 20,000 則「寄通知信」的工作，處理邏輯都是 no-op（只量傳輸這一段）
  ⚠️ 寫入與處理分開計時，而且處理那一段的消費者「已經入團」——
     不然量到的會是啟動時間

  ── ① 一張表 + 輪詢（02 章 2.5 的寫法，FOR UPDATE SKIP LOCKED）──
                  寫入               處理               合計              
     1 個輪詢器        2,573 ms          744 ms        3,317 ms →   6,030 則/秒
     2 個輪詢器        2,483 ms          670 ms        3,153 ms →   6,343 則/秒
     4 個輪詢器        2,438 ms          719 ms        3,157 ms →   6,335 則/秒

  ── ② RabbitMQ（一個佇列、一個消費者、prefetch 250）──
                     359 ms          382 ms          741 ms →  26,991 則/秒

  ── ③ Kafka（3 分區、一個消費者）──
                     110 ms           58 ms          168 ms → 119,048 則/秒
```

📌 **三個一定要看懂的東西**：

**① 一張表撐得住每秒六千則。**

`6,030 則/秒` ≈ **一天五億則**。
⚠️ **你的系統多半不在這個量級。**
[00 章 0.5.6](./00-course-map-why-message-queue.md) 舉的例子是「一天 500 筆訂單」——
那是**每秒 0.006 則**，離這個上限還有六個數量級。

**② 瓶頸不在輪詢，在寫入。**

```
     1 個輪詢器        2,573 ms（寫入）     744 ms（處理）
```

**處理那一段只佔 22%。** 加輪詢器（1 → 2 → 4）幾乎沒有改善，
因為瓶頸是 `INSERT` 的交易提交，不是 `SELECT ... FOR UPDATE SKIP LOCKED`。

⚠️ **這個結論很重要**：如果有人說「輪詢太慢了要換 MQ」，
**先量一下是不是寫入那一段慢** —— 換成 MQ 之後那一段還是要寫（Outbox 還是要寫一次表）。

**③ 差距是 4.5 倍與 20 倍，不是一百倍。**

| | 則/秒 | 相對於「一張表」 |
|---|---|---|
| 一張表 + 輪詢 | **約 6,000** | 1x |
| RabbitMQ | **約 27,000** | 約 4.5x |
| Kafka | **約 118,000** | 約 20x |

⚠️ **這兩次跑的數字分別是 5,688 / 6,030、27,548 / 26,991、117,647 / 119,048** ——
很穩定，但**它只是本站這台機器上的數字**，不要拿去當規格。
📌 **要記住的是數量級關係，不是絕對值。**

### 11.7.2 實測：輪詢真正的代價不是吞吐，是延遲

```
═══ 11.7.2 輪詢真正的代價不是吞吐，是延遲 ═══
  一則工作進來，多久才被處理？

  ── ① 一張表 + @Scheduled(fixedDelay = X)（工作零星進來）──
     fixedDelay     p50 延遲       p99 延遲       空輪詢/分鐘      
     5000 ms        2,250 ms     5,009 ms     3 次         
     1000 ms        558 ms       1,010 ms     12 次        
     100 ms         52 ms        106 ms       492 次       

  ── ② RabbitMQ（同樣每 700 ms 一則）──
     p50 延遲 : 2 ms
     p99 延遲 : 20 ms
     空輪詢/分鐘 : 0 次  ← 沒有輪詢這件事
```

📌 **這張表才是「該不該用 MQ」真正的判斷依據。**

**① p50 ≈ 間隔的一半，p99 ≈ 間隔。**

`fixedDelay = 5000` → p50 `2,250 ms`、p99 `5,009 ms`。
這完全符合直覺（工作隨機落在兩次輪詢之間），**但很多人沒有把它當成一個設計參數**。

**② 想要低延遲，就要付「空輪詢」的錢。**

```
     5000 ms →   3 次/分鐘的空輪詢
      100 ms → 492 次/分鐘的空輪詢
```

⚠️ **`492 次/分鐘` 是一個輪詢器的數字。**
十個實例就是 **4,920 次/分鐘 = 每秒 82 次**，
而且**每一次都是一個 `SELECT ... FOR UPDATE`**（會拿鎖）。
[02 章 2.6.1](./02-outbox-and-transactional-consistency.md) 實測過，
這張表長到 130 萬列之後，**少一個索引就是 492 ms 的全表掃描** ——
乘以每秒 82 次，你的資料庫就是這樣被輪詢打垮的。

**③ MQ 的 `2 ms` 是「推」，不是「拉」。**

RabbitMQ 沒有輪詢這件事 —— broker 有訊息就往 channel 上推。
**這是 MQ 真正買到的東西**：**低延遲 + 零空轉**。

### 11.7.3 判斷準則

把兩節的數字合起來：

| 你的情況 | 建議 | 理由 |
|---|---|---|
| 每秒 < 100 則、延遲容忍 > 1 秒 | **一張表 + 輪詢** | 離 6,000 則/秒差 60 倍，`fixedDelay=1000` 的 p50 是 558 ms |
| 每秒 < 1,000 則、延遲容忍 > 5 秒 | **一張表 + 輪詢** | 還有 6 倍餘裕 |
| 每秒 > 2,000 則 | **考慮 MQ** | 開始逼近上限，而且輪詢器數量幫不上忙（11.7.1 ②） |
| **延遲要求 < 500 ms** | **MQ** | ⚠️ **這一列比吞吐更常是真正的理由** |
| 有 3 個以上的消費者 | **MQ** | 一張表做扇出要嘛加欄位要嘛加表，很快就亂 |
| 需要重讀歷史 | **Kafka** | 11.4.1 |
| 跨團隊 / 跨語言 | **MQ** | 別的團隊不該直接讀你的資料庫 |

📌 **[00 章 0.5.6](./00-course-map-why-message-queue.md) 那五個「需要 MQ 的訊號」現在有數字了**：

| 訊號 | 量化之後 |
|---|---|
| 需要**削峰** | 尖峰 > 2,000 則/秒，或下游處理速度 < 尖峰的 1/20 |
| 需要**扇出** | ≥ 3 個消費者，而且還在增加 |
| 需要**重讀** | 新消費者要補跑歷史 → **只有 Kafka**（11.4.1） |
| 需要**跨團隊解耦** | 另一個團隊要拿這份資料，而你不想給他資料庫帳號 |
| **輪詢的延遲不能接受** | **要求 < 500 ms** → 輪詢間隔要 < 1 秒 → 空輪詢 > 60 次/分鐘/實例 |

### 11.7.4 那 Outbox 呢

⚠️ **這一節不是在說「不要用 Outbox」。**

[00 章 0.5.6](./00-course-map-why-message-queue.md) 已經講得很清楚：

> 📌 **但 02 章的 Outbox 你一定要學，即使你不用 MQ。**
> 因為「資料庫改了、通知沒送出」這個問題**跟有沒有 MQ 無關**。

📌 **把兩件事分開**：

```
   Outbox（02 章）    = 「資料庫的改動」與「對外的動作」要一起成功
                        ← 不管你用 MQ、用 @Async、還是直接打 HTTP，都要
   MQ（04～09 章）    = 「對外的動作」要跨行程、要削峰、要扇出、要重讀
                        ← 只有量級或需求到了才要
```

**11.7.1 那個「一張表 + 輪詢」其實就是一個沒有 broker 的 Outbox** ——
它已經給了你：持久化、重試、死信（`status='FAILED'`）、
完整的查詢能力（`SELECT * FROM outbox WHERE status='FAILED'`），
以及**跟業務資料在同一個交易裡**。

⚠️ **而它沒給你的只有三樣**：低延遲、扇出、重讀。
**如果這三樣你都不需要，那 broker 只是多一台要顧的機器。**

---

## 11.8 常見誤區

**① 「Kafka 比較新，所以比較好」**

⚠️ **它們不是同一件事的兩代，是兩種模型**（[00 章 0.4](./00-course-map-why-message-queue.md)）。
RabbitMQ 有 Kafka 沒有的東西：延遲訊息（11.3.3）、每則獨立 ack（11.3.1）、
broker 端的死信（11.3.4）、內建管理介面（11.2.2）。

**② 「RabbitMQ 撐不住大流量」**

⚠️ **本站實測是每秒 27,000 則**（11.7.1）。
⚠️ **而且 quorum queue 比 classic 還快**（[06 章 6.6.1](./06-rabbitmq-retry-delay-and-cluster.md)：56,180 vs 30,441 則/秒）。
它跟 Kafka 差的是**一個數量級**（20x），不是「撐不住」。
**先算你真正需要多少，再說。**

**③ 「Kafka 的路由可以用 topic 做」**

⚠️ **可以，但路由規則就從 broker 搬到生產者的程式碼裡了**（11.3.2 最後三行）。
加一種新的分流 = 生產者改程式 + 重新部署，
而 RabbitMQ 是**加一條 binding，生產者一行都不用改**（[04 章 4.8.1](./04-rabbitmq-basics-and-topology.md) 實測過）。

**④ 「RabbitMQ 的路由什麼都能做」**

⚠️ **11.3.2 實測：只贏在「routing key 表達得出來」的條件。**
「金額 > 10 萬」這種要看 payload 的條件，**RabbitMQ 白讀 82.4%**，
跟 Kafka 的 87.5% 沒有本質差別。

**⑤ 「先用 RabbitMQ，以後要換再說」**

⚠️ **11.6.2 那六筆要付的錢裡，① 與 ② 是換不掉的**：
每一則訊息的 key、以及分區數。
如果你已經知道「這是一份會被多個團隊重讀的事實」，**一開始就用 Kafka**。
📌 **但反過來也成立**：如果那是「寄信」這種派工，
硬上 Kafka 會讓你在 [10 章 10.2](./10-error-handling-and-observability.md) 那一節花掉一週。

**⑥ 「兩個都用 = 兩倍的維運成本」**

⚠️ **不全對。** 共存架構的維運成本確實比單一系統高，
但如果你為了「只用一套」而在 Kafka 上手刻延遲佇列與死信階梯，
**那些程式碼也要維護，而且沒有人會幫你修**。
📌 **判斷方法**：算「共存多出來的維運」vs「硬塞進一套多出來的程式碼」，哪個比較貴。

**⑦ 「讓生產者同時送 RabbitMQ 和 Kafka 就好了」**

⚠️ **那是 [02 章 2.2](./02-outbox-and-transactional-consistency.md) 的雙寫問題**（11.5.3 ①）。
一邊成功一邊失敗的時候你沒有任何修復機制。
**正解**：只送一邊，另一邊用橋接器（11.5.2），或兩邊都從 outbox 出去。

**⑧ 「上了 MQ 就不用 Outbox 了」**

⚠️ **反了。** 有了 MQ 才更需要 Outbox ——
[02 章 2.2.1](./02-outbox-and-transactional-consistency.md) 實測「先送訊息、後提交交易」
的失敗率是 **99%**。

**⑨ 「量小也先上 MQ，以後就不用改了」**

⚠️ **11.7 就是在講這件事。**
一張表 + 一個輪詢撐得住每秒 6,000 則（≈ 一天五億則），
而你多養了一台要監控、備份、升級、輪憑證的機器。
📌 **真正該問的是「延遲要求是多少」**（11.7.2）—— 那才是常見的分水嶺。

**⑩ 「輪詢太慢了，換 MQ 就會快」**

⚠️ **11.7.1 實測：瓶頸在寫入（2,573 ms），不在輪詢（744 ms）。**
換成 MQ 之後那一段還是要寫（Outbox 還是要寫一次表）。
**先量是哪一段慢。**

**⑪ 「決策表上贏比較多格的那個就是答案」**

⚠️ **不是投票。** 11.2.4 的流程是**有順序的**：
先問「要不要用 MQ」，再問「語意是派工還是事實」，最後才看硬需求。
📌 **而 11.2.3 的「團隊熟悉度」可以推翻前面全部** ——
半夜三點的時候，「有人知道 `unacked` 是什麼」比架構圖漂亮重要得多。

---

## 11.9 本站小結

### 11.9.1 十二章，一章一句話

| 章 | 一句話 | 最該記住的數字 |
|---|---|---|
| **00** | 佇列放在記憶體裡的三個死法 | 部署一次，**94.5% 的訊息消失**；一則毒藥訊息三秒 **11,191 次 / 45 MB** |
| **01** | 訊息在三個地方會掉，每一段的防守都有代價 | routing key 打錯 → **500 則、0 個例外**；confirm 讓吞吐 **47,619 → 8,000** |
| **02** | 「資料庫改了」與「訊息送了」要一起成功 | 寫法 A 失敗率 **99%**；`AFTER_COMMIT` → **100 筆訂單、0 則訊息、0 個例外** |
| **03** | 接受重複，而不是避免重複 | 不做冪等 → **超額入帳 44%**；`check-then-act` → 去重表 1 列、業務生效 **4 次** |
| **04** | 拓撲要能安全地改 | 改一個佇列參數 → **整批宣告一起死、卡 12 秒** |
| **05** | `prefetch` 一個參數決定三件事 | `concurrency > 1` → **49% 訂單最終狀態錯**；`prefetch` 吞吐 **14 倍** |
| **06** | DLX 把風暴變成一個數字 | **11,191 次 → 1 次**；TTL 延遲佇列的 head-of-line blocking **8,044 ms** |
| **07** | key 決定分區、分區決定順序，而分區數改不回去 | 給了 key → **0 / 200 錯**；加分區 → **67% 的 key 搬家** |
| **08** | 位移是一個數字，不是一份清單 | rebalance 重複 = 未提交則數（**26 → 26，0 遺失**）；消費者當掉 **8,134 ms** 才被發現 |
| **09** | 精確一次到不了你的資料庫 | 先寫庫 **+400 元**、先提交位移 **−400 元**、冪等寫入 ✅ |
| **10** | 出事的時候要找得到它在哪裡 | 毒藥訊息預設被投遞 **10 次**然後消失；`records-lag-max` 顯示 **0** 而真 lag **2,066**；重試路徑 **2 則/秒** |
| **11** | 先決定要不要用，再決定用哪一個 | 一張表 **6,000 則/秒**；`fixedDelay=5000` 的 p50 是 **2,250 ms** |

### 11.9.2 這一站的四條主線

**① 「不重不漏」做不到，所以選一個。**

[01 章 1.6](./01-reliable-delivery-three-hops.md) 講清楚了：跨系統的 exactly-once 不存在。
所以整站的答案是**至少一次 + 冪等消費**，
而 [09 章 9.4.2](./09-kafka-exactly-once-and-retention.md) 用 300 則入帳事件證明了
連 Kafka 的交易也保護不到你的 MySQL。

**② 每一個「保證」都有價碼，而且本站把它量出來了。**

confirm ÷6、`acks=all` 約 1.1～1.6x、`RECORD` 提交慢 274～284 倍、
交易每 100 則 commit 掉一個數量級、全域順序 = 5 倍吞吐。
📌 **不要問「哪個比較安全」，要問「這個安全值多少錢，我付得起嗎」。**

**③ 最危險的故障是安靜的。**

routing key 打錯 → 500 則、0 個例外（[01 章 1.3.1](./01-reliable-delivery-three-hops.md)）。
`AFTER_COMMIT` → 100 筆訂單、0 則訊息、0 個例外（[02 章 2.2.3](./02-outbox-and-transactional-consistency.md)）。
`x-overflow` 預設 `drop-head` → 送 20 則 ack 20 則、15 則無聲丟掉（[05 章 5.2.3](./05-rabbitmq-reliability.md)）。
毒藥訊息被跳過 → committed 追平、訊息消失（[10 章 10.2.1](./10-error-handling-and-observability.md)）。
落後超過 retention → lag 從 500 萬瞬間變 0（[09 章 9.5.3](./09-kafka-exactly-once-and-retention.md)）。

📌 **所以 [10 章](./10-error-handling-and-observability.md) 不是「加分項」，它是這一站的另一半。**

**④ 預設值幾乎都不是你要的。**

`spring.rabbitmq.listener.simple.default-requeue-rejected` 預設 `true` → 那場風暴。
`isolation.level` 預設 `read_uncommitted` → 看得到被 abort 的訊息。
`auto.offset.reset` 預設 `latest` → 無聲遺失。
`DefaultErrorHandler` 預設 `FixedBackOff(0, 9)` → 投遞 10 次然後丟掉。
`log.retention.check.interval.ms` 預設 300000 → 「我設了 retention 但什麼都沒刪」。

📌 **本站每一章都有一節在印預設值，那不是湊字數。**

### 11.9.3 驗收清單

- [ ] 用 11.2.1 那張表，對一個新需求做出選型，**每一項都說得出理由**。
- [ ] 說得出「維運成本」具體是哪九項，以及為什麼它常常是決定性的（11.2.2）。
- [ ] 說得出 11.2.4 三個步驟的**順序**為什麼不能顛倒。
- [ ] 對 11.2.5 那三個需求各走一次流程，並說得出**為什麼其中兩個的答案是「不要用 MQ」**。
- [ ] 寫得出選型文件的五節，並說得出**為什麼第 3 節與第 5 節最常被漏掉、也最有價值**（11.2.6）。
- [ ] 說得出 RabbitMQ 的路由贏在哪、不贏在哪，並各舉一個例子（11.3.2）。
- [ ] 說得出「事後加第三個消費者」在兩邊各會發生什麼，以及 RabbitMQ 的三條繞路各自的代價（11.4.1）。
- [ ] 說得出「在 RabbitMQ 上做分片佇列 = 你要的是 Kafka」這句話的意思（11.4.2）。
- [ ] 畫得出一個共存架構，並說得出切分的一句話原則（11.5.1）。
- [ ] 說得出橋接器的三個代價，以及「不要做的四件事」（11.5.2、11.5.3）。
- [ ] 說得出遷移**不用付**的是什麼、**要付**的六筆是什麼（11.6）。
- [ ] 說得出遷移 SOP 裡「影子 group」那一步為什麼是核心（11.6.3）。
- [ ] 說得出「一張表 + 一個輪詢」的吞吐上限、瓶頸在哪一段，以及延遲跟 `fixedDelay` 的關係（11.7）。
- [ ] 說得出 [00 章 0.5.6](./00-course-map-why-message-queue.md) 那五個「需要 MQ 的訊號」的量化版本（11.7.3）。
- [ ] 說得出「不用 MQ」與「不用 Outbox」是兩件完全不同的事（11.7.4）。

### 11.9.4 本章練習

**① 拿你手上真實的一個系統，把所有的非同步呼叫列出來。**
逐一用 11.2.4 的三步驟判斷：該不該用 MQ、語意是派工還是事實、有沒有硬需求。
**你會發現其中一部分應該退回去用「一張表 + 輪詢」。**

**② 把 11.7.1 在你自己的資料庫上重跑一次。**
你的機器能撐每秒幾則？瓶頸在寫入還是輪詢？
⚠️ **記得跑兩次** —— 一次的數字不算數。

**③ 把 11.3.2 的「白讀」放大。**
把訊息 payload 改成 10 KB，重跑一次，量三個消費者合計的網路流量。
在什麼訊息大小下，「Kafka 全收全濾」開始變得不可接受？

**④ 寫一個 Kafka → RabbitMQ 的反向橋接器。**
量出它的延遲，並回答：`ProducerRecord` 的 key 要對應到 RabbitMQ 的什麼？
訊息重複的時候誰負責去重？

**⑤ 做一次「假的遷移」。**
把本站 [06 章 6.9](./06-rabbitmq-retry-delay-and-cluster.md) 那套完整拓撲
（DLX + 退避階梯 + 延遲佇列）搬到 Kafka 上。
**不用寫完** —— 寫到你能列出 11.6.2 那六筆各自要多少工時為止。

**⑥ 把 11.2.1 那張表變成你們團隊的版本。**
刪掉不適用的列，加上你們的限制（雲端供應商、既有系統、團隊人數），
然後貼在 wiki 上。**下一次有人問「這個要用哪個」，你有一張表可以指。**

---

## 11.10 結業

**十二章，從一個「部署一次，2,834 封確認信人間蒸發」的事故開始。**

現在你會的是：

```
  共通基礎   訊息會掉的三個地方、Outbox、冪等消費
             ↓ 這三件事跟品牌無關，換成任何一套 MQ 都要面對
  RabbitMQ   exchange / queue / binding、confirm / ack / prefetch、DLX / 延遲 / quorum
             ↓
  Kafka      partition / offset / ISR、consumer group / rebalance / 提交時機、交易 / retention
             ↓
  收尾       死信 / 重試階梯 / traceId / lag 監控 / 重放 SOP、選型與共存
```

**但這一站真正想教給你的不是這些名詞，是三個習慣**：

> **① 把預設值印出來，不要憑印象。**
> 本站十二章每一章都有這樣一節，而它抓到過的錯誤包括：
> Kafka 3.0 改過的 producer 預設值、`isolation.level` 的 `read_uncommitted`、
> `DefaultErrorHandler` 的 `FixedBackOff(0, 9)`。
>
> **② 把「應該會怎樣」實際跑一次。**
> [08 章 8.3](./08-kafka-consumer-group-and-offset.md) 那個 rebalance 實驗有**三種錯的做法**
> —— 其中一種量到的是遺失不是重複。
> ⚠️ **「我以為」跟「我量過」之間的距離，就是事故發生的地方。**
>
> **③ 問「這個保證值多少錢」，而不是「哪個比較安全」。**
> 這一站的每一張表最後一欄都是代價。**沒有免費的保證。**

📌 **最後一件事。**

[00 章 0.5.6](./00-course-map-why-message-queue.md) 那一節，以及這一章的 11.7，
講的其實是同一句話：

> **你學會了一個很強大的工具，而正確使用它的第一步，是知道什麼時候不要用它。**

**這一站到這裡結束。**
接下來把 [README](./README.md) 的「產出」做完 ——
那四份東西（Outbox 實作、兩個版本的訂單流程、故障演練報告、選型文件）
才是真正把這十二章變成你自己的東西的地方。
