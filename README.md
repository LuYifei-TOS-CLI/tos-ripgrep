# ripgrep for TerraMaster TOS

使用 `rg` 递归搜索日志、配置或源代码中的文字。上游开发者为 Andrew Gallant，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-ripgrep/releases)

搜索日志目录中的 `.log` 文件，并在输出中显示路径和行号。

```sh
rg -n -g '*.log' -- 'ERROR|WARN' /Volume1/日志
```

## 隐私与来源

搜索用当前终端用户的权限读取本地文件，默认跳过隐藏文件、二进制文件及忽略规则匹配的文件。匹配行输出到终端。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/BurntSushi/ripgrep) · [对应上游源码](https://github.com/BurntSushi/ripgrep/tree/16.0.0)
