---
name: siyuan-notes
description: 用 siyuan-cli 查找、读取、整理或写入本机思源笔记。用户要求“记到笔记里”“保存为笔记”且未指定其他工具、文件或位置时默认使用。
---

# 思源笔记

## 核对工作空间

使用本机 `@frostime/siyuan-cli`。连接名 `Sklun` 区分大小写，思源应已打开 `/Users/sklun/Work/Note/SiYuan/Sklun`，CLI 通过该目录自动发现端口。

先单独查看连接，核对 `workspaceDir` 与上述路径完全一致，再验证连接或读取内容。

```shell
zsh -ic 'unset SIYUAN_CLI_TOKEN; siyuan-cli workspace show Sklun'
```

- 路径不符时停止该连接的操作，说明差异。连接失败时检查思源是否打开了目标工作空间，避免切换到其他默认连接。
- 只有 `siyuan-cli workspace list` 确认缺少连接时，才在下方认证环境中用 `siyuan-cli workspace add Sklun --workspace-dir /Users/sklun/Work/Note/SiYuan/Sklun --token-env SIYUAN_TOKEN` 添加，随后重新核对路径。

## 认证与读取

通过 `zsh -ic` 从 `.zshrc` 加载 Token，仅在子进程内清除覆盖值。后续业务命令沿用以下环境并显式传入 `--workspace Sklun`。禁止输出 Token、将其写入参数或文件，或使用 `--reveal-token`。

```shell
zsh -ic '
  set -e
  : "${SIYUAN_TOKEN:?SIYUAN_TOKEN 未加载}"
  unset SIYUAN_CLI_TOKEN
  export SIYUAN_CLI_WORKSPACE=Sklun
  siyuan-cli workspace verify Sklun
  siyuan-cli api notebook.lsNotebooks --workspace Sklun --print json
'
```

按需查看 `siyuan-cli api <接口名> --help`。用 `filetree.searchDocs` 搜索标题、`filetree.listDocsByPath` 查看分类、`export.exportMdContent --id <文档ID>` 读取正文。同名文档按笔记本和父路径区分。只读请求到此返回结果。

## 写入与核验

1. 优先使用用户指定位置，否则按现有分类选择笔记本和父文档。补充已有笔记时先读最新正文，定位目标块并保留其他内容。
2. 新建用 `filetree.createDocWithMd`，传入笔记本 ID、目标路径和 Markdown。多行内容可通过 `-f -` 从标准输入传入含 `notebook`、`path`、`markdown` 的 JSON 对象，由序列化工具处理转义。
3. 写入超时或返回不明确时，先按路径或文档 ID 回读。确认缺失后再补写，结果仍不明时报告待核实项，避免重复创建或追加。
4. 用文档 ID 回读正文，通过 `filetree.getFullHPathByID` 核对位置，检查标题、改动和链接。返回标题及 `siyuan://blocks/<文档ID>`。回读失败时区分已提交的写入和未核实的内容。
