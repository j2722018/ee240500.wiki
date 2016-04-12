# Topic

## Source code debugger
### Introduction
Source code debugger是一種用於偵錯其它程式的電腦程式及工具，能夠讓程式碼在指令組模擬器（ISS）中可以檢查運行狀況以及選擇性地運行。
當程式當機時，如果除錯器是屬於來源階段除錯器（source-level debugger）或象徵階段除錯器（symbolic debugger），除錯器即可以顯示出錯誤所在位置的原始碼，並使其於整合開發環境裡也能看見。
典型的除錯器通常能夠在程式執行時擁有以下這些功能，例如單步執行（single-stepping）、利用中斷點（breakpoint）使程式遇到各種種類的事件（event）時停止（breaking）（一般用於使程式停止在想要檢查的狀態）、以及追蹤某些變數的變化。
### Related parts of our lab
會用到the GNU Project debugger
### Questions about the topic or our lab
debugger沒有問題

## System emulator (e.g., QEMU)
### Introduction
是一種主要透過軟體模擬硬體處理器的功能和指令系統的程式使電腦或者其他多媒體平台（掌上電腦，手機）能夠執行其他平台上的軟體。
例如QEMU，是一套由Fabrice Bellard所編寫的模擬處理器的自由軟體。
QEMU主要有兩種運作模式:User mode模擬模式，亦即是使用者模式；System mode模擬模式，亦即是系統模式。
### Related parts of our lab
會在QEMU裡面跑Yocto Image
### Questions about the topic or our lab
QEMU在WINDOWS也可以用嗎?