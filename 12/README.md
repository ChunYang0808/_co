# 第 13 週：nand2tetris 作業系統的設計與運作原理

本作業依據 nand2tetris 第 12 章講義與課程參考程式，說明 Jack OS 如何把 Hack 硬體提供的基本能力，組合成應用程式可呼叫的記憶體、數學、文字、圖形與輸入服務。

**本目錄狀態：**八個 `.jack` 檔目前主要是待實作的 API 骨架，`Output.jack` 另有預先提供的字型資料。本文是閱讀與設計說明，文中的演算法取自講義及參考實作並加以分析；不代表本地 OS 已完成，也不代表隨附測試已通過。

## 1. Jack OS 在電腦系統中的角色

Hack 處理器能執行基本的算術、邏輯、記憶體存取與跳躍指令，但沒有直接提供「配置物件」、「印出整數」或「畫圓」的指令。Jack OS 將這些操作包裝成八個類別，讓應用程式透過固定的 API 使用服務，不必在每個程式裡重新處理底層細節。

它以 Jack 撰寫，與應用程式一樣可以編譯成 VM 程式，再翻譯成 Hack 指令。若使用 VM Emulator，也能直接執行 VM 程式。

```text
Jack 應用程式，例如 Main.main()
        │ 呼叫 Output、Keyboard、Memory 等服務
        ▼
Jack OS：八個 Jack 類別
        │ Jack Compiler：應用程式與 OS 皆產生 .vm
        ▼
VM 程式
        ├── VM Emulator：直接模擬執行
        └── VM Translator → Hack 組合語言 → Assembler → Hack 機器碼
                                                           │
                                                           ▼
                                                CPU、RAM、螢幕、鍵盤
```

例如 Jack 的 `x * y` 會編譯成 `call Math.multiply 2`，`x / y` 會變成 `call Math.divide 2`。建立物件時，編譯器會產生呼叫 `Memory.alloc` 的程式碼。因此 OS 也是 Jack 語言執行時的一部分。

Jack OS 的範圍是支援單一程式執行的基本服務。此設計未提供檔案系統、行程排程、多工、網路或使用者權限隔離；應用程式與 OS 之間使用一般函式呼叫，沒有現代作業系統的使用者模式／核心模式切換。

參考：[Lecture 12，投影片 2–16、150–154](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)。

## 2. 八個模組的分工與依賴

| 模組 | 主要服務 | 設計重點 |
| --- | --- | --- |
| [Memory](Memory.jack) | `peek`、`poke`、`alloc`、`deAlloc` | 直接存取 RAM，管理 heap 的配置與回收 |
| [Array](Array.jack) | `new`、`dispose` | 將連續記憶體區塊包裝成陣列 |
| [Math](Math.jack) | `multiply`、`divide`、`sqrt`、`abs`、`min`、`max` | 用基本運算實作硬體未直接提供的算術 |
| [String](String.jack) | 建立／釋放、字元操作、整數轉換 | 管理容量、有效長度與字元緩衝區 |
| [Screen](Screen.jack) | 清畫面、設定顏色、畫點／線／矩形／圓 | 將幾何座標轉成螢幕記憶體的位元 |
| [Output](Output.jack) | 游標移動、印字元／字串／整數、換行、退格 | 透過字型點陣在螢幕繪製文字 |
| [Keyboard](Keyboard.jack) | `keyPressed`、`readChar`、`readLine`、`readInt` | 輪詢鍵盤暫存器，提供較高階輸入 |
| [Sys](Sys.jack) | `init`、`halt`、`wait`、`error` | 初始化、啟動應用程式與控制執行 |

依賴關係會影響初始化順序：`Array` 依賴 `Memory`；`Math` 的二次方表和 `Output` 的字型表需要配置陣列；`Keyboard.readLine` 同時使用 `String` 與 `Output`。所以必須先建立記憶體配置服務，再初始化需要動態配置資料的模組。

## 3. Memory 與 Array：記憶體管理

### 3.1 位址空間與記憶體映射

Hack 每個 word 是 16 bits，下表以十進位 word 位址表示。前幾個區域是標準 VM 的使用慣例，螢幕與鍵盤則是硬體規定的映射。

| 位址範圍 | 用途 |
| --- | --- |
| `0–15` | VM 指標與暫存區，例如 `SP`、`LCL`、`ARG`、`THIS`、`THAT` |
| `16–255` | 標準 VM 配置中的靜態變數區 |
| `256–2047` | 標準配置中的 stack 空間 |
| `2048–16383` | heap，用來配置物件、陣列與字串 |
| `16384–24575` | 螢幕映射，共 8192 words |
| `24576` | 鍵盤映射，存放目前按下的鍵碼 |

OS 可將一個 `Array` 參照設為數值 `0`，使 `ram[address]` 對應 `RAM[address]`。這是 Jack OS 利用陣列參照表示基底位址的做法，不是另外配置一個涵蓋整個 RAM 的陣列。`Memory.peek` 讀取指定位置，`Memory.poke` 寫入指定位置。

螢幕及鍵盤也能藉由記憶體存取操作，稱為 **memory-mapped I/O**。位址 `24577` 以上不是本專案可任意使用的一般 heap 空間。

### 3.2 空閒串列、配置與回收

只讓 heap 指標持續往後移，雖然容易實作，卻無法重用已釋放的空間。較完整的設計用 **free list（空閒串列）**記錄可用區塊。

1. `Memory.init()` 把 heap 建成一個可用的大區塊。
2. `alloc(size)` 搜尋足夠大的區塊，保留管理資訊後，把資料區起點交給呼叫端。
3. 如果剩餘空間足以容納另一個空閒區塊，便分割區塊並更新串列。
4. `deAlloc(object)` 由資料位址找回區塊標頭，把區塊放回 free list。
5. 若位址相鄰的區塊都已空閒，可合併以減少外部碎片。

講義介紹 first fit 與 best fit；課程 GitHub 的 `Memory.jack` 採 **best fit**，搜尋能容納需求的最小空閒區塊。它的空閒區塊標頭有兩個 words，分別存放包含標頭的區塊長度與下一區塊位址；已配置區塊用資料位址前一個 word 記錄包含配置標頭的長度。釋放時依位址插回串列，再檢查前後區塊能否合併。

不同配置器的標頭布局可能不同，不能直接混用位址偏移。best fit 需要掃描串列，若有 `k` 個空閒區塊，搜尋時間為 `O(k)`；它也不保證能消除碎片。配置失敗必須明確處理，不能把無效位址交給應用程式。

### 3.3 Array 的包裝角色

`Array.new(size)` 將配置工作交給 `Memory.alloc(size)`；`dispose()` 則交給 `Memory.deAlloc(this)`。陣列參照就是資料起點，所以 `a[i]` 存取起點加上 `i` 的 word。標準陣列本身不額外保存長度，也不自動檢查索引範圍。

例如連續配置兩個陣列時，兩者的資料區不得重疊。釋放後的參照也不能繼續使用。Jack OS 沒有自動垃圾回收，因此程式必須自行安排釋放時機。

參考：[Lecture 12，投影片 47–61、138–139](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)、[參考 Memory.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Memory.jack)。

## 4. Math：用基本運算建立算術服務

### 4.1 乘法：二進位分解

將乘數 `y` 的各個位元分解，只有位元為 1 時，才把對應的 `x × 2^i` 加進結果。每一輪以 `shiftedX + shiftedX` 取得兩倍值，不必在乘法函式內再使用 `*` 呼叫自己。

例如 `13 × 11`，因為 `11 = 8 + 2 + 1`，所以結果是 `104 + 26 + 13 = 143`。參考實作逐一檢查 16 個位元，時間隨位元數 `n` 成長，即 `O(n)`；在固定 16-bit 平台上迴圈次數固定。結果仍受 16-bit 表示範圍限制。

### 4.2 除法：倍增與還原商數

對非負被除數和正除數，可以先遞迴計算 `q = divide(x, 2y)`，回傳時依 `x - 2qy` 是否小於 `y`，決定本層商數是 `2q` 或 `2q + 1`。這比逐次減去除數更快，因為每層將除數加倍。

帶正負號的輸入則先處理大小，再依兩個輸入的符號決定商的正負；整數除法捨去小數部分，例如 `-7 / 3 = -2`。實際以 Jack 撰寫時，仍要計入呼叫乘法的成本，不能把遞迴層數直接當成所有底層指令的總成本。

### 4.3 平方根：由高位元往低位元試探

`sqrt(x)` 找到最大整數 `r`，使 `r² ≤ x`。可以從高位元開始，嘗試把 `2^j` 加到目前答案；若候選值平方仍不大於 `x`，就保留該位元，再嘗試下一位元。

例如 `sqrt(27) = 5`，因為 `25 ≤ 27 < 36`。對最大正整數 `32767`，平方根的整數部分是 `181`。

### 4.4 固定位元數的邊界

Jack 的有號整數範圍是 `-32768–32767`。除以零、負數開平方、`abs(-32768)`，以及除數倍增或候選平方造成的溢位，都需要在實作時明確處理。特別是 `-32768` 的正值無法用同一種有號 16-bit 整數表示。

參考：[Lecture 12，投影片 20–44](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)、[參考 Math.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Math.jack)。

## 5. Screen：從幾何圖形到螢幕位元

Hack 螢幕是 **512 像素寬、256 像素高**，左上角為 `(0, 0)`，`x` 向右增加，`y` 向下增加。每個 word 的 16 個位元控制同一列中連續的 16 個像素，因此每列需要 `512 / 16 = 32` words。

對合法座標 `(x, y)`：

```text
word 位址 = 16384 + 32 × y + floor(x / 16)
位元索引 = x mod 16
遮罩 mask = 2^(位元索引)
畫黑：newWord = oldWord OR mask
畫白：newWord = oldWord AND (NOT mask)
```

例如 `(17, 2)` 位於 `RAM[16449]` 的 bit 1，遮罩是 `2`。修改時必須保留同一 word 中其他 15 個像素，不能直接把整個 word 改成 0 或 1。

| 函式 | 運作原理 |
| --- | --- |
| `clearScreen` | 清除全部 8192 個螢幕 words |
| `setColor` | 記錄後續繪圖用色，`true` 為黑、`false` 為白 |
| `drawPixel` | 依座標計算 word 位址與遮罩，只更新目標位元 |
| `drawLine` | 用整數誤差累積決定下一步移動方向，並處理各方向的線段 |
| `drawRectangle` | 在上下邊界之間逐列畫水平線，得到實心矩形 |
| `drawCircle` | 對每個垂直偏移 `dy`，求 `dx = floor(sqrt(r² - dy²))`，再畫水平線段 |

圓的每條水平線從 `(cx - dx, cy + dy)` 畫到 `(cx + dx, cy + dy)`，組成實心圓。標準 API 限制 `r ≤ 181`，避免 `r²` 超過最大正整數；圓的位置也必須讓所畫像素落在合法畫面範圍內。

**原始註解的勘誤：**本地 `Screen.jack` 與 `Output.jack` 開頭把螢幕列數和寬度寫反。應以 512 寬、256 高，以及上述每列 32 words 的映射為準。

參考：[Lecture 12，投影片 64–100](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)、[參考 Screen.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Screen.jack)。

## 6. Output：用字型點陣顯示文字

螢幕硬體只有黑白像素，沒有「字元」的概念。`Output` 以 `charMaps` 保存字元的點陣資料；印字時查出字型，將每一列圖樣寫入對應的螢幕位置。

每個字元框寬 8、高 11 像素，包含字元之間的留白。因此畫面可容納 `512 / 8 = 64` 欄、`floor(256 / 11) = 23` 列。文字座標 `(row, column)` 的字元框左上角對應像素 `(8 × column, 11 × row)`。

一個 16-bit 螢幕 word 可以放兩個字元框。更新其中一個時，要以遮罩保留另一半，避免印右邊的字元時破壞左邊的字元，或留下舊字型的筆畫。

`printString` 逐字呼叫 `printChar`；`printInt` 可先藉由 `String.setInt` 轉成字串再輸出。游標記錄下一個字元的位置，並配合 `moveCursor`、`println` 與 `backSpace` 處理文字位置、換行和退格。

參考：[Lecture 12，投影片 103–113](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)、[參考 Output.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Output.jack)。

## 7. Keyboard：把鍵碼組成文字輸入

`RAM[24576]` 存放目前按下的鍵碼，沒有按鍵時為 0。`keyPressed()` 直接讀取此值，不等待使用者輸入；`readChar()` 則先等待按下，再等待放開，回顯字元後傳回鍵碼，避免把持續按住的動作當成多次輸入。

`readLine(message)` 先印出提示訊息，再反覆讀字元並加入 `String`；遇到退格時刪除最後一個字元，遇到換行時結束。`readInt(message)` 取得整行後，利用 `String.intValue()` 轉成整數。

一般可列印字元使用 ASCII 碼；Jack 的換行與退格分別使用特殊鍵碼 `128` 與 `129`，不同於 ASCII 的 LF 與 BS。雙引號字元則是 `34`。

此設計採 **polling（輪詢）**：程式持續讀取暫存器，而非等待硬體中斷。實作簡單，但等待期間仍會消耗執行步驟。

參考：[Lecture 12，投影片 115–131](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)、[參考 Keyboard.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Keyboard.jack)。

## 8. String：字元儲存與數值轉換

字串可用三項資料表示：字元陣列 `buffer`、容量 `capacity`、有效長度 `length`。容量表示最多能儲存多少字元，長度表示目前實際使用多少，兩者不相同。這種設計以長度界定內容，不必以結尾的 `\0` 判斷字串終點。

`appendChar` 把字元放到有效內容尾端並增加長度；`eraseLastChar` 減少長度；`charAt` 和 `setCharAt` 操作指定位置。釋放字串時，應回收字元陣列與字串物件本身，因為兩者是分開配置的記憶體。

整數轉換的核心是十進位位權：

- `intValue()`：處理可選的負號後，反覆執行 `value = value × 10 + (字元碼 - 48)`，在第一個非數字字元停止。例如 `"-123x"` 轉為 `-123`。
- `setInt()`：反覆用整數除法與餘數拆出數字，再依高位到低位的順序加入字串；需處理 0、負號、容量，以及最小負整數的表示問題。

字串常由編譯器自動建立。例如字串常值 `"Hi"` 會轉成建立字串並逐字加入 `H`、`i` 的 VM 呼叫，顯示語言功能如何依賴 OS 服務。

參考：[Lecture 12，投影片 133–137](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)、[參考 String.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/String.jack)。

## 9. Sys：初始化與程式生命週期

VM 啟動流程進入 `Sys.init()`，由它初始化各模組並呼叫 `Main.main()`。依本專案的模組依賴，一個合理的順序如下；其中 `Array` 與 `String` 不需要額外的全域 `init()`。

```text
VM bootstrap
    → Sys.init()
        → Memory.init()
        → Math.init()
        → Screen.init()
        → Output.init()
        → Keyboard.init()
        → Main.main()
        → Sys.halt()
```

`halt()` 通常透過無限迴圈停止程式繼續執行；Hack 沒有專用的 halt 指令。`wait(duration)` 以忙碌迴圈提供近似毫秒的延遲，實際時間會受模擬器執行速度影響。`error(errorCode)` 應顯示 `ERR` 加上錯誤碼，接著停止執行。

參考：[Lecture 12，投影片 141–142](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view)、[參考 Sys.jack](https://github.com/ccc115a/co/blob/main/nand2tetris/12/Sys.jack)。

## 10. 一次輸入到輸出的完整流程

假設應用程式執行下列程式片段：

```jack
let n = Keyboard.readInt("n = ");
do Output.printInt(n * n);
```

執行前先由 `Sys.init()` 完成初始化。提示文字會透過 `String` 建立，再由 `Output` 查字型並寫入螢幕。`Keyboard` 讀取鍵盤暫存器，把輸入字元組成字串，交給 `intValue()` 轉成整數。乘法由編譯器轉成 `Math.multiply(n, n)`；`Output.printInt` 再把計算結果轉成十進位文字並顯示。

這段高階程式背後，同時使用了 `Sys`、`Memory`、`Array`、`String`、`Keyboard`、`Math` 與 `Output`，以及螢幕的記憶體映射。`Output` 可以直接寫螢幕記憶體，不一定要逐像素呼叫 `Screen.drawPixel()`。

## 11. 參考程式的閱讀觀察

課程 GitHub 的程式可用來理解演算法，但仍應檢查它是否符合 API 與邊界條件。以下是從程式碼直接觀察到的事項，並非本地測試結果：

| 位置 | 觀察與影響 |
| --- | --- |
| `Sys.init` | 參考碼把 `Memory.init()` 放在 `Math.init()`、`Output.init()` 之後；後兩者會配置陣列，因此整合時應先初始化 `Memory` |
| `Math.divide` | 倍增除數前缺少溢位防護，也沒有除以零的處理；例如大除數倍增可能變成負數，破壞遞迴終止條件 |
| `Memory.alloc` | 找不到區塊時先將 `found_block` 設為 `null`，最後卻回傳 `found_block + 1`，會產生位址 1，不能視為有效配置 |
| `String.dispose` | 參考碼只釋放 `buffer`，沒有回收字串物件本身，可能造成記憶體洩漏 |
| `Keyboard.readLine`／`readInt` | 參考碼把行長固定為 50；`readInt` 轉換後未釋放暫存行字串，需要留意容量與記憶體生命週期 |
| `Output` | 參考碼的 `moveCursor`／`backSpace` 未清除原字元；`scroll` 只把游標移回左上角，沒有實際捲動畫面 |

這些差異說明「理解預期設計」、「閱讀某份實作」與「確認實作正確」是不同的工作。本文以 API 與講義說明設計，遇到參考碼不完整之處則另外註明。

## 12. 測試資料與驗證方式

本地提供八組測試資料夾。以下是完成實作後的驗證方式；目前本地仍為骨架，不能直接據此宣稱 OS 測試成功。

| 測試資料夾 | 檢查方式 |
| --- | --- |
| [MathTest](MathTest) | 在 VM Emulator 執行 `MathTest.tst`，比對 `.cmp` 中的 RAM 結果 |
| [MemoryTest](MemoryTest) | 執行 `MemoryTest.tst`，檢查直接存取、配置後的資料是否互相干擾 |
| [ArrayTest](ArrayTest) | 執行 `ArrayTest.tst`，比對陣列操作結果 |
| [StringTest](StringTest) | 執行 `Main.jack` 的編譯結果，對照 `StringTestOutput.gif` |
| [OutputTest](OutputTest) | 對照 `OutputTestOutput.gif`，檢查文字、游標、換行及退格 |
| [ScreenTest](ScreenTest) | 對照 `ScreenTestOutput.gif`，檢查點、線與實心圖形 |
| [KeyboardTest](KeyboardTest) | 依畫面提示互動輸入，確認出現 `Test ended successfully` |
| [SysTest](SysTest) | 按鍵放開後確認約等待兩秒，再顯示後續訊息 |

官方建議把正在開發的 OS 類別與對應測試程式放在同一目錄，編譯整個目錄後載入 VM Emulator。若目錄內有對應函式的 VM 實作，模擬器會優先執行它；缺少的 OS 函式則可由模擬器的內建版本提供，因此能逐類測試。

例如，**補齊 `Math.jack` 後**，可從本儲存庫根目錄使用第 11 章已有的 Python 編譯器：

```powershell
Copy-Item 12/Math.jack 12/MathTest/Math.jack
py -3 11/JackCompiler/jack_compiler.py 12/MathTest
```

再以官方 VM Emulator 載入 `12/MathTest/MathTest.tst` 並執行比較。上述命令會在測試目錄放入待測類別並產生 `.vm`；使用官方 Jack Compiler 編譯同一目錄也可以。

單一模組測試成功後，應把八個 OS 類別與 `11/Pong` 一起編譯，驗證初始化與跨模組合作。僅通過個別模組測試，仍可能因其餘服務由內建 OS 代替而掩蓋整合問題。

記憶體還需補查釋放後重用、空閒區塊合併、配置耗盡等情況；數學函式應檢查零、負值及溢位邊界；繪圖則應檢查畫面邊緣和不同方向的線段。隨附測試沒有涵蓋所有情況。

測試流程依據：[Project 12 官方說明](https://www.nand2tetris.org/project12)。

## 13. 參考資料

1. [課程 GitHub：nand2tetris/12](https://github.com/ccc115a/co/tree/main/nand2tetris/12) — 八個 OS 類別的參考實作。
2. [Lecture 12：Operating System](https://drive.google.com/file/d/137PiYjt4CAZ3ROWiD0DJ8XMUbMM0_VHR/view) — 系統分層、演算法、I/O 與開發流程。
3. [nand2tetris Project 12](https://www.nand2tetris.org/project12) — 官方專案目標、測試方式與整合驗證。
4. 本目錄的八個 `.jack` 骨架、各 `*Test/Main.jack`、`.tst`、`.cmp` 與預期輸出圖 — 本地 API 與測試資料。
