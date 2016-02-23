# Topics
* Booting process of an embedded system board
* OS kernel and file system
## ## Booting process of an embedded system board
### ### Introduction
boot loader啟動程式在電腦或其他計算機的應用上，是指啟動操作系統啟動的程式，它隨不同電腦機型而有所不同
### ### Related parts of our lab
執行及更新U-boot
### ### Questions about the topic or our lab
第一次啟動這個程式，還沒發現什麼問題
## ## OS kernel and file system
### ### Introduction
OS kernel是一個電腦程式，他們用來管理軟體的I/O要求，再將其要求轉譯成指令，然後把指令發送給CPU或是電腦其他電子原件來處理
kernel可以大概分成兩個架構:單核和微內核，單核較不容易編寫正確，但如果成功了，就可以在效率方面展現優勢
### ### Related parts of our lab
在這次實驗中，會學到如何把kernel和file system寫入SD Card和啟動
### ### Questions about the topic or our lab
為什麼要用Micro SD Card不用硬碟就好呢