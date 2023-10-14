如果您希望更改宝可梦银行的语言，您需要参考以下几步：

## 1. 将语言文件放入`config/pixelmonbank/<locale>`文件夹

您需要前往本项目的`release`界面下载发布版本对应的`locale-<版本号>.zip`文件

随后解压并将这些语言文件放入`config/pixelmonbank/<locale>`文件夹

在1.16.5以及更高的版本中，直接将相应的语言文件放入`config/pixelmonbank`文件夹即可

**PS:**

如果语言文件中没有您使用的语言，您也可以自行翻译

若您有意为翻译做出一份贡献，也欢迎将您使用的语言文件发送给我 :)


## 2. 在`config/pixelmonbank/config.cfg`文件中指定`server-language`（仅限1.12.2版本）

在配置文件的`general`类目下找到`server-language`，将其更改为您的语言代码，例如`fr_fr`

1.16.5及以上版本无需执行该操作

## 3. 完成前2步后重载/重启服务器

在前2步操作无误后，使用`/pbk reload`或直接重启您的服务器即可应用语言更改

如有问题，欢迎提问 :)