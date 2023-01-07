# 筆記整理
## 一、RISC-V 處理器
RISC-V是一種開源指令集架構（ISA），由2010年始於加州大學柏克萊分校，RISC-V的設計遵循RISC(精簡指令集電腦)使得處理器能夠快速地執行指令，可以在各種不同的計算設備上使用，包括嵌入式系統、移動設備、大型服務器和超級電腦。

RISC-V的主要優點在於它是開源的。這意味著任何人都可以免費使用和修改RISC-V的設計，並且可以在商業產品中製造和銷售RISC-V晶片和軟體而不需要支付任何專利費用。

官網提供完整的開發支援，包含架構文件、編譯器、軟體開發工具，有各種豐富的相關資源。

***
RISC-V 官網 -- [https://riscv.org/](https://riscv.org/)

軟體 -- [https://riscv.org/exchange/software](https://riscv.org/exchange/?_sft_exchange_category=software)

開發板 -- [https://riscv.org/exchange/board,hardware](https://riscv.org/exchange/?_sft_exchange_category=board,hardware)

處理器原始碼 -- [https://riscv.org/exchange/core,cores](https://riscv.org/exchange/?_sft_exchange_category=core,cores)

技術手冊 -- [https://riscv.org/technical/specifications/](https://riscv.org/technical/specifications/)
***
### 優點
* 指令集因為位於硬體和軟體之間，所以是電腦主要的溝通橋梁，因此如果有一個設計良好的指令集是開源而且可以被任何人使用的，就可以讓更多的資源能夠重複利用，而大大的減少軟體的成本。
*  指令集的設計考慮了小型、快速、低功耗，電路複雜度降低，可以容易拉高CPU主頻，提升運算量。
*  除了基本的指令之外，RISC-V还定義了一些可選的擴展指令，可以根據需要使用。
## 二、RISC-V 處理器的架構
RISC-V 處理器包含了32個整數暫存器，若附加浮點運算單元則會再多32個浮點暫存器。
暫存器是處理器中的小型記憶體，用於儲存計算過程中使用的數據。
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/registers.png)
一般暫存器會有一些比較容易記得的別名(ABI Name)，例如上表中的：

x0的別名為Zero，因為此暫存器為唯讀，其值永遠為0

x1的別名為ra，為return address的意思，用來儲存返回位址

x2的別名為sp，指的是堆疊暫存器(stack pointer)

而有些暫存器別名為同一個群，例如t1-t6是臨時變數暫存器。a0-a7 為參數暫存器。

除外還有一個獨立暫存器PC (Program Counter)，不屬於RISC-V的x0-x31，不能透過一般指令存取，要用auipc特殊指令

***

### Control Status Registers (CSR)

控制暫存器CSR，定義每個區域用於存儲不同的信息。例如：cycleh用於存儲狀態與控制信息、instret存儲指令計數器的值、time存儲系統時間的值等等。

![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/csr1.png)

## 三、指令集與指令格式
RISC-V的指令集可分為很多群，其中最基礎的為RV32I整數指令集，它的名稱來自於指令的位元組數（32位）和指令的類型（I為整數指令）。

若是要加入整數乘除法，則會使用RV32IM來表示 (RV32IM = RV32I + RV32M)，其中M代表乘法和除法。詳細規則如下：
* RV32I：基础整数指令集 (固定不變了)
* RV32M：乘法和除法
* RV32F：單精確度浮點數運算（和 RV32D:雙精確度浮點數運算）。
* RV32A：原子操作的AMO（Atomic Memory Operation）指令。
* RV32C：可選的壓縮指令擴展 (對應 32 位元的 RV32G)。
* RV32B：位元運算擴展。
* RV32V：向量擴展（SIMD）指令。
* RV32G：包括了RV32I、RV32M、RV32A、RV32F、RV32D。也就是包含整數、乘除、原子、浮點的組合。

下圖表示目前各RISC-V指令集是否已經被凍結：

![](https://github.com/boy20100619/co111a/blob/main/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202023-01-07%20205000.png)

[來源:RISC-V - 維基百科，自由的百科全書](https://zh.wikipedia.org/wiki/RISC-V#%E6%8C%87%E4%BB%A4%E5%AD%90%E9%9B%86)
***
### 指令格式
RISC-V 的指令格式共有六種，分別為R-type、I-type、S-type、B-type、U-type和J-type。
![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/riscv_format32_2.png)
* R型指令：通常用于執行算術和邏輯運算
* I型指令：通常用于執行算術和邏輯運算以及加載和存儲操作
* S型指令：通常用于執行存储操作(store operations)
* B型指令：通常用于執行分支操作(branching operations)
* U型指令：通常用于無符號整數的算術和邏輯運算
* J型指令：通常用于執行跳轉操作(jump operations)
opcode代表操作碼，rd代表目的地暫存器，rs1和rs2代表源暫存器，funct7和funct3代表功能碼。

其中立即值(imm)會分成不同區塊，像是 S-Type 分為 imm[4:0]+imm[11:5]，而B型和J型則區分成更多，這是為了考慮相容與擴充性的問題。
***

### 假指令
例如在RISC-V 指令集中，沒有 mv（move）指令，但可以使用 addi（add immediate）指令來執行類似的功能。

因為暫存器x0永遠為0，可以藉由addi指令將源暫存器(rs)的內容加上0複製到目的地暫存器(rd)，因此addi rd, rs, 0會等同於mv rd, rs。

![](https://raw.githubusercontent.com/wiki/riscv2os/riscv2os/img/pseudo2.png)

## 四、C語言與UNIX
C語言是1972年由Dennis Ritchie為了開發UNIX系統與Ken Thompson一起設計、開發出來。C語言以一種高效率和簡單易懂而聞名的通用編程語言，也通常用作將高級語言翻譯成機器代碼的中間語言。
### 優點
* 高效率：它是一種編譯型語言，意思是源代碼在運行前由編譯器轉換成機器代碼，因此C可以非常快速地運行，適合寫底層運作的系統軟體。
* 相容性高：C可以很容易地適應在不同的硬件平台和操作系統上運行。
* 簡單易懂：C的語法清晰、簡潔，使初學者容易理解。

***
### C語言指標
在C語言中，可以使用“&”運算符號獲取變數的記憶體地址，也可以使用“*”運算符號訪問存儲在它指向的記憶體地址處的值。例如：

```
int x = 10;
int *ptr = &x;
```

接著利用下列code查看x的值與記憶體地址
```
printf("Value of x: %d\n", x);
printf("Address of x: %p\n", (void *)&x)
```
同時也可以用指標ptr取得x的值

```
printf("Value stored at memory address pointed to by ptr: %d\n", *ptr);
```

接著把指標ptr中記憶體地址儲存的值更新成20

```
*ptr = 20;
```

可以看到ptr儲存的地址不一樣了

```
#include <stdio.h>
int x = 10;
int *ptr = &x;
int main(void) {
  printf("Value of x: %d\n", x);
  printf("Address of x: %p\n", (void *)&x);
  *ptr = 20;
  printf("Value stored at memory address pointed to by ptr: %d\n", *&x);
  printf("Address of ptr: %p\n",&ptr);
  return 0;
}
```
```
 make -s
 ./main
Value of x: 10
Address of x: 0x404010
Value stored at memory address pointed to by ptr: 20
Address of ptr: 0x404018
```


# 心得感想
> 從一開始完全不懂什麼是RISC，因此找了很多資料和網頁看，以及老師給的教材，漸漸地看懂RISC-V的優勢，有什麼指令?這些指令的功能和用途是什麼?為什麼要這樣設計等等……。雖然目前還是只能看懂一半，不過也漸漸的產生了學習的興趣，開始想要學習更多有關RISC-V的開發，雖然提到RISC目前RISC-V還是不像ARM架構被廣泛使用，但是其開源所帶來的成本降低和大量的資源共享，使其不會受到高額的授權費用和開發協議的影響，還是具有市場上一定的潛力，並且對於公共教育上是帶來了很大的幫助。我也要感謝老師分享相關的介紹與原理，雖然現在還不是完全了解RISC-V，但希望日後可以再更加深入學習其相關的知識與技術。

# 參考資料
* https://zh.wikipedia.org/zh-tw/RISC-V
* [chatGPT](https://chat.openai.com/chat)
* https://github.com/riscv2os/riscv2os/wiki
* [https://zh.wikipedia.org/zh-tw/%E7%B2%BE%E7%AE%80%E6%8C%87%E4%BB%A4%E9%9B%86%E8%AE%A1%E7%AE%97%E6%9C%BA](https://zh.wikipedia.org/zh-tw/%E7%B2%BE%E7%AE%80%E6%8C%87%E4%BB%A4%E9%9B%86%E8%AE%A1%E7%AE%97%E6%9C%BA)
* https://kopu.chat/c%E8%AA%9E%E8%A8%80-%E8%B6%85%E5%A5%BD%E6%87%82%E7%9A%84%E6%8C%87%E6%A8%99%EF%BC%8C%E5%88%9D%E5%AD%B8%E8%80%85%E8%AB%8B%E9%80%B2%EF%BD%9E/