# Topic
* Short range and low power wireless protocols(e.g., zigbee)
* AT commands

## Short range and low power wireless protocols
### Introduction
Short range and low power wireless protocols，以zigbee來舉例，zigbee它是一種"低速"(low power) "短距離"(short range)傳輸的無線網路協定，底層是採用IEEE 802.15.4標準規範的媒體存取層與實體層。主要特色有低速、低耗電、低成本、支援大量網路節點、支援多種網路拓撲、低複雜度、快速、可靠、安全。
ZigBee協定層從下到上分別為實體層（PHY）、媒體存取層（MAC）、網路層（NWK）、應用層（APL）等。網路裝置的角色可分為ZigBee Coordinator、ZigBee Router、ZigBee End Device等三種。支援網路拓撲有星型、樹型、網型等三種。
### Related parts of our lab
we will learn the ZigBee standard for communications between devices
### Questions about the topic or our lab
無
## AT commands
### Introduction
AT commands，中文叫海斯命令集，海斯智慧300數據機所開發的一種命令語言。這些命令集是由許多短的字串組成長的命令，用於代表撥號、掛號以及改變通訊參數的動作。大部分的數據機都跟隨海斯命令集所制定的規則。
海斯指令可以被區分為四個群組：
1.基本指令集：一個大寫字元跟著一個數值，例如：M1
2.延伸指令集：一個"&"以及一個大寫字元跟著一個數值，這是基本指令集的延伸，例如：&M1
3.特殊指令集：通常用一個倒斜線（"\"）或一個百分比符號（"%"）；這很廣泛使用在數據機製造廠商
4.暫存器指令集：Sr＝n 其中 r 代表是暫存器的編號，n代表是要指定給暫存器的數值
### Related parts of our lab
If want to setup XBee parameters like MY and DL,can use AT commands as shown in the previous section.
### Questions about the topic or our lab
無