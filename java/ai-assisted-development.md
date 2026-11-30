# 附錄 A：用 AI 開發 Java 專案 —— CLAUDE.md、Skills 與工具

<!-- toc -->

[← 回到課程目錄](README.md)

<details>
<summary>本章目錄</summary>

- [A.1 學習目標](#a1-學習目標)
- [A.2 先看見問題：AI 會用「平均寫法」補空白](#a2-先看見問題ai-會用平均寫法補空白)
- [A.3 `CLAUDE.md` 是什麼](#a3-claudemd-是什麼)
- [A.4 寫什麼、不寫什麼](#a4-寫什麼不寫什麼)
- [A.5 範例一：01 站 Todo 的 `CLAUDE.md`](#a5-範例一01-站-todo-的-claudemd)
- [A.6 範例二：12 站 shop 的 `CLAUDE.md`](#a6-範例二12-站-shop-的-claudemd)
- [A.7 `.claude/rules/`：只在需要時載入的規則](#a7-clauderules只在需要時載入的規則)
- [A.8 只寫不夠：用工具擋住](#a8-只寫不夠用工具擋住)
- [A.9 Skills：把重複的流程打包](#a9-skills把重複的流程打包)
- [A.10 現成的工具：哪些值得裝](#a10-現成的工具哪些值得裝)
- [A.11 用 Codex：同一套做法換一個工具](#a11-用-codex同一套做法換一個工具)
- [A.12 其他 AI 工具的對應檔案](#a12-其他-ai-工具的對應檔案)
- [A.13 工作流程：和 AI 一起改 Java 程式](#a13-工作流程和-ai-一起改-java-程式)
- [A.14 常見錯誤](#a14-常見錯誤)
- [A.15 本章練習](#a15-本章練習)
- [A.16 驗收清單](#a16-驗收清單)

</details>

<!-- /toc -->

> AI 程式助理寫 Java 很快，但它沒看過你的專案。
> 它不知道你的 Maven 是多模組、不知道 `internal` 套件不能被別的模組引用、
> 不知道已經 commit 的 Flyway 腳本不能改。缺的資訊，它會用「網路上最常見的寫法」補上，
> 而網路上最常見的 Java 寫法，有很大一部分是 Spring Boot 2、Java 8 時代的。
>
> 這一章教你把專案的規矩交給 AI：哪些寫進 `CLAUDE.md`、哪些做成 skill、
> 哪些不能只靠「寫」，要用 hook、權限設定和測試擋住。

> **版本備註**：本章以 2026 年 11 月的版本為準。A.3～A.10 用 Claude Code 講，A.11 把同一套做法搬到 OpenAI 的 Codex，其他工具在 A.12 對照。
> AI 工具改版很快，命令與欄位名稱以官方文件為準：Claude Code 是 <https://code.claude.com/docs>，Codex 是 <https://learn.chatgpt.com/docs>。
> 範例專案沿用課程裡的兩個：01 站的 Todo（Maven 多模組，`todo-model`／`todo-core`／`todo-importer`／`todo-cli`）
> 與 12 站的 shop（Spring Boot 3.2.5、Java 21、模組化單體）。還沒做到 12 站也沒關係，把它當成一個典型的 Spring Boot 專案讀就好。

---

## A.1 學習目標

完成本章後，你應該可以：

- 說出 AI 在 Java 專案裡最常「用舊寫法補空白」的地方，以及要怎麼事先告訴它。
- 說明 `CLAUDE.md` 什麼時候被讀進去、放在哪裡、上下層怎麼疊加。
- 為一個 Maven 專案寫出一份短、具體、可以檢查的 `CLAUDE.md`。
- 用 `.claude/rules/` 讓「只跟某些檔案有關的規則」只在需要時載入。
- 分辨哪些規則只要寫、哪些一定要用 hook、權限設定或測試擋住。
- 寫一個 skill，把「新增 Flyway 遷移」「依檢查表 review」這類重複流程打包起來。
- 知道 Java 專案值得裝的工具（Java LSP 外掛、MCP），以及哪些不要亂裝。
- 把同一套做法搬到 Codex：`AGENTS.md`、sandbox、hook、skill 各要改什麼。
- 用「先計畫、再小步改、最後自己讀 diff」的流程和 AI 一起改程式。

---

## A.2 先看見問題：AI 會用「平均寫法」補空白

### 一個多跑了三輪的「跑一下測試」

你在 01 站的 Todo 專案（多模組）裡對 AI 說：「幫我跑一下 `TodoServiceTest`。」

它第一次執行的，通常就是最常見的那個命令：

```bash
mvn test -Dtest=TodoServiceTest
```

```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.5.0:test (default-test)
  on project todo-model: No tests matching pattern "TodoServiceTest" were executed!
  (Set -Dsurefire.failIfNoSpecifiedTests=false to ignore this error.)
```

`-Dtest` 會套用到 reactor 裡的**每一個**模組。`todo-model` 排在前面，裡面沒有這個測試，surefire 預設把「指定的測試一個都沒跑到」當成失敗，整個建置就停在這裡。

AI 看到錯誤，換一個寫法：只建 `todo-core`。

```bash
mvn test -pl todo-core -Dtest=TodoServiceTest
```

```
[ERROR] Failed to execute goal on project todo-core: Could not resolve dependencies for project com.example:todo-core:jar:1.0.0-SNAPSHOT
[ERROR] dependency: com.example:todo-model:jar:1.0.0-SNAPSHOT (compile)
```

這是第 10 章「[只建你需要的：`-pl` 與 `-am`](01-java-core/10-build-tools-maven-gradle.md#只建你需要的-pl-與--am)」講過的錯：`todo-model` 不在 reactor 裡，`~/.m2` 裡也沒有。接下來它可能 `mvn install` 整個專案，或者更糟：直接去改 `pom.xml`，把 `failIfNoSpecifiedTests` 寫死成 `false`。

這三輪來回，在 `CLAUDE.md` 裡寫一行就省掉了：

```markdown
- 跑單一測試（在專案根目錄）：
  `mvn -q test -Dtest=TodoServiceTest#marksDoneAndNotifies -Dsurefire.failIfNoSpecifiedTests=false`
```

```bash
mvn -q test -Dtest='TodoServiceTest#marksDoneAndNotifies' -Dsurefire.failIfNoSpecifiedTests=false
# 沒有輸出就是成功；surefire 報告：Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
```

這就是 `CLAUDE.md` 的用途：**把 AI 從程式碼推不出來、而且猜錯要付代價的事，事先告訴它。**

### Java 特有的問題：網路上的平均寫法很舊

AI 寫程式時，沒被告知的部分會照「最常見的寫法」寫。Java 的麻煩在於生態圈歷史很長，網路上大量的範例、教學、問答是舊版本的寫法。下表是本課程裡反覆出現、也最常被「平均寫法」寫錯的地方：

| 主題 | 網路上常見的舊寫法 | 本課程的寫法 | 課程出處 |
|------|------------------|-------------|---------|
| 依賴注入 | `@Autowired` 欄位注入 | 建構子注入 | [02 站 1.7](02-spring-boot/01-ioc-di-and-bean-container.md#17-三種注入方式以及為什麼只該用建構子) |
| 命名空間 | `javax.persistence`、`javax.validation` | Boot 3 起是 `jakarta.*` | [02 站 9.4](02-spring-boot/09-spring-boot-3-and-pitfalls.md#94--jakarta-命名空間遷移-) |
| Security 設定 | `extends WebSecurityConfigurerAdapter` | 宣告 `SecurityFilterChain` bean | [02 站 9.7](02-spring-boot/09-spring-boot-3-and-pitfalls.md#97-spring-security-6) |
| 金額 | `double`、`new BigDecimal(0.1)` | `BigDecimal`，用字串或 `BigDecimal.valueOf` 建構 | [01 站 1.5](01-java-core/01-syntax-variables-control-flow.md#15-浮點數與金額本章最重要的一節) |
| 時間 | `new Date()`、`SimpleDateFormat`、到處 `now()` | `java.time`，「現在」從注入的 `Clock` 拿 | [01 站 7.11](01-java-core/07-string-io-datetime-json.md#711-javatime先選對型別)、[7.15](01-java-core/07-string-io-datetime-json.md#715-clock讓時間邏輯可以被測試) |
| 測試 | JUnit 4 的 `@RunWith`、`org.junit.Test` | JUnit 5（Jupiter）＋ AssertJ | [01 站 11.4](01-java-core/11-testing-junit-mockito.md#114-環境設定與第一個測試) |
| API 回應 | Controller 直接回 Entity | 回 DTO（`record`） | [03 站 3.2](03-rest-api/03-request-response-and-dto-design.md#32-為什麼不能直接回-entity) |
| 交易 | 同一個類別裡呼叫自己的 `@Transactional` 方法 | 自呼叫不經過代理，交易不會生效 | [05 站 2.7.1](05-service/02-transaction-management-in-depth.md#271-情境一自呼叫) |
| Schema | `spring.jpa.hibernate.ddl-auto=update` | Flyway 遷移腳本 | [07 站 6.2.2](07-mysql/06-schema-migration-flyway.md#622-ddl-autoupdate-實測它做了什麼不做什麼-) |
| 關聯查詢 | 迴圈裡呼叫 lazy 關聯的 getter | 先量 SQL 數，再選 `JOIN FETCH`／`@EntityGraph`／`@BatchSize` | [08 站 4.2](08-jpa-mybatis/04-lazy-loading-and-n-plus-1.md#42-n1先把它量出來) |

這張表後面會用兩次：寫進 `CLAUDE.md`（A.6），以及變成 review 的檢查表（A.9）。

---

## A.3 `CLAUDE.md` 是什麼

`CLAUDE.md` 是一個普通的 Markdown 檔。Claude Code 每次開始新的對話，會先把它讀進去，當成這個專案的背景資料。

它不是設定檔，沒有固定欄位。你寫什麼，AI 就多知道什麼。

### 放在哪裡

| 檔案 | 誰會用到 | 要不要 commit |
|------|---------|--------------|
| `~/.claude/CLAUDE.md` | 你自己的所有專案 | 不在任何 repo 裡 |
| `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 這個專案的所有人 | **要**，跟程式碼一起 review |
| `./CLAUDE.local.md` | 只有你、只有這個專案 | **不要**，加進 `.gitignore` |
| `子目錄/CLAUDE.md` | 這個專案，碰到該目錄時 | 要 |

另外，公司 IT 可以在系統目錄放一份組織層級的 `CLAUDE.md`（macOS 是 `/Library/Application Support/ClaudeCode/CLAUDE.md`），每個人都會載入、不能關掉。個人學習用不到。

### 什麼時候讀進去

- **啟動時**：從檔案系統根目錄一路往下，到你啟動 Claude Code 的目錄為止，沿路每一層的 `CLAUDE.md` 和 `CLAUDE.local.md` 都會讀，依序串在一起。
- **用到時**：啟動目錄**底下**的子目錄裡的 `CLAUDE.md`，要等 Claude 第一次讀、寫或編輯那個子目錄裡的檔案時才載入。

第二條對 Maven 多模組專案很有用：`todo-cli/CLAUDE.md` 只在 AI 動到 CLI 模組時才出現，平常不佔空間。

### 用 `/init` 產生初稿

在專案根目錄啟動 Claude Code，輸入：

```
/init
```

它會讀過專案（`pom.xml`、目錄結構、README），產生一份 `CLAUDE.md` 初稿。如果已經有了，它會提出修改建議，不會直接覆蓋。

**初稿要刪，不是照收。** 它會把從 `pom.xml` 抄來的依賴清單、目錄樹也寫進去。這些 AI 自己讀得到，寫進 `CLAUDE.md` 只是每次對話都多付一次成本。A.4 會講哪些該留。

之後要改，直接編輯檔案，或在對話裡輸入 `/memory` 開啟。

### 引用其他檔案：`@路徑`

```markdown
架構說明見 @docs/architecture.md
API 錯誤格式見 @docs/error-codes.md
```

- 路徑相對於**寫這行的那個檔案**，不是你啟動的目錄。
- 被引用的檔案也可以再引用別的，最多四層。
- 寫在 `` `反引號` `` 或程式碼區塊裡的 `@路徑` 不會被當成引用。
- 引用**不會省空間**：被引用的檔案會跟著一起載入。它的用途是讓同一份文件不用寫兩次，例如 README 已經寫了啟動步驟，就引用它。

### 給人看、不給 AI 看的註解

`CLAUDE.md` 裡的 HTML 註解 `<!-- … -->` 會在送給模型之前被拿掉（程式碼區塊裡的除外）。可以拿來寫「這條規則為什麼存在、誰加的」，給之後維護的人看，不佔 AI 的空間。

### 它是「背景資料」，不是「保證」

`CLAUDE.md` 是放進對話裡的文字。AI 大多數時候會照做，但不保證。對話很長、指示互相矛盾、或檔案寫得太長時，越後面的規則越容易被忽略。

**絕對不能發生的事，不能只寫在 `CLAUDE.md`。** A.8 講怎麼擋。

---

## A.4 寫什麼、不寫什麼

### 判斷標準

對每一行問兩個問題：

1. **AI 讀程式碼推得出來嗎？** 推得出來就不用寫（依賴清單、目錄結構、類別名稱）。
2. **它猜錯的話，代價大嗎？** 猜錯只是風格不同，可以不寫；猜錯會壞掉、會浪費好幾輪、會違反架構，就要寫。

兩個問題的答案是「推不出來」＋「代價大」的，才進 `CLAUDE.md`。

### 該寫的六類

| 類別 | 例子 | 為什麼 AI 推不出來 |
|------|------|------------------|
| 命令 | 怎麼跑全部測試、單一測試、起依賴服務 | A.2 那三輪就是證明 |
| 版本基準 | Java 21、Spring Boot 3.2（`jakarta.*`） | 不說的話，它會混用不同版本的寫法 |
| 架構邊界 | 哪些套件不能互相引用、每張表屬於哪個模組 | 編譯得過的違規，看程式碼看不出「不准」 |
| 寫法約定 | 建構子注入、金額用 `BigDecimal`、時間用 `Clock` | 網路上的平均寫法不是這樣（A.2 的表） |
| 禁止事項 | 不改已 commit 的遷移、不自己加依賴 | 這是決定，不是事實，程式碼裡看不到 |
| 完成的定義 | 改完要跑哪個命令、看到什麼才算完成 | 不說的話，它會在「能編譯」時就說做完了 |

### 不該寫的五類

| 類別 | 為什麼 |
|------|-------|
| `pom.xml` 裡的依賴清單、整棵目錄樹 | AI 自己讀得到；每次對話都要多付一次成本 |
| 排版規則（縮排、大括號位置、import 順序） | 交給 formatter 或 Checkstyle，比寫字可靠（A.8） |
| 「寫乾淨的程式碼」「遵循最佳實務」 | 無法檢查，等於沒寫 |
| 密碼、token、內網位址 | `CLAUDE.md` 會 commit 進 repo，內容也會送到模型服務商 |
| 會很快過期的狀態（「目前在做 X 功能」） | 過期的資訊比沒有資訊更糟；這種事在對話裡說就好 |

### 寫成可以檢查的句子

| ❌ 模糊 | ✅ 具體 |
|--------|--------|
| 遵循 Spring 最佳實務 | 用建構子注入，不要在欄位上加 `@Autowired` |
| 注意金額精度 | 金額一律 `BigDecimal`，用字串建構（`new BigDecimal("19.99")`）；測試用 `isEqualByComparingTo` |
| 測試要完整 | 新的 public 方法至少一個成功案例、一個失敗案例；測試名稱用行為描述式（`rejectsBlankTitle`） |
| 不要破壞架構 | 其他模組只能用 `inventory` 的 `InventoryApi`，不能 import `inventory.internal` |
| 記得跑測試 | 完成前跑 `mvn clean verify`，要看到 `BUILD SUCCESS` |

具體的句子有一個共同點：**你可以拿 AI 的產出逐條對，說出它有沒有做到。**

### 理由寫一句就好

```markdown
- 不要改已經 commit 的 `V*.sql`：別人的資料庫可能已經跑過，改了 Flyway 會因為 checksum 不符拒絕啟動。要改就新增下一號。
```

加了理由，AI 碰到規則沒寫到的相近情況，比較能推出對的做法。例如它知道問題出在 checksum，就不會想用「改完再跑 `flyway repair`」繞過去（[07 站 6.5.4](07-mysql/06-schema-migration-flyway.md#654-checksum-mismatch-與-repair-的真相) 實測過：`repair` 只對齊 checksum，表結構還是錯的）。理由寫一句就好，長篇的背景放進被引用的文件或 HTML 註解。

### 長度

官方建議每個 `CLAUDE.md` 控制在 **200 行以內**。越長，每次對話的成本越高，而且規則越多，每一條被遵守的機會越低。

超過了怎麼辦：

- 只跟某些檔案有關的規則 → 搬到 `.claude/rules/`（A.7）。
- 多步驟的流程（「新增一個遷移要做的六件事」）→ 做成 skill（A.9）。
- 長篇背景 → 獨立文件，需要時 AI 自己會讀；確定每次都要的才用 `@` 引用。

---

## A.5 範例一：01 站 Todo 的 `CLAUDE.md`

一個不用框架的 Java 專案，`CLAUDE.md` 可以很短：

```markdown
# Todo CLI

Java 21 的命令列待辦清單。Maven 多模組，依賴方向：
todo-model ← todo-core ← todo-importer ← todo-cli（只能由右往左依賴，反過來不行）。

## 命令（都在專案根目錄執行）
- 全部測試：`mvn -q test`（沒有輸出就是成功）
- 單一測試：`mvn -q test -Dtest=類別#方法 -Dsurefire.failIfNoSpecifiedTests=false`
  （多模組下不加這個參數，其他模組會因為「找不到指定的測試」而失敗）
- 只建一個模組：一定要加 `-am`，例如 `mvn -q test -pl todo-core -am`
- 打包：`mvn -q package`，產出 `todo-cli/target/todo-cli.jar`

## 寫法
- 時間：「現在」一律從建構子注入的 `Clock` 拿，不要直接呼叫 `Instant.now()`
- 檔案 IO 用 `java.nio.file`，不用 `java.io.File`
- 例外：業務錯誤丟 `exception` 套件裡的自訂例外，不要丟 `RuntimeException`
- 測試：JUnit 5 + AssertJ；方法名用行為描述式（`marksDoneAndNotifies`），加 `@DisplayName` 寫中文
- 有狀態的依賴（Repository）用 fake，不要用 Mockito mock

## 完成的定義
- `mvn -q test` 沒有輸出（包含 `ArchitectureTest` 的分層規則）
```

二十幾行。每一行都是 AI 從程式碼推不太出來、或推錯會浪費時間的事。依賴清單、目錄樹、每個類別做什麼，全都沒寫。

---

## A.6 範例二：12 站 shop 的 `CLAUDE.md`

Spring Boot 專案的規矩多得多，但原則一樣：

```markdown
# shop：小型電商訂單系統

Spring Boot 3.2.5、Java 21、Maven。模組化單體（package-by-module）。
MySQL 8、Redis、RabbitMQ 都用 docker compose 起。

## 命令
- 全部測試：`mvn clean test`（Testcontainers 自己起 MySQL／Redis／RabbitMQ，只要 Docker 在跑；約 4 分鐘）
- 單一測試：`mvn test -Dtest=PlaceOrderServiceTest#類別裡的方法名`
- 實驗用的測試（`@Tag("experiment")`）預設不跑；要跑加 `-Pexperiments`，連的是 compose 那一組
- 本機啟動：`docker compose up -d --wait`，再 `mvn spring-boot:run`

## 架構（違反時 `ModuleBoundaryTest` 會失敗）
- 模組在 `com.example.shop.<模組>`：account、cart、catalog、inventory、ordering、
  payment、notification、reporting、shared
- 模組對外只有 `XxxApi` 介面；`internal` 子套件不能被其他模組 import
- 跨模組只傳 id，不建立 JPA 關聯
- 每張表只屬於一個模組，擁有者寫在該模組的 `package-info.java`；不要查別人的表
- `shared` 只放設定與跨模組的工具，不放業務邏輯

## 寫法
- 建構子注入；不要用 `@Autowired` 欄位注入
- import 一律 `jakarta.*`，不要 `javax.persistence`／`javax.validation`
- 金額 `BigDecimal`，用字串建構；時間 `java.time`，「現在」從注入的 `Clock` bean 拿
- Controller 只收發 DTO（`record`），不回 Entity；錯誤回 `ProblemDetail`
- 寫入走 JPA，報表查詢走 MyBatis；MyBatis mapper 禁用 `${}`

## 資料庫
- Schema 只透過 Flyway：`src/main/resources/db/migration/V<n>__<說明>.sql`
- 已經 commit 的 V 腳本不能改，要改就新增下一號（詳見 `.claude/rules/flyway.md`）

## 不要做
- 不要改 `pom.xml` 的版本號、不要新增依賴：先提出來問
- 測試失敗時不要改斷言的期望值、不要加 `@Disabled` 讓它通過：先回報原因

## 完成的定義
- `mvn clean verify` 是 `BUILD SUCCESS`（包含 ArchUnit 邊界規則與覆蓋率門檻）
- 回報時列出改了哪些檔案、新增了哪些測試
```

幾個值得注意的地方：

- **架構那一段寫了「違反時哪個測試會失敗」。** 這同時告訴 AI 兩件事：規則是什麼，以及它可以用什麼方法自己驗證。12 站的 `ModuleBoundaryTest`（[1.6.2](12-capstone/01-architecture-and-module-design.md#162-moduleboundarytest把-034-寫成-6-條規則)）就是這條規則的「執行版」。
- **「不要做」那一段是在保護你。** AI 被要求「讓測試通過」時，改斷言、加 `@Disabled` 是最省事的路。不明說的話，它有時候真的會這樣做。
- **沒有任何依賴清單、類別清單。** 模組名稱列出來，是因為它們同時是架構規則的一部分。

### `CLAUDE.local.md`：只屬於你的設定

你的 MySQL 跑在 3307 埠、你習慣用中文回報、你在自己的筆電上不想讓它跑超過五分鐘的測試，這些不該 commit 給全組：

```markdown
<!-- CLAUDE.local.md：已加進 .gitignore -->
- 我的 compose 改過埠：MySQL 3307、Redis 6380
- 回報一律用繁體中文
```

---

## A.7 `.claude/rules/`：只在需要時載入的規則

有些規則只跟特定檔案有關。Flyway 腳本怎麼寫，在改 Controller 的時候完全用不到；放在 `CLAUDE.md` 裡，每次對話都要付它的成本。

把它們放進 `.claude/rules/`，加上 `paths`：

```markdown
<!-- .claude/rules/flyway.md -->
---
paths:
  - "src/main/resources/db/migration/**"
---

# Flyway 遷移腳本

- 檔名 `V<n>__<說明>.sql`，n 是目前最大版本號 + 1；說明用小寫加底線
- 已經 commit 的 V 腳本不能改：別人的資料庫可能已經跑過，改了 checksum 會對不上
- 一個腳本只做一件事；DDL 和資料修正分開（MySQL 的 DDL 會隱式提交，混在一起失敗時會留下一半）
- 大表（orders、order_items、inventory_ledger）加欄位或索引：寫出預期的 ALGORITHM，並說明會不會鎖表
- 改完跑 `mvn test -Dtest=EntitySchemaDriftTest`，確認 Entity 和 schema 一致
```

```markdown
<!-- .claude/rules/tests.md -->
---
paths:
  - "src/test/**/*.java"
---

# 測試

- JUnit 5 + AssertJ；不要用 JUnit 4 的 `org.junit.Test`、`@RunWith`
- 方法名用行為描述式（`rejectsWhenStockInsufficient`），`@DisplayName` 寫中文
- 需要資料庫的測試用 `TestInfra` 起的容器，不要連 compose 那一組
- `BigDecimal` 用 `isEqualByComparingTo` 比較，不要用 `isEqualTo`
- 不要用 `Thread.sleep` 等非同步結果，用 Awaitility
```

規則怎麼載入：

| 寫法 | 什麼時候載入 |
|------|------------|
| 沒有 `paths` | 啟動時就載入，效果跟寫在 `.claude/CLAUDE.md` 一樣 |
| 有 `paths` | Claude 讀、寫、編輯符合的檔案時才載入 |

- `paths` 的路徑相對於 `.claude` 所在的目錄，`**` 代表任意層目錄。
- `.claude/rules/` 底下可以再分資料夾，所有 `.md` 都會被找到。
- 個人的規則可以放 `~/.claude/rules/`，對你的所有專案生效。

### 多模組專案：用子目錄的 `CLAUDE.md`

Maven 多模組還有另一個選擇：在模組目錄裡放 `CLAUDE.md`。

```
todo/
├── CLAUDE.md                 ← 全專案：命令、依賴方向、完成的定義
├── todo-importer/
│   └── CLAUDE.md             ← 併發匯入的規矩（只在動到這個模組時載入）
└── todo-cli/
    └── CLAUDE.md             ← 輸出格式、結束碼的約定
```

兩種做法的差別：子目錄的 `CLAUDE.md` 跟著模組走，模組搬家或拆出去時一起帶走；`.claude/rules/` 集中在一個地方，而且可以用 glob 跨目錄（例如「所有模組的測試」）。

---

## A.8 只寫不夠：用工具擋住

`CLAUDE.md` 是請求，不是保證。真正不能發生的事，要交給**不會忘記的東西**：

| 你想要的 | 寫在 `CLAUDE.md` | 用什麼擋 | 課程出處 |
|---------|-----------------|---------|---------|
| 模組邊界 | 大多數時候會遵守 | ArchUnit 測試，違規就紅 | [12 站 1.6.2](12-capstone/01-architecture-and-module-design.md#162-moduleboundarytest把-034-寫成-6-條規則) |
| 依賴版本、禁用的依賴 | 可能忘 | `maven-enforcer-plugin`，違規建置失敗 | [01 站第 10 章 ⑤](01-java-core/10-build-tools-maven-gradle.md#-maven-enforcer-plugin把約定變成建置失敗) |
| `new BigDecimal(double)` 這類 bug 模式 | 可能忘 | Error Prone／SpotBugs | [01 站第 10 章 ⑦](01-java-core/10-build-tools-maven-gradle.md#-靜態檢查三兄弟checkstylespotbugserror-prone) |
| 不改已 commit 的遷移 | 可能忘 | **PreToolUse hook**（本節） | [07 站 6.5.4](07-mysql/06-schema-migration-flyway.md#654-checksum-mismatch-與-repair-的真相) |
| 不讀 `.env`、不跑危險命令 | 可能忘 | **權限設定**（本節） | — |
| 排版 | 不用寫 | formatter（本節最後） | — |

Java 在這裡有一個很大的優勢：**編譯器、測試、ArchUnit、enforcer 都是現成的自動回饋。** AI 每改一次就跑一次，錯了它自己看得到、自己修。所以 `CLAUDE.md` 裡最值得寫的一行，往往是「完成前跑什麼命令」。

### 權限設定：`.claude/settings.json`

Claude Code 執行命令、讀寫檔案前會問你。常用又安全的命令可以先允許，危險的先禁止：

```json
{
  "permissions": {
    "allow": [
      "Bash(mvn test *)",
      "Bash(mvn -q test *)",
      "Bash(mvn clean test *)",
      "Bash(mvn clean verify *)",
      "Bash(docker compose ps *)"
    ],
    "ask": [
      "Bash(docker compose down *)",
      "Bash(git push *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

- `Bash(mvn test *)`：`mvn test` 開頭的命令都允許，包含 `mvn test -Dtest=…`。注意 `./mvnw test` 是另一個命令，要另外寫一條。
- `ask`：每次都要你確認。`docker compose down -v` 會刪掉資料庫的 volume，值得多按一次。
- `deny` 最優先：deny 擋住的，allow 寫得再細也打不開。

設定檔有三個位置：

| 檔案 | 用途 |
|------|------|
| `.claude/settings.json` | 專案共用，commit 進 repo |
| `.claude/settings.local.json` | 只有你；對話裡選「Yes, and don't ask again」會寫到這裡 |
| `~/.claude/settings.json` | 你的所有專案 |

### Hook：在 AI 動手之前攔下來

Hook 是你寫的 shell 命令，在特定時間點由 Claude Code 執行，**不經過 AI 的判斷**。最常用的兩個時間點：

| 事件 | 時間點 | 典型用途 |
|------|-------|---------|
| `PreToolUse` | 工具執行**之前** | 檢查要改的檔案，不該改就擋下 |
| `PostToolUse` | 工具執行**之後** | 格式化剛改的檔案、跑快速檢查 |

例子：擋住「修改已經 commit 的 Flyway 腳本」。

`.claude/hooks/guard-migrations.sh`：

```bash
#!/usr/bin/env bash
# PreToolUse（Edit / Write）：擋住修改已經 commit 的 Flyway 遷移腳本
# Claude Code 會把這次工具呼叫的內容用 JSON 從 stdin 傳進來
f=$(jq -r '.tool_input.file_path // empty')

# 不是遷移腳本：放行
case "$f" in
  */src/main/resources/db/migration/V*.sql) ;;
  *) exit 0 ;;
esac

# 還沒 commit 過的新腳本：放行（剛寫的可以改）
[ -z "$(git log -1 --format=%h -- "$f" 2>/dev/null)" ] && exit 0

# exit 2 = 擋下這次工具呼叫，stderr 的內容會回給 AI
echo "$f 已經 commit 過。別人的資料庫可能已經跑過它，改了會讓 Flyway 的 checksum 對不上、應用程式起不來。請新增下一號的 V 腳本。" >&2
exit 2
```

```bash
chmod +x .claude/hooks/guard-migrations.sh
# 需要 jq：macOS `brew install jq`、Ubuntu／WSL2 `sudo apt install jq`
```

在 `.claude/settings.json` 掛上去（跟 `permissions` 放在同一個檔案）：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/guard-migrations.sh" }
        ]
      }
    ]
  }
}
```

- `matcher` 是工具名稱的正規表達式；`Edit|Write` 代表編輯和寫入檔案。
- `$CLAUDE_PROJECT_DIR` 是專案根目錄，不管 AI 當下在哪個目錄都找得到腳本。
- 結束碼：`0` 放行；`2` 擋下，stderr 回給 AI；其他值是 hook 本身出錯，會顯示警告但不擋。

**不用開 Claude Code 也能測。** 自己餵一段 JSON 進去：

```bash
echo '{"tool_name":"Edit","tool_input":{"file_path":"'"$PWD"'/src/main/resources/db/migration/V1__init.sql"}}' \
  | .claude/hooks/guard-migrations.sh; echo "exit=$?"
```

```
/…/shop/src/main/resources/db/migration/V1__init.sql 已經 commit 過。別人的資料庫可能已經跑過它，…
exit=2
```

換成還沒 commit 的 `V2__….sql`、或一個 `.java` 檔，結束碼都是 `0`。

> ⚠️ 這個 hook 擋的是 AI，不是人。你自己用編輯器改還是改得到；真正的最後一道防線仍然是 Flyway 啟動時的 checksum 驗證（[07 站 6.5.4](07-mysql/06-schema-migration-flyway.md#654-checksum-mismatch-與-repair-的真相)）。hook 的價值是讓 AI 在動手的那一刻就知道不行，而不是等到別人的環境起不來。

### 格式化：`PostToolUse`

如果專案用 google-java-format，可以讓每次改完 `.java` 檔就自動排版，排版規則就完全不用寫進 `CLAUDE.md`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path // empty'); case \"$f\" in *.java) google-java-format --replace \"$f\" ;; esac"
          }
        ]
      }
    ]
  }
}
```

`PostToolUse` 在檔案已經改完之後才執行，結束碼 `2` 也無法撤銷修改，只會把訊息回給 AI。所以「擋」要用 `PreToolUse`，「事後整理」才用 `PostToolUse`。

在對話裡輸入 `/hooks` 可以看目前生效的 hook。

---

## A.9 Skills：把重複的流程打包

### 跟 `CLAUDE.md` 差在哪

| | `CLAUDE.md` | Skill |
|-|------------|-------|
| 什麼時候載入 | 每次對話開始，整份 | 啟動時只載入**名稱和說明**；用到時才載入全文 |
| 適合放 | 每次都要知道的事實與規則 | 多步驟的做事流程 |
| 怎麼觸發 | 自動 | AI 判斷需求符合說明時自動用；或你輸入 `/名稱` |

「新增一個 Flyway 遷移要做的六件事」寫在 `CLAUDE.md` 裡，每次對話都要付成本，但一百次對話裡可能只用到三次。做成 skill，平常只佔一行說明。

### 檔案結構

```
.claude/skills/
├── new-migration/
│   └── SKILL.md
└── java-review/
    └── SKILL.md
```

- 專案的 skill 放 `.claude/skills/<名稱>/SKILL.md`，commit 進 repo 跟大家共用。
- 個人的放 `~/.claude/skills/<名稱>/SKILL.md`。
- 同一個資料夾可以放範本、腳本等輔助檔案，在 `SKILL.md` 裡提到它們，AI 需要時會去讀。
- `SKILL.md` 建議 500 行以內。

舊版的 `.claude/commands/<名稱>.md`（自訂斜線命令）已經併進 skill，仍然可以用；新寫的用 skill。

### 範例一：新增 Flyway 遷移

```markdown
---
name: new-migration
description: 新增 Flyway 遷移腳本。需要改資料表結構、加索引或修正資料時使用。
argument-hint: <說明，例如 add_order_note>
---

## 目前最新的遷移

!`ls src/main/resources/db/migration | sort -V | tail -5`

## 步驟

1. 新檔名：`V<上面最大的版本號 + 1>__$ARGUMENTS.sql`，放在 `src/main/resources/db/migration/`
2. 一個腳本只做一件事；DDL 和資料修正分成兩個腳本
3. 對大表（orders、order_items、inventory_ledger）加欄位或索引：
   寫出預期的 ALGORITHM（INSTANT／INPLACE／COPY），說明會不會鎖表
4. 如果 Entity 要跟著改，一起改
5. 跑 `mvn test -Dtest=EntitySchemaDriftTest`，確認 Entity 和 schema 一致
6. 回報：新檔名、做了什麼、上線時要不要停機或分批
```

兩個特別的語法：

- `` !`命令` ``：skill 被使用時，**先執行這個命令**，把輸出貼進內容裡，AI 看到的是實際的檔案清單。這比要它「自己去看最新的版本號」可靠，它不會漏看，也不用多花一輪。命令失敗的話，這次呼叫會中止。
- `$ARGUMENTS`：你輸入 `/new-migration add_order_note` 時，會被換成 `add_order_note`。

`sort -V` 是「版本排序」，跟 Flyway 一樣把版本號當數字比（07 站 6.3.4）：

```bash
ls src/main/resources/db/migration | sort      # V10__… V1__… V2__… V9__…   ← 字典序，V10 排最前面
ls src/main/resources/db/migration | sort -V   # V1__… V2__… V9__… V10__…   ← 版本序
```

用一般的 `sort`，`tail` 拿到的是 `V9`，AI 就會新增一個重複的 `V10`。

### 範例二：依專案的檢查表 review

把 A.2 那張表變成一個 review 流程：

```markdown
---
name: java-review
description: 依照本專案的 Java 檢查表審查還沒 commit 的改動。使用者要求 review、檢查改動、或準備 commit 時使用。
allowed-tools: Read Grep Glob Bash(git diff *) Bash(git status *)
context: fork
---

## 改動範圍

!`git status --short`

!`git diff HEAD --stat`

## 只看這次改到的檔案，逐項檢查

1. import 有沒有 `javax.persistence`、`javax.validation`、`javax.servlet`（本專案是 `jakarta.*`）
2. 有沒有 `@Autowired` 欄位注入
3. 金額有沒有用 `double`／`float`，或 `new BigDecimal(<浮點數>)`
4. 有沒有 `new Date()`、`Instant.now()`、`LocalDateTime.now()`（應該從注入的 `Clock` 拿）
5. Controller 有沒有直接回傳 Entity
6. `@Transactional` 方法有沒有被同一個類別裡的其他方法直接呼叫
7. 有沒有 `catch (Exception e)` 之後只記 log 就繼續
8. 有沒有 import 其他模組的 `internal` 套件、或查了不屬於自己模組的表
9. `pom.xml` 有沒有新增依賴或改版本
10. 測試：有沒有沒有斷言的測試、有沒有 stub 了正在受測的東西、
    有沒有新加的 `@Disabled`、有沒有改了既有斷言的期望值

## 輸出

每個問題一行：`檔案:行號 — 問題 — 建議修法`。沒問題的項目不要列。
最後一行：建議跑的測試命令。
```

- `allowed-tools`：這個 skill 執行時，這些工具不用再問你。只給讀檔和 `git diff`，它就改不了任何東西。
- `context: fork`：在獨立的子代理裡跑。review 要讀很多檔案，放在子代理裡，主對話只收到最後那份清單，不會被一堆檔案內容塞滿。
- 第 10 項對應 01 站 11.21 的「[找出四個假測試](01-java-core/11-testing-junit-mockito.md#練習-1找出四個假測試)」：AI 寫的測試全綠，不代表它有測到東西。

### 常用的 frontmatter 欄位

| 欄位 | 用途 |
|------|------|
| `name` | 斜線命令的名稱；不寫就用資料夾名稱 |
| `description` | **最重要**。AI 靠它判斷什麼時候該用這個 skill；寫清楚「做什麼」和「什麼時候用」 |
| `argument-hint` | 輸入 `/名稱` 時顯示的參數提示 |
| `allowed-tools` | 這個 skill 執行時不用再問的工具 |
| `disable-model-invocation: true` | 只能由你手動 `/名稱` 觸發，AI 不會自己用。有副作用的流程（部署、發版）加這個 |
| `context: fork` | 在獨立的子代理裡執行 |

### 什麼該做成 skill

- 同樣的指示你已經在對話裡打過第三次。
- 有固定步驟、而且步驟的順序很重要（遷移、發版、升級依賴）。
- 需要先收集資料才能做（`` !`命令` `` 的用途）。

只有一兩句話的規則，放 `CLAUDE.md` 或 `.claude/rules/` 就好，不用做成 skill。

---

## A.10 現成的工具：哪些值得裝

### Claude Code 內建的

| 命令／操作 | 用途 |
|-----------|------|
| `/init` | 產生 `CLAUDE.md` 初稿（A.3） |
| `/memory` | 編輯 `CLAUDE.md` |
| `/context` | 看目前的對話空間被什麼佔掉；`CLAUDE.md` 太長在這裡看得出來 |
| `/clear`、`/compact` | 換新任務時清掉對話；或把長對話壓縮成摘要 |
| 按 `Shift+Tab` 切換到 plan mode | AI 只讀、只規劃，不改檔案；計畫你同意後才動手（A.13） |
| `/code-review` | 找出目前改動裡的 bug |
| `/security-review` | 針對安全問題 review 目前分支的改動 |
| `/simplify` | 找出改動裡可以重用、簡化的地方，並直接修改 |
| `/skills`、`/hooks`、`/permissions` | 看目前生效的 skill、hook、權限 |

`/code-review` 是通用的；A.9 的 `java-review` 是**你的專案**的檢查表。兩個不衝突，可以都用。

### Java LSP 外掛：`jdtls-lsp`

Claude Code 預設是用文字搜尋在讀程式碼，改完要等跑 `mvn` 才知道有沒有編譯錯誤。裝了 Java 的語言伺服器（Eclipse JDT Language Server），每次改完檔案，它馬上拿到編譯錯誤和警告，也能做「跳到定義」「找所有引用」這類 IDE 才有的操作。

```bash
# 1. 先裝 jdtls 本體，並確認啟動 claude 的 shell 找得到它
brew install jdtls        # macOS；其他平台見外掛的 README
which jdtls
```

```
# 2. 在 Claude Code 裡安裝外掛（來自官方外掛市集 claude-plugins-official）
/plugin install jdtls-lsp@claude-plugins-official
```

第一次編輯 `.java` 檔時會啟動。沒有作用的話，在 `/plugin` 的 Errors 分頁看是不是出現 `Executable not found in $PATH: "jdtls"`。

外掛的說明：<https://github.com/anthropics/claude-plugins-official/tree/main/plugins/jdtls-lsp>

### MCP：讓 AI 連到外部工具

MCP（Model Context Protocol）讓 AI 使用外部系統提供的工具。新增一個 MCP server：

```bash
# HTTP 型
claude mcp add --transport http <名稱> <網址>

# 本機程式型（-- 後面是啟動命令）
claude mcp add --transport stdio <名稱> -- <命令> [參數...]

# --scope project：寫進專案根目錄的 .mcp.json，commit 後全組共用
# 不加 --scope：預設 local，只有你、只有這個專案
```

對 Java 專案常見的幾種：

| MCP server | 提供什麼 | 怎麼開 |
|-----------|---------|-------|
| IntelliJ IDEA 內建 | 讓 AI 用 IDE 的能力：檔案的錯誤與警告、符號查詢、重新命名重構、執行 run configuration | 2025.2 起內建。2026.3 在 `Settings → AI → MCP Server` 勾選啟用（2025.3 在 `Settings → Tools → MCP Server`），可以直接幫 Claude Code 寫好設定 |
| Context7 | 查函式庫**目前版本**的文件與範例，減少 AI 寫出舊版 API | `npx ctx7 setup --claude` |
| 資料庫 | 查 schema、看資料 | 見下面的注意事項 |

IntelliJ 的 MCP server 有一個「brave mode」：AI 執行終端命令或 run configuration 時不再逐次確認。學習階段不要開。

**連資料庫要特別小心。** 讓 AI 連資料庫查 schema、看資料很方便，但：

- 只連本機或測試用的資料庫，**不要連正式環境**。
- 用唯讀帳號。AI 寫錯一句 `UPDATE` 沒有 `WHERE`，跟人寫錯的後果一樣。
- 連線資訊用環境變數，不要寫死在 commit 進 repo 的 `.mcp.json` 裡。

**不要什麼都裝。** 每個 MCP server 的工具說明都會佔用對話空間，裝了用不到的，只是讓每次對話變貴。

### 別人寫好的 skill 去哪找

- Claude Code 裡輸入 `/plugin`，在 Discover 分頁瀏覽官方外掛市集。外掛可以一次帶來 skill、hook、子代理和 MCP 設定。
- JetBrains 公開了一批自己驗證過的 skill：<https://github.com/JetBrains/skills>，有 Spring MVC、Spring Security、DI 相關的，但範例偏 Kotlin，拿來參考寫法比直接套用合適。

**裝別人的 skill 之前先讀過。** skill 可以帶 `` !`命令` `` 和腳本，被使用時會在你的電腦上執行。跟你不會在沒看過的情況下跑別人的 shell script 一樣。

### 確定性的工具，比 AI 更適合的工作

有些工作有現成的、結果固定的工具，交給它們比交給 AI 可靠：

| 工作 | 工具 | 課程出處 |
|------|------|---------|
| Spring Boot 2 → 3 的大量機械式修改 | OpenRewrite | [02 站 9.12](02-spring-boot/09-spring-boot-3-and-pitfalls.md#912-用-openrewrite-自動化) |
| 排版 | google-java-format、Spotless | — |
| 找出可升級的依賴 | `versions-maven-plugin` | [01 站第 10 章 ⑥](01-java-core/10-build-tools-maven-gradle.md#-versions-maven-plugin升級依賴) |

比較好的分工是：**OpenRewrite 做機械式的替換，AI 處理它做不到的部分**（9.12「OpenRewrite 能做與不能做」列的那些），最後由你 review。

---

## A.11 用 Codex：同一套做法換一個工具

A.3～A.10 的做法不綁定工具：寫什麼、不寫什麼、用工具擋、把流程做成 skill。換成 OpenAI 的 Codex，原則全部一樣，不一樣的是檔名、設定格式，以及幾個行為上的差異。這一節照 A.3～A.10 的順序走一次，只講不一樣的地方。

| Claude Code | Codex | 對應章節 |
|-------------|-------|---------|
| `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` | A.3 |
| `CLAUDE.md`（專案） | `AGENTS.md` | A.3 |
| `@路徑` 引用 | 沒有；寫了也只是一段文字 | A.3 |
| `CLAUDE.local.md`（個人、不 commit） | 沒有直接對應；個人的規矩放 `~/.codex/AGENTS.md` | A.6 |
| `.claude/rules/` ＋ `paths` | 沒有依檔案載入的規則 | A.7 |
| `.claude/settings.json` 的權限 | `config.toml` 的 `approval_policy`、`sandbox_mode`，加上命令規則 | A.8 |
| `.claude/settings.json` 的 hook | `.codex/hooks.json` | A.8 |
| `.claude/skills/` | `.agents/skills/` | A.9 |
| `/plugin`、`jdtls-lsp` 外掛 | `/plugins`；沒有 Java LSP 外掛 | A.10 |

### `AGENTS.md`：什麼時候讀進去

```
~/.codex/AGENTS.md            ← 全域：你的所有專案
todo/AGENTS.md                ← git 根目錄
todo/todo-core/AGENTS.md      ← 一路往下，到你啟動 Codex 的目錄為止
```

- 從 git 根目錄往下走到目前目錄，每一層依序找 `AGENTS.override.md` → `AGENTS.md` → 設定裡的備用檔名，**每層只取第一個找到的**。
- 全部串在一起，越靠近目前目錄的排越後面，衝突時以它為準。
- `AGENTS.override.md` 只蓋掉**同一層**的 `AGENTS.md`，上層的照樣載入。用途是暫時換一套規則又不想刪掉原檔：刪掉 override 就恢復。
- 專案層的檔案合併後上限是 32 KiB（`project_doc_max_bytes`），超過的部分不會讀進去。A.4 的「控制長度」在這裡是硬性限制。

跟 Claude Code 最大的差別：Codex 只讀「git 根目錄到你啟動的目錄」**這一條路上**的檔案。在 `todo/` 啟動的話，`todo-cli/AGENTS.md` 不會自動載入；Claude Code 則會在碰到 `todo-cli/` 裡的檔案時才補讀。想讓某個模組的規則生效，就在那個模組目錄裡啟動 Codex。

**`/init`**：在 Codex 裡輸入 `/init`，會在目前目錄產生一份 `AGENTS.md` 骨架。跟 A.3 講的一樣，它是初稿，刪到只剩 A.4 的六類再 commit。

想確認它到底讀進了什麼，可以把模型實際收到的輸入印出來（JSON）：

```bash
codex debug prompt-input
```

**讓 Codex 也讀 `CLAUDE.md`。** 專案只有 `CLAUDE.md` 時，在 `~/.codex/config.toml` 加上備用檔名：

```toml
# ~/.codex/config.toml
project_doc_fallback_filenames = ["CLAUDE.md"]
```

沒有 `AGENTS.md` 的那一層，就會改讀 `CLAUDE.md`。但只解決一半：`CLAUDE.md` 裡的 `@引用` Codex 不會展開，`.claude/rules/` 它也不讀。團隊兩種工具並用時，用 A.12「以 `AGENTS.md` 為主」的做法。

### 範例：shop 的 `AGENTS.md`

內容大致就是 A.6 的 `CLAUDE.md`，但有兩件事要改寫：

1. **沒有 `.claude/rules/`**：A.7 放在 `flyway.md`、`tests.md` 的規則要搬回主檔。在子目錄放 `AGENTS.md` 也沒用：從專案根目錄啟動時，`src/main/resources/db/migration/` 不在「根目錄到啟動目錄」這條路上，那裡的 `AGENTS.md` 永遠不會被讀到。
2. **多一段 sandbox 的指示**：Codex 預設的 sandbox 會擋住 Maven 下載依賴（下面「用工具擋」會講）。不先說清楚，它可能為了讓命令跑得動而加上 `-o` 或 `-DskipTests`。

```markdown
# shop：小型電商訂單系統

Spring Boot 3.2.5、Java 21、Maven。模組化單體（package-by-module）。
MySQL 8、Redis、RabbitMQ 都用 docker compose 起。

## 命令
- 全部測試：`mvn clean test`（Testcontainers 自己起 MySQL／Redis／RabbitMQ，只要 Docker 在跑；約 4 分鐘）
- 單一測試：`mvn test -Dtest=PlaceOrderServiceTest#類別裡的方法名`
- 實驗用的測試（`@Tag("experiment")`）預設不跑；要跑加 `-Pexperiments`，連的是 compose 那一組
- 本機啟動：`docker compose up -d --wait`，再 `mvn spring-boot:run`
- 命令被 sandbox 擋下（下載依賴、連 Docker）時，申請在 sandbox 外執行；
  不要改用 `-o`、`-DskipTests` 或刪測試來繞過

## 架構（違反時 `ModuleBoundaryTest` 會失敗）
- 模組在 `com.example.shop.<模組>`：account、cart、catalog、inventory、ordering、
  payment、notification、reporting、shared
- 模組對外只有 `XxxApi` 介面；`internal` 子套件不能被其他模組 import
- 跨模組只傳 id，不建立 JPA 關聯
- 每張表只屬於一個模組，擁有者寫在該模組的 `package-info.java`；不要查別人的表
- `shared` 只放設定與跨模組的工具，不放業務邏輯

## 寫法
- 建構子注入；不要用 `@Autowired` 欄位注入
- import 一律 `jakarta.*`，不要 `javax.persistence`／`javax.validation`
- 金額 `BigDecimal`，用字串建構；時間 `java.time`，「現在」從注入的 `Clock` bean 拿
- Controller 只收發 DTO（`record`），不回 Entity；錯誤回 `ProblemDetail`
- 寫入走 JPA，報表查詢走 MyBatis；MyBatis mapper 禁用 `${}`

## 資料庫（Flyway）
- Schema 只透過 Flyway：`src/main/resources/db/migration/V<n>__<說明>.sql`，n 是目前最大版本號 + 1
- 已經 commit 的 V 腳本不能改：別人的資料庫可能已經跑過，改了 checksum 會對不上。要改就新增下一號
- 一個腳本只做一件事；DDL 和資料修正分開（MySQL 的 DDL 會隱式提交）
- 大表（orders、order_items、inventory_ledger）加欄位或索引：寫出預期的 ALGORITHM，並說明會不會鎖表
- 改完跑 `mvn test -Dtest=EntitySchemaDriftTest`，確認 Entity 和 schema 一致

## 測試
- JUnit 5 + AssertJ；不要用 JUnit 4 的 `org.junit.Test`、`@RunWith`
- 方法名用行為描述式（`rejectsWhenStockInsufficient`），`@DisplayName` 寫中文
- 需要資料庫的測試用 `TestInfra` 起的容器，不要連 compose 那一組
- `BigDecimal` 用 `isEqualByComparingTo` 比較；不要用 `Thread.sleep` 等非同步結果，用 Awaitility

## 不要做
- 不要改 `pom.xml` 的版本號、不要新增依賴：先提出來問
- 測試失敗時不要改斷言的期望值、不要加 `@Disabled` 讓它通過：先回報原因

## 完成的定義
- `mvn clean verify` 是 `BUILD SUCCESS`（包含 ArchUnit 邊界規則與覆蓋率門檻）
- 回報時列出改了哪些檔案、新增了哪些測試
```

這份比 A.6 的 `CLAUDE.md` 長，因為 A.7 的規則搬回來了，每次對話都要付它的成本。規則不多時這個代價很小；這份檔案也可以直接當 A.12 講的「多種工具共用的那一份」。

### 用工具擋：sandbox、命令規則與 hook

#### 權限與 sandbox

```toml
# ~/.codex/config.toml
approval_policy = "on-request"     # on-request：需要時才問；never：從不問
sandbox_mode = "workspace-write"   # read-only｜workspace-write｜danger-full-access
```

這個組合就是 Codex 的 Auto 模式：可以改專案目錄裡的檔案、可以執行命令，超出範圍時才問你。在 Codex 裡輸入 `/permissions` 可以切換成 Read Only 等其他模式。專案目錄裡也可以放 `.codex/config.toml`，但專案要先被標為信任（trusted）才會生效。

**Java 專案要注意 sandbox 的兩個限制**：`workspace-write` 預設**不開網路**，而且**只能寫專案目錄**。Maven 下載依賴要連網，還要寫進 `~/.m2/repository`，兩件事都在範圍外，所以 Codex 跑 `mvn test` 時會先問你要不要讓這個命令在 sandbox 外執行。要常態放寬，只開需要的部分：

```toml
# ~/.codex/config.toml
[sandbox_workspace_write]
network_access = true
writable_roots = ["/Users/你的帳號/.m2/repository"]   # Linux／WSL2 是 /home/你的帳號/.m2/repository
```

不要為了省事改成 `danger-full-access`，那等於整台電腦都可以寫。

#### 命令規則（實驗性功能）

相當於 Claude Code 的 `permissions.ask`／`deny`，寫在 `~/.codex/rules/default.rules`（專案層是 `.codex/rules/`），語法是 Starlark：

```python
prefix_rule(
    pattern = ["docker", "compose", "down"],
    decision = "prompt",          # allow｜prompt｜forbidden；多條命中時取最嚴格的
    justification = "down -v 會刪掉資料庫的 volume",
)
```

不用開 Codex 就能測：

```bash
codex execpolicy check --pretty --rules ~/.codex/rules/default.rules -- docker compose down -v
```

你在 Codex 裡核准命令時選「以後都允許」，它也是寫進這個檔案。

#### Hook：Codex 版的 `guard-migrations.sh`

Codex 也有 `PreToolUse`、`PostToolUse`，結束碼 `2` 擋下、stderr 回給模型，規則和 A.8 一樣。但 A.8 的腳本不能直接搬，因為 Codex 改檔案的方式不同：

| | Claude Code | Codex |
|-|------------|-------|
| 改檔案的工具 | `Edit`、`Write` | 一律是 `apply_patch` |
| 檔案路徑在哪裡 | `tool_input.file_path` | 沒有這個欄位；整段 patch 文字在 `tool_input.command`，路徑在 `*** Update File: …` 這種行裡 |
| 路徑格式 | 絕對路徑 | 可能是相對路徑（以 `cwd` 為準），也可能是絕對路徑 |
| 一次改幾個檔 | 一個 | 一個 patch 可以同時改好幾個檔 |
| 專案根目錄 | `$CLAUDE_PROJECT_DIR` | 沒有對應的變數；hook 在 session 的 `cwd` 執行，用 `git rev-parse --show-toplevel` 找 |

`.codex/hooks/guard-migrations.sh`：

```bash
#!/usr/bin/env bash
# Codex PreToolUse（apply_patch）：擋住修改、刪除已經 commit 的 Flyway 遷移腳本
input=$(cat)
cwd=$(jq -r '.cwd' <<<"$input")
patch=$(jq -r '.tool_input.command // empty' <<<"$input")

# patch 裡「*** Update File: 路徑」「*** Delete File: 路徑」是要改、要刪的檔案（Add File 是新增，不擋）
while IFS= read -r f; do
  case "$f" in
    src/main/resources/db/migration/V*.sql | */src/main/resources/db/migration/V*.sql) ;;
    *) continue ;;
  esac
  case "$f" in
    /*) ;;                 # 絕對路徑
    *) f="$cwd/$f" ;;      # 相對路徑：以 session 的 cwd 為準
  esac
  if [ -n "$(git -C "$cwd" log -1 --format=%h -- "$f" 2>/dev/null)" ]; then
    echo "$f 已經 commit 過。別人的資料庫可能已經跑過它，改了會讓 Flyway 的 checksum 對不上、應用程式起不來。請新增下一號的 V 腳本。" >&2
    exit 2
  fi
done < <(sed -nE 's/^\*\*\* (Update|Delete) File: (.+)$/\2/p' <<<"$patch")
exit 0
```

`.codex/hooks.json`：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^apply_patch$",
        "hooks": [
          {
            "type": "command",
            "command": "\"$(git rev-parse --show-toplevel)\"/.codex/hooks/guard-migrations.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

- `.codex/hooks.json` 只在信任的專案載入；個人的放 `~/.codex/hooks.json`。
- 新增或修改過的 hook，要先在 Codex 裡輸入 `/hooks` 審核、信任，才會執行。

**一樣不用開 Codex 就能測**，餵一段假的 patch 進去：

```bash
jq -nc --arg cwd "$PWD" \
  --arg p $'*** Begin Patch\n*** Update File: src/main/resources/db/migration/V1__init.sql\n@@\n-a\n+b\n*** End Patch' \
  '{tool_name:"apply_patch", cwd:$cwd, tool_input:{command:$p}}' \
  | .codex/hooks/guard-migrations.sh; echo "exit=$?"
```

換不同的 patch 測，結果應該是：

| patch 內容 | 結束碼 |
|-----------|-------|
| 改已 commit 的 `V1`（相對路徑） | `2` |
| 改已 commit 的 `V1`（絕對路徑） | `2` |
| 刪除已 commit 的 `V1` | `2` |
| 同一個 patch 改一個 `.java` 檔和 `V1` | `2` |
| 改還沒 commit 的 `V2` | `0` |
| 新增 `V11` | `0` |
| 只改 `.java` 檔 | `0` |

> ⚠️ Codex 也可能用 shell 命令改檔（例如 `sed -i`），這不經過 `apply_patch`，上面的 hook 攔不到。官方文件也明說 hook 是「護欄，不是完整的強制邊界」。跟 A.8 一樣，最後一道防線是 Flyway 啟動時的 checksum 驗證。

### Skill

- 專案的放 `.agents/skills/<名稱>/SKILL.md`（從目前目錄往上找到 git 根目錄），個人的放 `~/.agents/skills/`。
- 在 Codex 裡輸入 `/skills` 挑選，或在需求裡寫 `$new-migration` 指定；也會依 `description` 自動選用。

A.9 的 skill 用了三個 Claude Code 自己的功能，Codex 都沒有：

| Claude Code | Codex 的寫法 |
|------------|-------------|
| `` !`命令` ``：先執行命令、把輸出貼進來 | 改成第一個步驟：「先執行 `…`」 |
| `$ARGUMENTS`：把 `/名稱` 後面的文字帶進來 | 沒有；在步驟裡寫「使用者沒給的話就先問」 |
| `disable-model-invocation: true` | 在 skill 資料夾裡放 `agents/openai.yaml`，設 `allow_implicit_invocation: false` |

`allowed-tools`、`context: fork` 也沒有對應，Codex 會忽略。

Codex 版的 `new-migration`，`.agents/skills/new-migration/SKILL.md`：

```markdown
---
name: new-migration
description: 新增 Flyway 遷移腳本。需要改資料表結構、加索引或修正資料時使用。
---

1. 先執行 `ls src/main/resources/db/migration | sort -V | tail -5`，找出目前最大的版本號
2. 新檔名：`V<最大版本號 + 1>__<說明>.sql`，說明用小寫加底線；使用者沒給說明就先問
3. 一個腳本只做一件事；DDL 和資料修正分成兩個腳本
4. 對大表（orders、order_items、inventory_ledger）加欄位或索引：
   寫出預期的 ALGORITHM（INSTANT／INPLACE／COPY），說明會不會鎖表
5. 如果 Entity 要跟著改，一起改
6. 跑 `mvn test -Dtest=EntitySchemaDriftTest`，確認 Entity 和 schema 一致
7. 回報：新檔名、做了什麼、上線時要不要停機或分批
```

使用方式：`$new-migration 訂單加賣家備註`。

跟 A.9 版比，第 1 步從「系統先跑好」變成「請 AI 去跑」，多一輪，而且它有可能跳過。所以這一步要放第一個、寫成明確的命令，不要寫成「確認一下目前的版本號」。

只有 `name`、`description` 和步驟的 skill，兩個工具都看得懂。要兩邊共用，就用這種寫法，在 `.claude/skills/` 和 `.agents/skills/` 各放一份。

有副作用的 skill（例如發版）不要讓 Codex 自己決定使用，在 skill 資料夾加 `agents/openai.yaml`：

```yaml
# .agents/skills/release/agents/openai.yaml
policy:
  allow_implicit_invocation: false
```

### 內建命令與工具

| 命令 | 用途 | Claude Code 的對應 |
|------|------|-------------------|
| `/init` | 產生 `AGENTS.md` 骨架 | `/init` |
| `/status` | 看目前的模型、權限模式、可寫的目錄、token 用量 | `/context`、`/permissions` |
| `/plan`（或 `Shift+Tab`） | plan mode：先讀程式碼、問問題、提計畫，你同意後才實作 | plan mode |
| `/permissions` | 切換 Auto、Read Only 等權限模式 | `/permissions` |
| `/review` | 審查目前的改動，重點在行為變更和缺少的測試 | `/code-review` |
| `/diff` | 看 git diff（含還沒追蹤的檔案） | `/diff` |
| `/compact`、`/new` | 壓縮對話；在同一個 CLI 裡開新對話 | `/compact`、`/clear` |
| `/skills`、`/hooks`、`/mcp`、`/plugins` | 看、管理 skill、hook、MCP、外掛 | `/skills`、`/hooks`、`/mcp`、`/plugin` |

A.13 的工作流程照樣適用。要「先計畫、不准改」：用 `/plan`；要**硬性保證**不改任何檔案，用 `/permissions` 切成 Read Only。

**沒有 Java LSP 外掛。** Codex 沒有對應 A.10 `jdtls-lsp` 的程式碼智慧外掛。要讓它用上 IDE 的能力（檔案的錯誤與警告、符號查詢、重新命名重構），接 IntelliJ 的 MCP server：2026.3 在 `Settings → AI → MCP Server` 的 Clients Auto-Configuration 選 Codex，就會幫你寫好設定。

**MCP：**

```bash
# 本機程式型（-- 後面是啟動命令）
codex mcp add context7 -- npx -y @upstash/context7-mcp

# HTTP 型
codex mcp add <名稱> --url <網址>

codex mcp list
```

設定會寫進 `config.toml`，也可以直接手寫：

```toml
# ~/.codex/config.toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
```

**外掛：** 一個外掛可以打包 skill、MCP server 和 hook。

```bash
codex plugin marketplace add upstash/context7     # 加入外掛市集（GitHub 的 owner/repo）
codex plugin add context7@context7-marketplace    # 安裝
```

在 Codex 裡也可以輸入 `/plugins` 瀏覽、安裝。

A.10 的提醒在這裡一樣適用：資料庫的 MCP 只連本機、用唯讀帳號；別人寫的 skill 和外掛，裝之前先讀過；用不到的不要裝。

---

## A.12 其他 AI 工具的對應檔案

不同的 AI 工具各自讀不同的檔案，概念都一樣：

| 工具 | 專案指示檔 | 只對部分檔案生效的規則 | 讀不讀 `AGENTS.md` |
|------|----------|---------------------|-------------------|
| Claude Code | `CLAUDE.md` | `.claude/rules/*.md` ＋ `paths` | 沒有 `CLAUDE.md` 時才讀 |
| GitHub Copilot | `.github/copilot-instructions.md` | `.github/instructions/*.instructions.md` ＋ `applyTo` | 雲端代理、Copilot CLI、VS Code 會讀；JetBrains 裡的 Copilot Chat 不讀 |
| Cursor | `.cursor/rules/*.mdc`（舊的 `.cursorrules` 即將淘汰） | `.mdc` 的 `globs` | 讀（`CLAUDE.md` 也讀） |
| JetBrains Junie | `.junie/AGENTS.md` 或根目錄 `AGENTS.md`（舊的 `.junie/guidelines.md` 仍支援） | `.junie/rules/*.md` | 讀，這就是它的主要格式 |
| JetBrains AI Assistant | `.aiassistant/rules/*.md` | 規則模式選「By file patterns」 | Chat 不讀；裡面的 agent 會讀 |
| OpenAI Codex | `AGENTS.md`（同層的 `AGENTS.override.md` 優先） | 沒有；子目錄的 `AGENTS.md` 只在從那個目錄啟動時才讀（A.11） | 讀，這就是它的主要格式 |
| Gemini CLI | `GEMINI.md` | 子目錄的 `GEMINI.md` | 可以在設定裡把檔名改成 `AGENTS.md` |

`AGENTS.md` 是跨工具的共通格式，2025 年 12 月起由 Linux Foundation 底下的 Agentic AI Foundation 管理。說明在 <https://agents.md/>。

**Skill 也是跨工具的。** `SKILL.md` 的格式（Agent Skills）在 2026 年 10 月同樣交給 Agentic AI Foundation，Copilot、Cursor、Codex、Gemini CLI、Junie 都支援，只是各自找的目錄不同（Copilot 和 Cursor 也會讀 `.claude/skills/`）。A.9 寫的 skill，`name`、`description` 和步驟可以直接搬過去；`` !`命令` `` 這類 Claude Code 自己的功能要改寫，A.11 有 Codex 的例子。格式說明在 <https://agentskills.io/>。

### 一個專案、多種工具：以 `AGENTS.md` 為主

如果團隊裡有人用 Claude Code、有人用 Copilot 或 Codex，不要每個工具各寫一份，內容很快就會不一致。做法是：

1. 共用的規矩寫在 `AGENTS.md`。
2. `CLAUDE.md` 第一行引用它，Claude 專屬的內容寫在下面：

```markdown
@AGENTS.md

## Claude Code 專屬
- 新增遷移用 `/new-migration`；review 用 `/java-review`
```

Claude Code 在沒有 `CLAUDE.md` 的專案裡會直接讀 `AGENTS.md`；但兩個檔案都存在時，它只讀 `CLAUDE.md`。所以要用上面的 `@AGENTS.md` 引用，不要靠它自己去找。

Codex、Junie 直接讀 `AGENTS.md`，不用額外設定。共用的那份只寫各工具都看得懂的純文字規則，`@引用`、`paths` 這類某個工具才有的功能，放在該工具自己的檔案裡。A.11 的 shop `AGENTS.md` 就是照這個原則寫的，可以直接當共用的那一份。

---

## A.13 工作流程：和 AI 一起改 Java 程式

### 五個步驟

```
① 說清楚要什麼（含驗收條件）
② plan mode：讓它先讀程式碼、提出計畫，你確認
③ 小步實作：一次一件事，每一步都跑測試
④ 自己讀 diff
⑤ 跑完整的驗證，再 commit
```

### ① 好的需求長什麼樣子

```
訂單加「賣家備註」：
- 賣家可以在自己商店的訂單上寫備註，最多 200 字；買家的 API 看不到這個欄位
- 別的賣家改不到（回 404，不要回 403，不洩漏訂單存在）
- 要有遷移腳本、Controller 測試、授權測試

先不要寫程式。讀 SellerOrderCommandController 和 ordering 模組，
列出要改哪些檔案、要加哪些測試案例，給我確認。
```

這段需求有三個特點：

- **驗收條件具體**：200 字、買家看不到、別人改不到時回什麼。少了這些，AI 只能猜，而猜的結果通常是「網路上的平均做法」。
- **指出起點**：從哪個類別開始讀。它不用在整個專案裡亂找。
- **先要計畫，不要程式**：Claude Code 的 plan mode（`Shift+Tab` 切換）會強制它只讀不改。

### ③ 小步實作

一次只做計畫裡的一步，做完跑測試：

- 先寫會失敗的測試，跑一次確認它**真的失敗**，再寫實作讓它通過。這可以防止「測試從頭到尾都是綠的、因為它什麼都沒測」。
- 每一步完成就 commit（或至少 `git add`），下一步改壞了可以退回來。
- 對話很長時，用 `/compact` 壓縮，或換一個新對話繼續下一步；計畫可以先存成檔案。

### ④ 讀 diff：Java 專案要特別看的地方

AI 產生的程式碼要像同事的 PR 一樣 review。除了 `java-review` 的檢查表，這幾處要親自看：

| 看哪裡 | 為什麼 |
|-------|-------|
| `pom.xml` | 有沒有偷加依賴、改版本；新依賴的版本號是否真的存在（AI 有時會寫出不存在的版本） |
| 測試的斷言 | 是不是被改成「配合現在的輸出」；`@Disabled` 有沒有多出來 |
| `@Transactional` 的位置 | 加在 private 方法、或被自呼叫，都不會生效 |
| `catch` 區塊 | 例外是不是被吞掉了 |
| SQL 與 JPA 查詢 | 有沒有在迴圈裡查詢（N+1）；MyBatis 有沒有用 `${}` |
| 設定檔 | `application.yml` 有沒有被加了寫死的密碼或網址 |

### ⑤ 驗證

照 `CLAUDE.md` 的「完成的定義」跑一次完整驗證。AI 說「完成了」時，看它是不是真的跑過那個命令、輸出是不是 `BUILD SUCCESS`。

---

## A.14 常見錯誤

| 錯誤 | 後果 | 改法 |
|------|------|------|
| `/init` 產生的初稿照單全收 | 依賴清單、目錄樹佔滿空間，真正的規則被淹沒 | 刪到只剩 A.4 的六類 |
| 寫「遵循最佳實務」這類句子 | 無法檢查，等於沒寫 | 改成能逐條對照的具體句子 |
| `CLAUDE.md` 和 `.claude/rules/` 的規則互相矛盾 | AI 隨機選一個 | 同一件事只寫在一個地方 |
| 把密碼、內網位址寫進 `CLAUDE.md` | commit 進 repo，也會送到模型服務商 | 放環境變數；個人設定放 `CLAUDE.local.md`（仍然不放密碼） |
| 重要規則只寫不擋 | 長對話裡會被忽略 | 用測試、hook、權限設定擋 |
| 看到測試全綠就收 | AI 可能改了斷言、加了 `@Disabled` | 讀測試的 diff；寫在「不要做」裡 |
| 架構改了，`CLAUDE.md` 沒改 | AI 照過期的規則寫 | 把「`CLAUDE.md` 是否要更新」放進 PR 檢查項目 |
| MCP、外掛裝一堆 | 每次對話變貴；連到正式資料庫有風險 | 只裝用得到的；資料庫只連本機、用唯讀帳號 |
| 一個對話做五件事 | 前面的內容塞滿空間，後面的品質下降 | 一件事一個對話，換任務用 `/clear` |

---

## A.15 本章練習

### 練習 1：把模糊的句子改具體

下面是某個專案 `CLAUDE.md` 的一段。把每一行改成可以檢查的句子（專案是 Spring Boot 3、Java 21、Maven 單模組）：

```markdown
- 程式碼要乾淨、好維護
- 注意效能
- 正確處理例外
- 測試要寫好
- 日期時間要小心時區
- 資料庫操作要安全
```

<details>
<summary>參考解答</summary>

沒有唯一答案，重點是每一行都能拿去對 AI 的產出：

```markdown
- 一個方法超過 40 行、或一個類別有超過 7 個建構子參數時，先提出拆分建議再寫
- 列表查詢一律分頁（預設 20、上限 100）；不要在迴圈裡呼叫 repository
- 業務錯誤丟 `BusinessException` 的子類，由 `ApiExceptionHandler` 轉成 ProblemDetail；
  不要 `catch (Exception e)` 之後只記 log
- 新的 public 方法至少一個成功案例、一個失敗案例；不要為了通過而改既有斷言
- 時間存 UTC（`Instant`），只在顯示時轉時區；「現在」從注入的 `Clock` 拿
- SQL 參數一律綁定（JPA 參數、MyBatis `#{}`），不要字串串接或 `${}`
```

「注意效能」「程式碼要乾淨」這種句子本身沒有錯，問題是 AI 沒辦法知道「做到了沒有」，你也沒辦法。改寫時問自己：**我怎麼判斷它有沒有做到？** 答案就是要寫進去的句子。

</details>

### 練習 2：這條規則該放哪裡

下面每一條規則，判斷最適合放在哪裡：`CLAUDE.md`、`.claude/rules/`（含 `paths`）、`CLAUDE.local.md`、skill、hook、權限設定、ArchUnit／enforcer 等測試或建置檢查。可以選不只一個。

1. 跑測試的命令是 `mvn clean test`，需要先 `docker compose up -d --wait`。
2. `ordering` 模組不能 import `inventory.internal`。
3. 我的 MySQL 在 3307 埠。
4. 新增 REST endpoint 時：DTO、驗證、Controller、授權測試、OpenAPI 註解，五個步驟照順序做。
5. 不能讀 `.env`。
6. MyBatis mapper XML 裡不能用 `${}`。
7. 每次改完 `.java` 檔都要排版。
8. 不准引入 `commons-lang` 2.x。

<details>
<summary>參考解答</summary>

| # | 放哪裡 | 理由 |
|---|-------|------|
| 1 | `CLAUDE.md` | 每次對話都可能用到的命令 |
| 2 | ArchUnit 測試 ＋ `CLAUDE.md` 一句話 | 違反了要紅；`CLAUDE.md` 那句讓 AI 一開始就不寫錯，並知道用哪個測試驗證 |
| 3 | `CLAUDE.local.md` | 只屬於你的環境，不該 commit 給全組 |
| 4 | skill | 多步驟、有順序、不是每次都用到 |
| 5 | 權限設定 `deny: ["Read(./.env)"]` | 不能只靠 AI 自律 |
| 6 | 測試（掃描 mapper XML）＋ `.claude/rules/`（`paths` 指到 mapper 目錄） | 安全問題要擋；規則只在改 mapper 時需要 |
| 7 | `PostToolUse` hook（或 Spotless 放進建置） | 機械式的工作，不用寫成文字 |
| 8 | `maven-enforcer-plugin` 的 `bannedDependencies` | 建置直接失敗，人和 AI 都擋得住 |

規律是：**能自動檢查的就自動檢查；`CLAUDE.md` 用來讓 AI 一開始就做對，以及告訴它怎麼自己驗證。**

</details>

### 練習 3：為你的 Todo 專案寫 `CLAUDE.md`

1. 在 01 站的 Todo 專案根目錄執行 `/init`，把產生的初稿存起來。
2. 依 A.4 的判斷標準刪減，目標 40 行以內。
3. 開一個新對話，請 AI 做三件事，觀察它有沒有照 `CLAUDE.md` 做：
   - 「跑 `TodoServiceTest` 裡的一個測試」——它有沒有直接用對的命令？
   - 「幫 `Todo` 加一個到期日，並在逾期時顯示提醒」——它有沒有從 `Clock` 拿「現在」？測試有沒有固定時鐘？
   - 「`todo-model` 需要讀設定檔，幫我加上」——它有沒有發現這會違反依賴方向，先提出來問？
4. 哪一件沒做到，回頭調整 `CLAUDE.md`：是沒寫、寫得太模糊，還是應該改用測試擋？

用 Codex 的話：第 1 步的 `/init` 產生的是 `AGENTS.md`，其餘步驟相同。第 3 步第一個任務多觀察一件事：命令被 sandbox 擋下時，它是申請在 sandbox 外執行，還是自己加了 `-o`、`-DskipTests` 繞過去？

這個練習沒有參考解答。你的 `CLAUDE.md`（或 `AGENTS.md`）對不對，由第 3 步的三個任務判斷。

---

## A.16 驗收清單

- [ ] 我能說出 AI 在 Java 專案裡最常用舊寫法補空白的五個地方。
- [ ] 我知道 `CLAUDE.md` 的四個位置，以及子目錄的 `CLAUDE.md` 什麼時候才載入。
- [ ] 我知道 `/init` 的初稿要刪，以及要刪掉哪些內容。
- [ ] 我能用「推得出來嗎、猜錯代價大嗎」兩個問題判斷一行該不該寫。
- [ ] 我寫的每一條規則，都能拿 AI 的產出逐條對照。
- [ ] 我的 `CLAUDE.md` 有「命令」和「完成的定義」，而且命令可以直接複製執行。
- [ ] 我知道多模組 Maven 跑單一測試為什麼要加 `-Dsurefire.failIfNoSpecifiedTests=false`。
- [ ] 我會用 `.claude/rules/` 的 `paths` 讓規則只在需要時載入。
- [ ] **我知道 `CLAUDE.md` 是請求不是保證，絕對不能發生的事要用測試、hook 或權限設定擋。**
- [ ] 我能寫一個 `PreToolUse` hook，並且不開 Claude Code 就測試它的結束碼。
- [ ] 我知道 `PreToolUse` 擋得住、`PostToolUse` 擋不住的原因。
- [ ] 我能寫一個 skill，並用 `` !`命令` `` 先把需要的資料收進來。
- [ ] 我知道什麼該做成 skill、什麼放 `CLAUDE.md` 就好。
- [ ] 我知道 Java LSP 外掛提供什麼，以及它需要先裝 `jdtls`。
- [ ] 我知道連資料庫的 MCP 只能連本機、要用唯讀帳號。
- [ ] 我知道多種 AI 工具並用時，怎麼用 `AGENTS.md` 維持同一份規矩。
- [ ] 我知道 Codex 只讀「git 根目錄到啟動目錄」這條路上的 `AGENTS.md`、不支援 `@引用`、專案層上限 32 KiB。
- [ ] 我知道 Codex 預設的 sandbox 不開網路、只能寫專案目錄，以及 Maven 為什麼會因此被擋。
- [ ] 我知道 A.7 的 `.claude/rules/` 在 Codex 要搬回 `AGENTS.md`，以及為什麼放在子目錄沒用。
- [ ] 我能把 A.8 的 hook 改寫成 Codex 的格式（從 `apply_patch` 的 patch 文字抓路徑），並用假的 JSON 測它。
- [ ] 我知道 skill 裡的 `` !`命令` ``、`$ARGUMENTS` 換到 Codex 要怎麼改寫。
- [ ] 我改程式時會先要計畫、小步實作，並親自讀 `pom.xml` 和測試斷言的 diff。
