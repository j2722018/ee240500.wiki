# Topic
* Introduce Cross-compiler tool chains
* Introduce CMake

# Introduce Cross-compiler tool chains
## Introduction
Cross compiler是一個編譯器，可以在一個系統平台下產生另一個系統平台的執行檔，其在目標系統平台不容易編譯時非常有用
例如:在電腦上的編譯器寫手機android的軟體
tool chain，在軟體開發中，是指一系列製作軟體的工具，一個工具的輸出到下一個工具，但廣義上指多個相關的工具；工具鍊一般包括文字編輯器、編譯器、鍊接器、除錯器等

## Related parts of our lab
在實驗中，會用到ARM GCC installation(就是一種在linux的cross compiler tool chain)，用它來寫程式並編譯到板子上

## Questions about the topic or our lab
可以直接用C寫並編譯上去嗎

# Introduce CMake
## Introduction
CMake是一個開源的跨平台自動化建構系統，Cmake並不直接建構出最終的軟體，而是產生標準的建構檔，然後再依一般的建構使用；CMake可以編譯原始碼、製做程式庫、產生適配器（wrapper）、還可以用任意的順序建構執行檔。
CMake是當初為了解決美國國家醫學圖書館出資的Visible Human Project專案下的ITK軟體的跨平台建構的需求而創造出來的，其設計受到了Ken Martin開發的pcmaker所影響。

## Related parts of our lab
這次實驗用CMake來設定auto cross-compile for OpenCV
## Questions about the topic or our lab
CMake是linux裡面就有嗎? 好像沒看到安裝的動作