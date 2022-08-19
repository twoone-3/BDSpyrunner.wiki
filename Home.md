# BDSpyrunner Wiki
## 🎉简介
**BDSpyrunner** (pyr) 是 **Bedrock Dedicated Server** (BDS) 的插件加载器之一，具有轻量、高效等特点，也是唯一能支持Python的加载器

## 👉用法
- 下载并解压 Windows版本 [BDS](https://www.minecraft.net/en-us/download/server/bedrock)
- 下载并安装 [LiteLoader](https://github.com/LiteLDev/LiteLoaderBDS/releases/latest)
- 下载并安装 [Python 3.10.6](https://www.python.org/ftp/python/3.10.6)，一般来说下载 `python-3.10.6-amd64.exe` 即可，安装时勾选 **Add Python to Path**
- 下载 [BDSpyrunner.dll](https://github.com/twoone-3/BDSpyrunner/releases/latest)
- 将 **BDSpyrunner.dll** 放入 **plugins** 文件夹
- 安装完成，插件加载目录为 **plugins/py**，没有将会自动生成


## 💻构建
- 在命令行键入以下内容
  ```bash
  git clone https://github.com/twoone-3/BDSpyrunner --depth=1
  ```
- 使用VS2022打开BDSpyrunner.sln，即可进行构建
- 如果BDS存放在名为'BDS'的与项目文件夹目录的文件夹内，则生成项目后将自动复制插件到plugins目录

## 🧑‍💻开发插件
- [开发插件](/twoone-3/BDSpyrunner/wiki/Devlopment)
- [API参考](/twoone-3/BDSpyrunner/blob/master/example/mc.pyi)

## ☎️联系我们
- [QQ群](https://jq.qq.com/?_wv=1027&k=pjvwGNly)
- [Telegram](https://t.me/bdspyrunner)