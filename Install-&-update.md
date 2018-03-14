## 自动安装

```Mathematica
URLExecute["t.cn/RnvNg4t"]
```

带更新效果, 等价于运行如下链接中的代码

https://github.com/wjxway/ZhihuLink-Mathematica/blame/dev/Kernel/ZhihuLinkInstall.m

大致相当于下面的手动安装.

## 手动安装

### 编码

为避免因编码引起的麻烦, 在安装或运行前请使用 `$CharacterEncoding = "UTF8"` 命令将 FrontEnd 编码指定为 UTF-8.

强烈建议您将这个命令写入初始化文件 `init.m` 文件中, 以下命令只需运行一次.

```Mathematica
st=OpenAppend[FindFile["init.m"]];
WriteString[st,"$CharacterEncoding=\"UTF8\";"];
Close[st];
```

### 下载

去 Release 找到你要的版本:

https://github.com/wjxway/ZhihuLink-Mathematica/releases

> **要下载 paclet 文件!**

### 安装

```Mathematica
PacletInstall[path,IgnoreVersion->True]
```

path是带文件名的完整路径, 比如 `C:\Users\AppData\Roaming\Mathematica\Applications\ZhihuLink-0.1.5.paclet`

得是字符型, 如果你是复制路径名的话最后是这样的.

```Mathematica
PacletInstall[
    "C:\\Users\\AppData\\Roaming\\Mathematica\\Applications\\ZhihuLink-0.1.5.paclet",
    IgnoreVersion->True
]
```

## 开发者安装

如果有的话, 卸载掉你所有残留的老版本.

```Mathematica
PacletUninstall/@PacletFind["ZhihuLink"]
```

然后你就可以直接 `git clone` 到任意`$Path`路径下.

### 初始化文件夹

`FileNameJoin[{$UserBaseDirectory,"ApplicationData"}]` 下创建 ZhihuLink 文件夹, 然后手动创建 stats,user,follow,post 等分文件夹, 如果其他路径报错也得手动修.