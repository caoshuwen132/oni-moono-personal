# MOONO 自用版 · Windows x64

《缺氧》性能优化和创意工坊本地安装改动，版本 2026.12.02.01。

[中文改动说明](CHANGELOG.md) · [Steam 创意工坊自用版](https://steamcommunity.com/sharedfiles/filedetails/?id=3849158229) · [上游 MOONO](https://github.com/tigin-backwards/oni-moono)

## 玩家安装

**[下载 Windows x64 玩家包](https://github.com/caoshuwen132/oni-moono-personal/releases/download/v2026.12.02.01/MOONO-Personal-2026.12.02.01-Windows-x64.zip)**。在 Steam 安装《缺氧》后，完整解压 ZIP，双击“启动优化版.cmd”。播放器与 .NET 运行时已包含在内。想使用 Steam 库的开始按钮，请看包内的《使用说明》。

也可从上面的创意工坊条目订阅，在《缺氧》的模组菜单启用后，按加载器提示配置 Steam 启动选项。对应的自用版工坊包内含 Windows 运行文件和 SHA-256 清单。

## 从源码查看或构建

本仓库提供相对于上游提交的补丁，包含实现和回归测试。安装 Git 后，在本仓库根目录执行以下命令。

~~~sh
git clone https://github.com/tigin-backwards/oni-moono.git upstream
git -C upstream checkout --detach a23e9d41f1add51b0b92b2bb3f4ea5dbc2e9cc21
git -C upstream apply --check ../moono-personal.patch
git -C upstream apply ../moono-personal.patch
~~~

依赖和构建方式见检出目录里的 README.md 与 scripts/check.sh。上游 README 将本体标为 All rights reserved，第三方组件声明见上游 NOTICE.txt 与 docs/LICENSING.md。

