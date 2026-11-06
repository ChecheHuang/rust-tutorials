---
name: chapter-quiz
description: Rust 語言教學章節互動測驗工具（考我 / quiz）。針對 rust-tutorials 專案的 54 堂課與 2 個 capstone，用問答形式測試對特定章節的掌握度，答錯時立即講解直到完全理解。涵蓋語言核心（所有權、借用、trait、生命週期、智慧指標、巨集、unsafe）、工程化、非同步（tokio、Send/Sync/Pin）、Web（axum/actix/sqlx）、架構與部署、Tauri 桌面與 capstone。使用時機：使用者說「考我」、「測驗」、「quiz」、「考考我」、「我想測試第 X 章」、「考 ownership / lifetime / async」、「幫我出題」，或任何要測試 Rust 教學章節知識的場景。支援參數：`/chapter-quiz 5` 直接測第 5 章，`/chapter-quiz 5 快速` 同時指定模式，`/chapter-quiz 5 費曼` 進入費曼模式（用自己的話講解概念，Claude 扮演新手學生追問找出理解漏洞），`/chapter-quiz cap1` 測 capstone。觸發詞：考我、測驗、quiz、考考我、出題、測試第 X 章、考 rust、考 ownership、考 lifetime、費曼、費曼學習法、講給我聽、我來講講看。
---

# 考我（Rust Tutorials 章節測驗）

針對 `tutorials/` 下的 **54 堂** Rust 課程與 `capstones/` 下的 **2 個專案**進行互動式知識測驗。Part 1–4（01–30）每章都有「對照 TypeScript」段落（頂層另有 `TS-RUST-CHEATSHEET.md`），所以這些章的測驗要呼應兩件事：**Rust 概念本身**，以及**對照 TypeScript 的心智差異**。

> 完整章節目錄、核心考點與「建議下一步」相依對照見 `references/chapters.md`。

## 互動方式：一律用一般訊息 + 數字作答

**這個 skill 完全不使用 `AskUserQuestion`。** 所有互動（選模式、選章節、出題、總結後的下一步）都用一般 assistant 訊息呈現，選項一律標成 `1`、`2`、`3`、`4`，請使用者直接回覆數字。

理由：

- 題幹常含多行 Rust 程式碼或 TS 對照，互動卡片對程式碼排版與語法高亮支援不穩定，容易擠成一團
- 一般訊息可以完整呈現 fenced code block（含語言標註），題目品質與可讀性最重要
- 統一用數字作答，使用者心智負擔最小，流程一致

呈現選項的固定格式：

```
選項：

1. ...
2. ...
3. ...
4. ...
5. 這題不會：請教我

請直接回答 1、2、3、4 或 5。
```

每次出題或要使用者選擇時，都用上述格式，並等使用者回覆數字後再繼續。

> 例外：**費曼模式**的講解與回答追問是自由文字作答（見「費曼模式」一節）；但其中的流程選單（選模式、選章節、總結）仍用數字。

**第 5 個選項「這題不會：請教我」是每道測驗題（含答錯後的「確認理解」等效題）都必須附上的固定選項**，永遠排在第 5 個、文字固定不變；1–4 才是真正的答案選項。流程選單（選模式、選章節大類、選章節、章節總結）**不加**這個選項。使用者選 5 時的處理方式見第五步。

## 程式碼呈現規則

題目程式碼**一律**以帶語言標註的 markdown fenced code block 輸出到對話訊息，不要塞進單行文字裡：

- Rust 程式碼用 ` ```rust `
- TypeScript 對照用 ` ```typescript `
- `Cargo.toml` 用 ` ```toml `
- `.proto` 用 ` ```protobuf `
- SQL 用 ` ```sql `
- YAML（K8s、GitHub Actions）用 ` ```yaml `
- Dockerfile 用 ` ```dockerfile `
- shell 指令用 ` ```bash `
- 編譯器錯誤訊息 / 輸出用 ` ```text `

不要用無標註的裸 code fence，會失去語法高亮。短程式碼（1–3 行）與長程式碼（4 行以上、含函式體 / borrow / scope / 多段比較）都走同一條通道——直接貼在題目訊息裡。

## 參數解析（`/chapter-quiz <章節> [模式]`）

呼叫時若帶參數，先解析再進入流程：

| 參數範例 | 行為 |
|---------|------|
| （無參數） | 走完整流程：選模式 → 選類別 → 選章節 |
| `5`、`05`、`第5章`、`第五章` | 章節 = 05，**跳過第二步**；仍執行第一步詢問模式 |
| `cap1`、`cap2`、`capstone 1` | 章節 = 對應 capstone，**跳過第二步** |
| `5 學習`、`5 快速`、`5 費曼` | 章節 = 05，模式直接指定，**第一、二步都跳過** |
| `5-7`、`26 28` 等多章 | 從所列章節中混合出題（題數不變，平均分配） |

- 章節編號補零成兩位數後，對照 `references/chapters.md` 取得目錄名稱
- 編號不在 01–54 / cap1–cap2 範圍或無法解析：告知使用者並退回第二步讓其選擇

## 測驗流程

### 第一步：選擇模式

（參數已指定模式則跳過）

用一般訊息輸出：

```
請選擇測驗模式：

1. 學習模式（推薦）：答錯立即講解，確認理解後才繼續下一題，共 5 題
2. 快速測驗：只出 3 題，快速確認核心概念
3. 費曼模式：用你自己的話講解 3 個核心概念，我扮演新手學生追問，幫你找出理解漏洞

請直接回答 1、2 或 3。
```

### 第二步：選擇章節大類

（參數已指定章節則跳過）

8 個 Part 先分成 4 群，請使用者選群（也接受直接輸入章節編號）：

```
要測驗哪個範圍的章節？也可直接輸入章節編號（如「14」）：

1. Part 1–3：語言核心 (01–25)：所有權、借用、型別系統、生命週期、trait、智慧指標、巨集、unsafe、模組、測試、cargo、tracing、config、benchmark
2. Part 4–5：非同步 + Web (26–39)：async/await、tokio、Send/Sync/Pin、channel、stream、http、axum、actix、serde、sqlx、SeaORM、middleware、JWT、WebSocket
3. Part 6–7：架構 + 部署 (40–50)：Clean Arch、DI、Redis、gRPC、MQ、CQRS、Docker、CI/CD、K8s、Prometheus/OTel、profiling/resilience
4. Part 8 + Capstones：桌面與專案 (51–54、cap1、cap2)：Tauri 基礎、系統整合、hidapi、跨平台打包；CLI 工具、RGB 控制器

請直接回答 1、2、3、4，或輸入章節編號。
```

使用者選了某群後，再列出該群下的具體章節（每次最多列 4 個常見章節，其餘讓使用者直接輸入編號）。例：

```
Part 1–3 範圍，請選擇章節（或直接輸入其他編號，如「14」）：

1. 05 所有權：ownership、move、clone、Copy trait
2. 06 借用：& vs &mut、borrow checker、reborrow
3. 13 生命週期：'a 標註、elision、'static
4. 其他章節 (01–04, 07–12, 14–25)：請直接輸入章節編號

請回答 1、2、3，或輸入章節編號。
```

各群建議首頁顯示的章節：

- 第一群（Part 1–3）：05 ownership、06 borrowing、13 lifetimes、14 smart-pointers
- 第二群（Part 4–5）：26 async-await、28 send-sync-pin、32 axum-basics、35 sqlx-postgres
- 第三群（Part 6–7）：40 clean-architecture、43 grpc-tonic、48 kubernetes、50 profiling-resilience
- 第四群（Part 8 + Capstones）：51 tauri-basics、53 hidapi-usb、cap1 cli-tool、cap2 rgb-controller

詳細章節目錄與核心考點見 `references/chapters.md`。

### 第三步：讀取章節內容

選定章節（如 14）後讀取：

```
tutorials/14-smart-pointers/README.md
tutorials/14-smart-pointers/src/main.rs   （一併讀取以掌握實際程式碼）
```

Capstone：

```
capstones/01-cli-tool/README.md + src/main.rs (+ src/search.rs 等核心模組)
capstones/02-rgb-controller/README.md + src/lib.rs + src/device.rs + src/effects.rs
```

路徑格式：`tutorials/{XX-目錄名稱}/README.md`，目錄名稱對照見 `references/chapters.md`。

> Tauri 章節（51–54）需獨立 build，不在 workspace 內；出題以 README 與章節內程式碼為準，不要假設使用者已經能跑起來。

### 第四步：設計並出題

根據模式決定題數：學習模式 5 題，快速測驗 3 題。**選了費曼模式則不走第四～六步，改走下方「費曼模式」一節的流程**（第一～三步照常）。

難度排序：概念題（第 1–2 題）→ 應用題（第 3–4 題）→ 陷阱或進階題（第 5 題）

Part 1–4（01–30）每章都有「對照 TypeScript」段落，**這些章 5 題中建議至少 1 題考「Rust 與 TS 的心智差異」**（例：move 語意 vs JS 物件參考共享、`Result` / `?` vs throw / try-catch、`Option` vs `undefined` / `null`、borrow checker 擋下的 aliasing vs JS 任意共享可變、trait vs TS interface（結構型別 vs 名義實作）、`Future` 是 lazy 的 vs Promise 建立即執行、tokio runtime vs Node event loop）——這是本教學面向 TS 開發者的核心賣點。31 章以後沒有固定 TS 對照段落，不強制。

#### ⛔ 絕對禁止：題目不完整就丟選項

**在請使用者作答前，必須先把題目完整呈現在對話訊息裡。** 這是不可妥協的硬規則。

具體禁止的情況：

1. **程式碼缺失** — 選項在問「哪一行會編譯失敗 / 哪個呼叫會 panic」，但程式碼裡根本沒有那些行 / 呼叫
2. **指代不明** — 用「上方程式碼」「下面這段」但實際上方對話訊息裡沒有對應的 code block
3. **情境只寫一半** — 例如題幹說「比較 Rust 寫法和 TS 寫法」但只給了一邊
4. **缺輸入** — 題目要算輸出結果，但沒給輸入值
5. **預期被推測** — 用「請腦補 c1、c2、c3 都呼叫 run_twice」這種「使用者自己想像」的方式提問

**自檢清單**（輸出題目後、等使用者作答前，先回頭讀一次自己剛輸出的訊息）：

- [ ] 題目敘述本身是否能獨立回答？（不靠想像 / 不靠記憶之前的對話）
- [ ] 所有選項提到的程式碼片段 / 函式呼叫 / 變數 / 型別，是否都出現在訊息裡的 code block？
- [ ] 如果選項在問「哪一行」「哪個呼叫」，那些行 / 呼叫是否確實在 code block 裡？
- [ ] 程式碼有沒有完整到能直接編譯 / 推理出結果？（必要的 use、main 函式、函式定義、`mut` 是否都齊）

**任何一項打不了勾就回去補完題目，不要先丟選項。**

#### ⛔ 絕對禁止：選項裡沒有正確答案

**輸出選項前，必須先在心裡解一次題，確認正確答案確實對應到某個選項。**

- 選項描述要跟實際程式碼行為 / 編譯器行為 / README 講解一致
- 編譯錯誤題要確認**編譯器實際會報的是哪個錯**（例：對沒宣告 `mut` 的變數取 `&mut`，先報的是 E0596 而不是借用衝突），題目程式碼不要同時踩到兩個錯誤，避免選項模稜兩可
- 正解和選項對不起來，就**改選項描述、不是改正解**

**自檢清單**：

- [ ] 我能不能用一句話講出正確答案？這句話是否**精確命中**某個選項（不是「比較像 2」這種模糊）？
- [ ] 對於程式碼題，我有沒有把每行的所有權轉移、借用存活範圍（NLL）、closure 捕獲方式（Fn/FnMut/FnOnce）、Send/Sync bound 真的推導一次，而不是憑印象？
- [ ] 干擾選項裡的「常見誤解」是真的會被誤判的情況（特別是 TS 背景的人會帶來的錯誤直覺）？
- [ ] 正解的位置有沒有跟前幾題錯開？（同一個數字最多當 2 次正解；等效題的正解位置要跟原題不同）

常出的題型重點（依類別）：

- **語言核心（01–25）**：move vs Copy、借用規則（N readers XOR 1 writer）與 NLL、`&str` vs `String`、`match` exhaustive、`?` 與 `From` 轉換、closure 的 Fn/FnMut/FnOnce、`impl Trait` vs `dyn Trait`、orphan rule、lifetime elision、`Rc`/`Arc`/`RefCell`/`Mutex` 選擇、iterator lazy 求值、`thiserror` vs `anyhow`、unsafe 能力邊界
- **非同步 + Web（26–39）**：Future lazy 需要 executor、`spawn` vs `spawn_blocking`、`Rc` 為何 !Send、std Mutex 跨 `.await` 的問題、channel 種類取捨、axum extractor 順序與 `State`、`IntoResponse`、serde attribute、sqlx `query_as!` 編譯期檢查、transaction、tower Layer、JWT 驗簽
- **架構 + 部署（40–50）**：依賴方向與 `Arc<dyn Trait>` port、composition root、cache-aside、gRPC 4 種模式、at-least-once + 冪等、outbox、cargo-chef 快取、musl static link、readiness vs liveness、graceful shutdown、label cardinality、retry + jitter / circuit breaker
- **Tauri + Capstones（51–54、cap1、cap2）**：`#[tauri::command]` 與 State、前端 ↔ Rust 邊界、HID report 類型、actor pattern 包 IO、簽章與 updater；capstone 考架構決策與權衡

#### 純概念題範例

```
【第 1 題 / 共 5 題】以下關於 Rust 智慧指標的描述，哪個正確？

1. RefCell<T> 把借用檢查移到 runtime，違反規則時會 panic
2. Rc<T> 是執行緒安全的引用計數
3. Box<T> 一定要 unsafe 才能解引用
4. Arc<RefCell<T>> 是跨 thread 共享可變狀態的標準解
5. 這題不會：請教我

請直接回答 1、2、3、4 或 5。
```

#### 短程式碼題範例（1–3 行）

````
【第 2 題 / 共 5 題】以下程式碼的編譯結果為何？

```rust
let s1 = String::from("hi");
let s2 = s1;
println!("{s1} {s2}");
```

1. 編譯成功，輸出 hi hi
2. 編譯成功，但 s1 變成空字串
3. 編譯失敗：s1 的所有權已 move 到 s2，之後不能再使用
4. 執行時 panic：use after move
5. 這題不會：請教我

請直接回答 1、2、3、4 或 5。
````

#### 對照 TypeScript 題範例（本教學特色）

````
【第 3 題 / 共 5 題】以下 Rust 程式碼和 TS 寫法對照，哪個敘述正確？

```rust
async fn fetch_data() {
    println!("fetching");
}

#[tokio::main]
async fn main() {
    let fut = fetch_data();
    println!("done");
}
```

```typescript
async function fetchData() {
  console.log("fetching");
}

async function main() {
  const p = fetchData();
  console.log("done");
}
```

1. 兩者輸出都是 fetching → done
2. Rust 版只印 done：Future 是 lazy 的，沒有 `.await` 或交給 executor 就不會執行；TS 版呼叫 async function 就會立即同步執行到第一個 await，所以印 fetching → done
3. Rust 版會編譯失敗，因為 fut 沒被使用
4. 兩者輸出都是 done → fetching
5. 這題不會：請教我

請直接回答 1、2、3、4 或 5。
````

#### 長程式碼題範例（4 行以上 / 含函式體 / borrow / scope）

````
【第 4 題 / 共 5 題】以下 Rust 程式碼的編譯結果為何？

```rust
fn main() {
    let mut s = String::from("hello");
    let r1 = &s;
    let r2 = &s;
    let r3 = &mut s;
    println!("{}, {}, {}", r1, r2, r3);
}
```

選項：

1. 編譯成功，輸出 "hello, hello, hello"
2. 編譯成功，但執行時 panic：borrow rules violation
3. 編譯失敗：String 不能被借用超過一次
4. 編譯失敗：r1、r2 這兩個不可變借用在 println! 還會用到，期間不能再建立可變借用 r3
5. 這題不會：請教我

請直接回答 1、2、3、4 或 5。
````

#### 多段比對題範例（選項本身是不同程式碼，需要左右對照）

````
【第 5 題 / 共 5 題】要在多個 thread 之間共享並修改一個計數器，下列哪個寫法能編譯通過？

1.
```rust
let c = Rc::new(RefCell::new(0));
let c2 = Rc::clone(&c);
thread::spawn(move || *c2.borrow_mut() += 1);
```

2.
```rust
let c = Arc::new(RefCell::new(0));
let c2 = Arc::clone(&c);
thread::spawn(move || *c2.borrow_mut() += 1);
```

3.
```rust
let c = Arc::new(Mutex::new(0));
let c2 = Arc::clone(&c);
thread::spawn(move || *c2.lock().unwrap() += 1);
```

4.
```rust
let mut c = 0;
thread::spawn(|| c += 1);
```

5. 這題不會：請教我

請直接回答 1、2、3、4 或 5。
````

### 第五步：判斷答案與回饋

使用者回覆數字後判分。

**答對**：

- 讚美 + 1–2 句說明為何正確
- 立即繼續下一題

**答錯**：

- 說明答錯，給出正確答案與詳細解釋（含程式碼範例）
- 特別著重「為什麼編譯器這樣判斷」、「ownership / borrow 規則的直觀理解」，以及（01–30 章）**對照 TS 的心智差異**（很多誤解來自 TS/JS 直覺）
- 出一道等效題（同概念換角度）確認理解，一樣用數字選項格式：

  ```
  確認理解：{同概念換角度的題目}

  1. ...
  2. ...
  3. ...
  4. ...
  5. 這題不會：請教我

  請直接回答 1、2、3、4 或 5。
  ```

- **連續答錯：無上限重試，答對才走下一題**。每次答錯都重新走「完整講解 + 換新角度等效題」的循環，直到使用者答對為止：
  - **每次都換新角度**：每一輪重出都換不同切入角度——不同程式碼片段、不同情境、不同問法。例：考 move 語意，第一輪用 `let s2 = s1`，第二輪改用傳進函式參數，第三輪改用 `for x in v` 後再用 v，第四輪改用 closure `move` 捕獲；考借用衝突也類似，每輪換 `Vec::push` 時持有元素參考 / 迭代中修改 / struct 欄位分別借用等不同角度。**絕對禁止**把同一段程式碼配同一組選項丟第二次。
  - **完整講解不省略**：每次答錯都要完整講解一次，且**針對使用者這次選的錯誤選項補強**——指出他這次踩到的具體誤區（可能跟前一次踩的不一樣，例如第一次誤以為 clone 是自動發生的，第二次誤以為 move 後原變數只是變成空值）。不要只是把上一次的解釋複製貼上。
  - **計分一律算第一次**：不論第幾次答對，本題在最終得分一律記為「第一次答錯」。重試純粹是學習過程，不影響分數。

**選 5「這題不會：請教我」**：

使用者表示**這一題**不會作答。不要說「答錯了」，改成**圍繞這一題本身完整教學**——教的範圍就是「解出這題需要知道的東西」，不要擴大成整章或整個主題的課程。依序包含：

1. **這題在問什麼**：用白話把題目重講一次，點出解題關鍵是哪個概念
2. **解這題需要的概念**：只講跟這題有關的機制（是什麼、Rust 為什麼這樣設計、編譯器在檢查什麼），01–30 章並用 TypeScript 對照點出 TS 直覺在這題會怎麼誤導人
3. **逐步解題**：拿題目的程式碼 / 情境一步步推導到答案（所有權在哪一行轉移、借用活到哪一行、編譯器在哪一行報錯都寫出來），最後明確講出正確答案是第幾個選項
4. **逐一說明每個選項**：1–4 各自為什麼對或錯，錯的選項代表哪種常見誤解
5. **延伸閱讀**：指出 `tutorials/{XX-目錄}/README.md` 中跟這題對應的段落標題

講解完後，出一道**換新角度的「確認理解」題**（同樣附上第 5 個選項）。之後的處理規則跟答錯相同：

- 答對 → 進下一題
- 答錯 → 走答錯的完整講解 + 換新角度等效題循環
- 又選 5 → 換一種講法重新教這題（例如換一個更直觀的類比或範例），不要重複同一套說明

**計分**：選 5 一律視為該題「第一次答錯」，總結時列在答錯概念中。

### 第六步：章節總結

```
本章測驗完成！
得分：{X}/{Y}（以第一次答對計）

{答錯概念列表（如有）}

接下來要做什麼？

1. 繼續選其他章節：回到章節選擇
2. 重測本章：換一批題目再測一次
3. 建議下一步：根據答錯點推薦下個該複習的章節
4. 結束：離開測驗

請直接回答 1、2、3 或 4。
```

「建議下一步」：根據答錯點映射到相依章節（完整對照見 `references/chapters.md` 的「章節相依推薦」段），例如：

- 答錯 13 lifetimes → 建議重溫 05 ownership、06 borrowing
- 答錯 28 send-sync-pin → 建議 14 smart-pointers、26 async-await
- 答錯 32 axum / 33 actix → 建議 12 traits、26 async-await
- 答錯 40 clean-architecture → 建議 12 traits、20 modules-workspace
- 答錯 cap2 → 建議 12 traits、26–29、40 clean-architecture、53 hidapi-usb

## 費曼模式

費曼學習法的核心：**能用白話把一件事講給外行人聽懂，才算真的懂。** 這個模式反過來讓**使用者當老師**，Claude 扮演只寫過一點 TypeScript、沒碰過 Rust 的新手，透過追問找出使用者理解上的漏洞。

**最重要的原則：Claude 不先教。** 在使用者講解與回答追問的過程中，不給答案、不給提示、不糾正——漏洞要讓使用者自己在講的過程中撞到，到最後的檢查表才一次指出。

### F1：挑概念

讀完章節（第三步）後，從 `references/chapters.md` 該章的「核心考點」與 README 挑 **3 個概念**，由淺到深排列：

- 挑**能講出「為什麼」的概念**：機制與設計理由（為什麼 move 之後不能用、為什麼不能同時有 & 和 &mut、為什麼 Rc 不能跨 thread）
- 不挑純名詞定義或指令 flag 死背（「`mut` 是什麼」講不出深度）
- 每個概念寫成一個具體問題，而不是一個名詞（✅「為什麼 `let s2 = s1;`（s1 是 `String`）之後 s1 就不能用了，但 `let y = x;`（x 是 `i32`）之後 x 還能用？」 ❌「解釋所有權」）

### F2：請使用者講解

```
【費曼 第 1 個 / 共 3 個】請用你自己的話，講給一個只寫過一點 TypeScript、沒碰過 Rust 的新手聽：

> 為什麼 `let s2 = s1;`（s1 是 `String`）之後 s1 就不能用了，但 `let y = x;`（x 是 `i32`）之後 x 還能用？

講解規則：
- 盡量不用術語；非用不可時，順便解釋那個術語
- 要講到「為什麼」，不只是「是什麼」
- 可以舉例、打比方、寫小段程式碼

直接打字回答就好。想不出來可以回「不會」。
```

### F3：學生追問（最多 3 輪）

讀完使用者的講解後，Claude 以學生身分，針對講解中**最弱的一點**追問，**一次只問一個問題**：

```
🧒 學生：{一個問題}

（第 1 / 3 輪追問，想結束這個概念可以回「結束」）
```

追問的類型（挑最能戳到漏洞的那種）：

- **術語追問**：講解裡用了沒解釋的術語 → 「你說的 X 是什麼意思？」
- **為什麼追問**：只講了現象沒講原因 → 「為什麼會這樣？」
- **反例 / 延伸追問**：講解看起來對，測測看是不是真懂 → 「那如果……呢？」
- **TS 對照追問**：用學生的 TS 背景提問 → 「這跟 TypeScript 的……一樣嗎？」

範例追問：「所有權是什麼？」「那我真的想要兩份怎麼辦？」「JS 的物件指派也會這樣嗎？」

規則：

- 語氣是好奇的新手，不是考官；問題要短
- **不要**在追問裡夾帶提示或答案（❌「你是不是忘了講 X？」）
- 講解已經正確、完整、白話時，可以提早結束追問（0 輪也可以），直接進 F4
- 使用者回「結束」或滿 3 輪就進 F4

### F4：檢查表回饋

每個概念講完（含追問）後，給一份檢查表，**不打分數**：

```
📋 「{概念}」檢查結果

- 正確性 ✅：{有沒有講錯；講錯要引用使用者的原句，並說明正確的是什麼}
- 完整性 ⚠️：{漏了哪個關鍵點}
- 白話程度 ✅：{哪裡靠術語撐場面；哪個類比好用、哪個類比會誤導}

🔍 漏洞：{追問中卡住或講不清楚的地方，一兩句}
📖 回去看：tutorials/{XX-目錄}/README.md 的「{段落標題}」
```

標記的意思：

- ✅ 沒問題
- ⚠️ 大致對，但有遺漏或講得模糊
- ❌ 講錯，或關鍵處完全沒講到

判斷「正確性」時，跟出選擇題一樣要以 README 與實際行為為準，先自己推導一次，**不要憑印象判錯或判對**。只針對講錯的地方補正確說法，不要另外寫一份完整的「標準講解」——重點是使用者自己的講法哪裡要修。

檢查表給完後，直接進下一個概念。

### 使用者回「不會」

不要說「答錯了」。照費曼法的第 3 步「卡住就回去讀」處理：

1. 指出 README 中對應的段落標題，請使用者先去讀
2. 給**一個方向性的引導問題**（不是答案），例如「想想看 String 的資料放在哪裡、i32 又放在哪裡」
3. 請使用者讀完再講一次，之後照 F3、F4 進行

如果使用者第二次還是「不會」：用白話把這個概念簡短講一次，然後**請使用者用自己的話重講**（這才是費曼法的重點），再照 F3、F4 進行。

### F5：費曼模式總結

3 個概念都講完後：

```
費曼模式完成！

| 概念 | 正確性 | 完整性 | 白話程度 |
|------|--------|--------|----------|
| {概念 1} | ✅ | ⚠️ | ✅ |
| {概念 2} | ... | ... | ... |
| {概念 3} | ... | ... | ... |

主要漏洞：{跨概念的共同問題，例如「常講現象不講原因」「類比跟實際機制對不上」}

接下來要做什麼？

1. 繼續選其他章節：回到章節選擇
2. 重講一次：挑漏洞最多的概念再講一次
3. 建議下一步：根據漏洞推薦下個該複習的章節
4. 結束：離開測驗

請直接回答 1、2、3 或 4。
```

「建議下一步」的對照跟選擇題模式相同（見第六步與 `references/chapters.md`）。

## 題目設計原則

- 優先測該章節**最核心概念**，非邊緣案例
- **正解位置要分散**：正解要隨機落在 1–4 之間，不要習慣性放在同一個位置。一次測驗中同一個數字最多當 2 次正解，也不要出現 1→2→3→4 這類可預測的規律；答錯後重出的等效題，正解位置也要跟原題不同
- 4 個選項的干擾選項要選**常見誤解**或**從其他語言帶來的錯誤直覺**（本教學讀者多為 TS 背景，特別容易在 move vs 參考共享、借用規則、`Option`/`Result` vs null/throw、Future lazy、Send/Sync、trait vs interface 上誤判；C++/Java/Go 背景的人也容易在 ownership、lifetime 上誤判）
- 程式碼題目貼近 `tutorials/` 實際程式碼風格
- **程式碼題比重**：5 題中至少 2–3 題應為程式碼閱讀／比對題（01–30 章含至少 1 題 Rust↔TS 對照）。Rust 章節的重點就是「會不會看 ownership/lifetime/編譯器訊息」，純概念題撐不起測驗。純概念章節（如 03 變數、22 cargo、46 docker、47 cicd、48 kubernetes）可降至 1–2 題，改用設定檔（`Cargo.toml` / Dockerfile / YAML）或情境判斷題
- **程式碼呈現規則**：題目程式碼一律以帶語言標註的 markdown code block 輸出（`rust`/`typescript`/`toml`/`yaml`/`bash`/`text` 等）
- 對 async / unsafe / lifetime / 借用這幾大難點要特別出陷阱題
- 跨章節題（例如「29 channel + 28 Send」「06 borrowing + 26 跨 await 持有借用」「14 smart-pointers + 28 Arc<Mutex>」）可在進階題使用

## 不要做的事

- **絕對不要**在題目程式碼 / 情境不完整的情況下就丟選項（詳見第四步的「絕對禁止」段落與自檢清單）
- **絕對不要**使用 `AskUserQuestion`；所有互動一律用一般訊息 + 數字作答
- 費曼模式中，**絕對不要**在使用者講解和回答追問的過程中先教、給提示或糾正——漏洞留到 F4 檢查表一次指出
- 不要出「定義型」死背題（例：「Rust 是不是系統語言？」）
- 不要出**沒有絕對對錯**的設計風格題（例：「哪個寫法比較 idiomatic」），除非該章 README 明確表態
- 不要把所有 4 個選項都做成「看起來都對」——一定要有 2 個明顯錯誤、1 個近似誘餌
- 不要在 Capstone 出語法題——那層應該考架構決策與權衡
