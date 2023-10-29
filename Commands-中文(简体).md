宝可梦银行的命令以`pixelmonbank`为开头，除此之外还有以下的简写：
`pixelbank`, `pokemonbank`, `pokebank`, `pbank`, `pbk`

## 发送

> /pixelmonbank send <位置>

将您同行队伍中`<位置>`的宝可梦发送至宝可梦银行

如果您拥有管理员权限，可以使用参数`-f`来强制发送


## 查看

> /pixelmonbank see [<页码>]

查看您在宝可梦银行中寄存的所有宝可梦

可填写页码来直接查看指定页。留空以查看第一页


## 取出

> /pixelmonbank get <宝可梦uuid>

从宝可梦银行中取出UUID为`<宝可梦uuid>`的宝可梦

该命令通常在`pixelmonbank see`命令所打开的界面中被执行


## 取出全部

> /pixelmonbank getall

取出您在宝可梦银行中寄存的全部宝可梦


## 删除全部

> /pixelmonbank deleteall <玩家uuid>

从宝可梦银行中删除玩家`<玩家uuid>`的所有宝可梦

有一个简写：`pbk delall <玩家uuid>`


## 重载

> /pixelmonbank reload

重载本mod来应用配置更改

请注意，如果您更改了SQL相关的配置，那么最好重启服务器而不只是重载配置