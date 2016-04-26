# Topic
* Linux device driver
* GPIO and I2C

## Linux device driver
### Introduction
Linux device driver一般可分成三種類型:character device driver、block device driver、network device driver。

驅動程式本身可分成 2 個層面來討論：
virtual device driver、physical device driver

Virtual device driver 的目的在於善用 Linux 的 APIs 來設計機制 (mechanism) 與行為 (behavior) 良好的驅動程式，因此「觀念」的重要性遠大於「語法」的討論。
Physical device driver 則是討論「如何透過 I/O port 或 I/O memory」來控制裝置，也就是與晶片組的溝通。

### Related parts of our lab
實驗中會用到scull driver，test以及學習如何使用
### Questions about the topic or our lab
driver可以自己寫嗎?

## GPIO and I2C
### Introduction
GPIO是通用型之輸入輸出（General Purpose I/O）的簡稱，接腳可以供使用者由程式控制自由使用，PIN腳依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出（GPIO）。
I²C（Inter-Integrated Circuit）是內部整合電路的稱呼，是一種串列通訊匯流排，由Philips公司在1980年代為了讓主機板、手機及嵌入式系統用以連接低速周邊裝置而發展，主要應用在board-to-board，它的設計並不能應用到長距離裝置的通訊。
I²C的參考設計使用一個7位元長度的位址空間但保留了16個位址，所以在一組匯流排最多可和112個節點通訊。
### Related parts of our lab
可以學習到I2C在嵌入式系統中的應用
### Questions about the topic or our lab
不太懂I2C在這實驗中哪裡有用到