# tar 命令速查表

[![GitHub](https://img.shields.io/badge/GitHub-Ezra--Zhao%2Ftar--cheatsheet-blue?logo=github)](https://github.com/Ezra-Zhao/tar-cheatsheet) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Ezra-Zhao/tar-cheatsheet/pulls)

觉得有用？点个 ⭐ 支持一下，也欢迎提 Issue 和 PR。

> 🌍 **语言 / Language**：**中文** · [English](CHEATSHEET.md) · [Español](README.es.md) · [Português](README.pt.md)

一页纸。三十条：打包与查看、压缩选项、带控制的解包（单个成员、`-C`、`--strip-components`、tar 自己的通配符）、选择规则（`--exclude` 的锚定、`-T`/`-X` 清单、tar 在打包时拒绝替你做的 glob）、追加/更新/增量备份及其硬限制、解包时的权限与属主、稀疏文件与链接、管道与 ssh 流式传输，以及判断这一切到底成没成的退出码契约。没有口口相传的说法：每条命令都拿真实夹具**实跑验证**过——嵌套目录、符号链接与硬链接、64 MiB 稀疏文件、他人属主的文件、setuid 与全局可写权限，再加一个边读边长的 1.2 GiB 文件；环境为 GNU tar 1.35。本机实测与常见说法不一致的地方（增量恢复不带 `-g` 会把已删文件"复活"、普通 tar 截断在零块填充区照样退出 0 等），表里如实写明。

官方文档：https://www.gnu.org/software/tar/manual/

## 面向谁

- 天天 `tar -czvf` / `tar -xzvf`，但解压单个文件时总被 "Not found in archive" 拦住的人
- 写备份脚本的人：增量备份的快照文件怎么用、恢复时为什么必须带 `-g`、退出码 1 到底算不算失败
- 搬运大文件的人：管道流式传输、ssh 直传、分片拆分与重组、校验到底怎么做
- 被权限和属主坑过的人：解出来模式不对、属主变了、setuid 没了——哪条是默认行为，哪条能改

## 怎么用

- **打印出来贴墙上**——就一页，排版就是为打印设计的。
- **存手机里**，线上恢复数据时掏出来对着敲。
- **当索引用**——三十条覆盖 tar 的日常工作集：创建与查看 6 条、解包控制 7 条、选择规则 5 条、追加更新与增量 4 条、权限属主与特殊文件 4 条、管道远程与校验 4 条。

## 先跑起来（30 秒）

```bash
tar --version                 # 先确认版本（本表实测环境：GNU tar 1.35）
mkdir demo && echo hi > demo/a.txt
tar -czvf demo.tar.gz demo/   # 打包
tar -tzvf demo.tar.gz         # 先列表看成员名——解压报错多半错在这里
```

## 黄金组合

```bash
tar -tf backup.tar.gz | grep '你要找的文件'   # 先查成员的准确名字，再解压——少走一半弯路
```

## 收录了什么

| 分区 | 条数 | 内容 |
|---|---|---|
| 🧱 创建与查看 | 6 | 普通打包、gzip、bzip2/xz/zstd、-tf 与 -tvf、列表+grep 找成员、--diff 对比 |
| 📦 解包控制 | 7 | 绝对路径被剥离、单成员精确名与 ./ 陷阱、-C、--strip-components、tar 通配符、覆盖三态、-O 输出到 stdout |
| 🎯 选择规则 | 5 | --exclude 无斜杠/有斜杠两种锚定、-T/-X 清单、--newer-mtime、打包不 glob（shell 展开的坑） |
| 🔁 追加、更新与增量 | 4 | -r 追加与同名后者胜、-u 更新、--listed-incremental 增量与恢复陷阱、-A 拼接与 --delete |
| 🔐 权限、属主与特殊文件 | 4 | umask 与 -p、root 默认恢复属主与 --no-same-owner、--sparse 稀疏文件、符号/硬链接与 -h |
| 🌐 管道、远程与校验 | 4 | -f - 流式与 ssh 形态、分片 split 与 cat 重组、校验的诚实替代方案、退出码与失败模式总表 |
| **合计** | **30** | |

## 为什么是这 30 条

1. **"Not found in archive" 是 tar 第一大冤案。** 文件明明在包里，只因成员名存的是 `./hello.txt` 或 `project/sub/notes.txt`，按裸名解压就是退出 2。本表把 `./` 前缀、精确名匹配、`--wildcards` 的补救逐个实测钉死。
2. **增量备份恢复不带 `-g`，删掉的文件会复活。** 快照语义只在恢复时同样带 `-g` 才生效；本表做了对照实验：带 `-g` 恢复删除生效，不带则已删文件原样回来——这是备份脚本里最安静的数据事故。
3. **退出 0 不等于包是完整的。** 普通 tar 被截断在尾部零块填充区时照样退出 0，只给一行 "lone zero block" 警告；截断在成员中间才是退出 2。本表把 0/1/2 三档退出码的实测案例做成总表，写脚本判断成败前先看它。
4. **压缩包是只读的。** `-r`、`-u`、`--delete` 对压缩包一律 "Cannot update compressed archives"（退出 2）；通配符在 tar 里还会跨 `/` 匹配，`--exclude` 带不带斜杠是两套锚定规则——这些都不是背参数能知道的，全是实测出来的。

## 欢迎 PR

发现错误，或者有值得补的条目？欢迎开 Issue 或 PR。提交命令前请务必真的运行一遍，并注明你的 `tar --version` 版本——本表只收录实跑过的命令。

## 更多速查表（同一作者）

- [lsof 速查表](https://github.com/Ezra-Zhao/lsof-cheatsheet) — 50 项断言全过
- [grep 速查表](https://github.com/Ezra-Zhao/grep-cheatsheet) — 57 项断言全过
- [awk 速查表](https://github.com/Ezra-Zhao/awk-cheatsheet) — 65 项断言全过
- [find + xargs 速查表](https://github.com/Ezra-Zhao/find-xargs-cheatsheet) — 65 项断言全过
- [systemd 速查表](https://github.com/Ezra-Zhao/systemd-cheatsheet) — 76 项断言全过
- [kubectl 速查表](https://github.com/Ezra-Zhao/kubectl-cheatsheet) — 75 项断言全过
- [tmux 速查表](https://github.com/Ezra-Zhao/tmux-cheatsheet) — 73 项断言全过
- [正则表达式速查表](https://github.com/Ezra-Zhao/regex-cheatsheet) — 100 项断言全过
- [jq 速查表](https://github.com/Ezra-Zhao/jq-cheatsheet) — 48 项断言全过
- [curl 速查表](https://github.com/Ezra-Zhao/curl-cheatsheet) — 46 项断言全过
- [Docker 速查表](https://github.com/Ezra-Zhao/docker-cheatsheet) — 44 项断言全过
- [ffmpeg 速查表](https://github.com/Ezra-Zhao/ffmpeg-cheatsheet) — 37 项断言全过
- [Git 速查表](https://github.com/Ezra-Zhao/git-cheatsheet) — 30 项断言全过
- [SQL 速查表](https://github.com/Ezra-Zhao/sql-cheatsheet) — 30 项断言全过
- [SSH 速查表](https://github.com/Ezra-Zhao/ssh-cheatsheet) — 26 项断言全过
- [Vim 速查表](https://github.com/Ezra-Zhao/vim-cheatsheet) — 22 项断言全过

## License

MIT © 2026 Guangyi Zhao

---

📬 讨论与新表预告：Telegram [t.me/EzraZhao777](https://t.me/EzraZhao777)（新表发布、勘误与选题投票都在这里）
