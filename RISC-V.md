## RISC是什麼?
CPU 的指令集中的其中一種：RISC（reduced instruction set computer, 精簡指令集電腦）

## RISC優點
指令集精簡，RISC架構簡單，因此面積小且功耗低、成本低。 因為硬體每個功能都需要事先寫好刻成一個電路，所以指令格式愈一致，需要的電路就愈簡單，面積也就愈小，功耗也會愈低，且資料從進去 CPU 到出來的時間也會較短，所以每秒可以做的運算也愈多。此外，指令格式愈一致，也就可以節省更多的時間。就現在的趨勢來看，我們希望 CPU 算得愈快愈好，因此指令集要愈精簡愈好，而 RISC-V 就是設計更為精簡的 RISC 指令集。因為現在 CPU 已經算得很快了，要讓它更快的成本要比以前更多，為了讓同一代 CPU 能用更久，RISC-V是一個很好的選擇。 

## RISC-V 指令集
RV32I：基礎整數指令集 (固定不變)

RV32M：乘法和除法

RV32F：單精度浮點操作（和 RV32D:雙精度浮點操作）

RV32A：原子操作

RV32C：可選的壓缩擴展 (對應 32 位元的 RV32G)

RV32B：基本擴展

RV32V：向量擴展（SIMD）指令

RV64G：RISC-V 的 64 位地址版本

## 參考資料:

https://github.com/riscv/riscv-isa-manual/releases/download/Ratified-IMAFDQC/riscv-spec-20191213.pdf

https://www.edntaiwan.com/20221007nt61-5-good-things-about-risc-v/

https://zh.wikipedia.org/wiki/RISC-V

