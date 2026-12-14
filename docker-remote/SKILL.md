---
name: docker-remote
description: 在本机开发任务中执行 Docker、Docker Compose、容器测试或排查容器状态时，按项目规则选择执行主机。默认使用 Mini 的 OrbStack Fedora。
---

# Docker 环境选择与操作

## 确认目标

1. 先核对用户指定的环境和项目规则。已有目标主机、工作目录或执行入口时按约定操作。标准 Linux 远端直接使用 `docker` 或 `docker compose`，无需 OrbStack 前缀。仅在用户明确要求时直接使用 macOS 宿主机的 Docker。
2. 未指定环境时，使用 `mini.vpn.iKlun` 对应的 Mini。macOS 上读取 `hostname`、`scutil --get LocalHostName` 和 `scutil --get ComputerName`，结合已知设备信息判断。比较时忽略大小写和名称分隔符，仅凭 Mac mini 型号无法确认身份。
3. 确认为 Mini 时本地执行。其他主机或身份不明时通过 SSH 访问 Mini。连接失败时排查选定环境，保留原目标。

## 进入 Mini 的 OrbStack Fedora

在 Mini 本机执行只读检查：

```shell
zsh -ic 'of docker ps'
```

从其他主机访问时，使用交互式登录 Shell 加载远端 PATH 和 `of`：

```shell
ssh mini.vpn.iKlun "zsh -lic 'of docker ps'"
```

若提示找不到 `of` 或 `orb`，在同一目标和 Shell 中检查 `type of`、`command -v orb`。仅当 `of` 不可用且 `orb` 可用时，将示例中的 `of` 替换为 `orb -m Fedora -u root`。若报错来自 Docker 或项目命令，保留原入口排查。沙箱限制 SSH 或 OrbStack 时，按本次操作申请 `require_escalated` 并说明用途。

## 执行与核对

- 后续命令沿用已确认的执行入口。先核对执行环境中的项目路径和代码版本。SSH 不会自动同步本地改动，使用相对路径或挂载目录前确认目标端能看到待测文件。
- Compose 操作先核对项目、配置文件和服务范围。遵循项目的测试、构建、部署入口及数据保护约定，仅执行本次授权的操作。
- 默认在容器中测试。Python 也可用本机指定的虚拟环境。环境不可用时说明限制，未经用户要求不改用其他宿主机环境、不安装软件包或修改服务配置。
- 核对退出状态及相应的测试结果或服务状态，报告实际执行环境和未验证项。
