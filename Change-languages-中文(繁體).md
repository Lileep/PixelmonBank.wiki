如果您希望更改寶可夢銀行的語言，您需要參考以下幾步：

## 1. 將語言文件放入`config/pixelmonbank/<locale>`文件夾

您需要前往本項目的release界面下載發布版本對應的locale-<版本號>.zip文件

隨後解壓並將這些語言文件放入config/pixelmonbank/<locale>文件夾

在1.16.5以及更高的版本中，直接將相應的語言文件放入config/pixelmonbank文件夾即可

**PS:**

如果語言文件中沒有您使用的語言，您也可以自行翻譯

若您有意爲翻譯做出一份貢獻，也歡迎將您使用的語言文件發送給我 :)


## 2. 在`config/pixelmonbank/config.cfg`文件中指定`server-language`（僅限1.12.2版本）

在配置文件的`general`類目下找到`server-language`，將其更改爲您的語言代碼，例如`fr_fr`

1.16.5及以上版本無需執行該操作

## 3. 完成前2步後重載/重啓服務器

在前2步操作無誤後，使用`/pbk reload`或直接重啓您的服務器即可應用語言更改

如有問題，歡迎提問 :)