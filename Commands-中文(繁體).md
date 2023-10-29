寶可夢銀行的命令以`pixelmonbank`爲開頭，除此之外還有以下的簡寫：
`pixelbank`, `pokemonbank`, `pokebank`, `pbank`, `pbk`

## 發送

> /pixelmonbank send <位置>

將您同行隊伍中`<位置>`的寶可夢發送至寶可夢銀行

如果您擁有管理員權限，可以使用參數`-f`來強製發送


## 查看

> /pixelmonbank see [<頁碼>]

查看您在寶可夢銀行中寄存的所有寶可夢

可填寫頁碼來直接查看指定頁。留空以查看第一頁


## 取出

> /pixelmonbank get <寶可夢uuid>

從寶可夢銀行中取出UUID為`<寶可夢uuid>`的寶可夢

該命令通常在`pixelmonbank see`命令所打開的界面中被執行


## 取出全部

> /pixelmonbank getall

取出您在寶可夢銀行中寄存的全部寶可夢


## 刪除全部

> /pixelmonbank deleteall <玩家uuid>

從寶可夢銀行中刪除玩家`<玩家uuid>`的所有寶可夢

有一個簡寫：`pbk delall <玩家uuid>`


## 重載

> /pixelmonbank reload

重載本mod來應用配置更改

請註意，如果您更改了SQL相關的配置，那麽最好重啟服務器而不只是重載配置