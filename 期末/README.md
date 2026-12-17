# 計算機結構 期末作業統整

111410565 胡鈞揚

## 每週檢驗表格

| 第幾週 | 習題內容 | 有上課且準時繳交 | 補交且附上請假證明 | 作業連結 |
| --- | --- | --- | --- | --- |
| 10 | 寫出 nand2tetris 的組譯器 | 是 |  | [10](https://github.com/ChunYang0808/_co/tree/main/Week10-Hack-Assembler) |
| 11 | 寫出 nand2tetris 的虛擬機 | 是 |  | [11](https://github.com/ChunYang0808/_co/tree/main/08) |
| 12 | 寫出 nand2tetris 的 jack 語言編譯器 | 是 |  | [12](https://github.com/ChunYang0808/_co/tree/main/11) |
| 13 | nand2tetris 的 README | 是 |  | [13](https://github.com/ChunYang0808/_co/tree/main/12) |
| 14 | 為課程做總結 | 是 |  | [14](https://github.com/ChunYang0808/_co/tree/main/14) |

## 各週專案簡介

### 第 10 週：Hack 組譯器（Assembler）

用 Python 實作 nand2tetris 第 6 章的 Hack 組譯器，把 `.asm` 組合語言翻譯成 16 位元的 `.hack` 機器碼。支援 A 指令、C 指令（`dest=comp;jump`）、標籤與變數符號，以及 `R0`～`R15`、`SCREEN`、`KBD` 等預設符號。程式採兩遍掃描：第一遍記錄標籤位址，第二遍從 RAM[16] 開始配置變數並輸出機器碼。

### 第 11 週：VM 虛擬機翻譯器（VM Translator）

實作 nand2tetris 第 7、8 章的 VM Translator，把 `.vm` 堆疊式虛擬機程式翻譯成 Hack 組合語言。支援算術與邏輯運算、各記憶體區段的 `push`／`pop`、`label`／`goto`／`if-goto` 程式流程，以及 `function`／`call`／`return` 函式呼叫（含多檔案與遞迴）。另外做了可直接在瀏覽器使用的[線上版 VM Lab](https://chunyang0808.github.io/_co/08/VMTranslator/site/)。

### 第 12 週：Jack 語言編譯器（Jack Compiler）

實作 nand2tetris 第 11 章的 Jack Compiler，把 Jack 高階語言編譯成 VM 指令。包含詞彙解析、符號表（`static`、`field`、`argument`、`var`）與 VM 程式碼產生，支援運算式、陣列、字串、控制流程、建構子與方法，並以 Seven、Square、Pong 等六組範例驗證。另有純前端的[網頁版 Jack Lab](https://chunyang0808.github.io/_co/11/JackCompiler/site/)。

### 第 13 週：nand2tetris 作業系統說明（README）

依據 nand2tetris 第 12 章，撰寫 Jack OS 的設計與運作原理說明。介紹 OS 的八個類別（Math、Memory、Array、String、Output、Screen、Keyboard、Sys）如何把 Hack 硬體的基本能力包裝成記憶體配置、數學運算、文字輸出、繪圖與鍵盤輸入等服務，並分析其中使用的演算法。

### 第 14 週：課程總結

以「從 Compiler 到 Gates」為主軸整理整學期內容：一段 Jack 程式如何經過 Jack Compiler → VM Translator → Assembler 變成機器碼，再由 CPU、ALU、暫存器一路拆解到邏輯閘執行。文中以 Seven 範例串起各層，最後寫下這門課的學習心得。
