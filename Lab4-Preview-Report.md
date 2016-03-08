# Topic
* Network File System

## Network File System
### Introduction
Network File System，簡稱NFS，最初是一家叫Sun Microsystems的公司開發出來，並在1984年公布，是一種分散式檔案系統協定，它的功能是允許用戶端主機可以像存取本地儲存一樣通過網路存取伺服器端檔案，也可以簡單的將他看做是一個檔案伺服器 (file server)

NFS 通常用在 Unix 作業系統上 (比如 Solaris, AIX and HP-UX) 和其他 Unix-like 的作業系統 (例如 Linux and FreeBSD). 
既然NFS是用網路來傳輸，他勢必需要用到埠口，而用戶端要如何知道伺服器端的埠口，就是利用遠端程序呼叫 (Remote Procedure Call, RPC) 

分散式檔案系統協定是一種允許檔案透過網路在多台主機上分享的檔案系統，可讓多機器上的多使用者分享檔案和儲存空間。
RPC最主要的功能就是在指定每個 NFS 功能所對應的port number，並且回報給用戶端，讓用戶端可以連結到正確的埠口上去。
### Related parts of our lab
在實驗中會用到NFS Mounting以及NFS root，並在最後比較其差異
### Questions about the topic or our lab
最近在另一門課也有交到關於linux的一些指令，那門課教我們使用Makefile 打make就可以完成一連串的compile而不用打很多 請問在實驗中的make也是這個功能嗎 有點搞混

sudo這個指令在實驗中非常常用到，它後面接很多種指令，它到底是什麼意思，我在鳥哥的網站中查到是切換使用者的意思，只是這樣意思套進去講起來有點怪