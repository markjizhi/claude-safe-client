# Claude 安全助手临时断网保护｜Mac 单文件源码版

> **先装小工具，再装断网保护。** 这是给 Claude 安全助手配套的独立工具。必须先[安装并配置好 Claude 安全助手](install-manual.md)，确认运行环境和代理正常，再安装本页的断网保护。没有安装小工具的用户请先完成上一步。
>
> **这套断网保护是 Mac 版。** 我只在自己用的 Apple 芯片 Mac 上做过测试，已测的断网拦截和恢复都正常。**Windows 没有测试，也没有提供 Windows 版断网保护。** Intel Mac 也未验证。

## 先取完整文件

在 GitHub 打开本页，点击右上角「Download raw file」下载原始文件 `guard-mac.md`。也可以[打开原始 Markdown](https://raw.githubusercontent.com/markjizhi/claude-safe-client/main/docs/guard-mac.md)并保存。请不要复制预览页正文，预览会隐藏提取源码所需的文件标记。

**把完整的 .md 原文件作为附件发给 Mac 上能操作本机的 Codex，再发送下面的安装请求。** 这份文件已包含菜单栏开关、监控程序、规则、构建及验证脚本，不需要原作者另发程序。安装后，仍然用原安全助手里的三个按钮。等助手自带的保护通过验证，再撤掉临时工具。

**适用范围**　Apple 芯片 Mac、Docker Desktop、Claude 安全助手 0.5.17、默认端口、本机 HTTP 入口和独立 SOCKS5 出口。还需要开发工具和能下载构建依赖的网络。其他配置须先核对，不能保证直接安装。

本方案主要保护 **Claude Code 所在的 Docker 容器**。规则生效后，容器内普通工作进程绕过代理的直连会被拦截。它不会让掉线变少。Mac 上的 Chrome 和桌面端只做连接抽查，无法强制拦截它们自身的所有直连。

## 你只需要做三件事

**第一步，先保存工作。** 准备好 Docker Desktop、已配置的 Claude 安全助手和本机代理。安装前先在原助手停止运行环境。安装期间先不要打开 Claude，也不用发账号、订阅链接、代理密码、密钥或配置文件给任何人。

**第二步，上传这份文件，把下面这段话发给 Codex。**

```text
请先只读确认我的 Mac 已经装好并配置了 Claude 安全助手，未安装或配置不兼容就停下。请按附件给这个小工具加装临时断网保护。先说明权限、影响和回滚方式，等我确认后再安装。请提取并核验文档末尾的 8 个源文件，按原版构建和测试，不要凭描述重写。保留原助手三个按钮，关闭助手容器内的代理 IPv6，双向拦截容器 IPv6，不改全机网络。需要真实环境时提醒我只启动运行环境，别替我启动 Claude 或 Chrome。请分别报告容器直连、IPv6、正常代理和未覆盖的风险。
```

**第三步，等 Codex 验收。** 当它提示需要真实环境时，只在原助手里点「启动运行环境」。先不要点下面的三个客户端按钮。等 Codex 核验成功、盾牌显示「容器受限」，再开始使用。若只完成了模拟测试，就还没有验证你的真实环境。不要自行断开全机网络来试。

> 首次检查和准备开发工具时，Codex 可能需要你在本机确认权限。不要发送密码或整份配置。日常只需要读到分隔线为止，后面是给 Codex 的材料。

### 装好后怎么用

1. 启动平时使用的本机代理和 Docker Desktop，打开原助手，点「启动运行环境」。
2. 等助手确认代理可用，且菜单栏盾牌显示 **容器受限**。两个状态都要看。助手显示绿色时，容器也可能尚未运行。
3. 按原来的习惯选择 Claude Code、Google Chrome 或 Claude 客户端。用完先保存工作、退出专用窗口，再点「停止运行环境」。盾牌回到待命。

| 盾牌状态 | 你应该怎么做 |
|---|---|
| 待命、核验中 | 工具在等环境或检查规则，先不要打开客户端。 |
| 容器受限 | 容器规则已核实。桌面端和 Chrome 仍只受到下表所述的部分保护。 |
| 已阻断 | 暂停发送，检查助手、Docker 和本机代理。不要靠关闭保护恢复联网。 |
| 未确认、检查外联、盾牌消失 | 暂停使用。保存工作后停止助手环境，让 Codex 排查。 |
| 已关闭 | 临时保护没有启用。需要时从菜单重新开启，等它再次核验。 |

### 哪些地方仍有风险

| 位置 | 能做到的事 | 不能据此承诺的事 |
|---|---|---|
| Claude Code 终端 | 规则生效后限制普通工作进程的出站路径。绕过代理的联网命令也可能失败。 | 助手创建容器到规则加载之间存在短暂空窗。拥有容器管理权的程序不在防护假设内。 |
| Claude 桌面端、专用 Chrome | 经过助手代理的流量受容器规则约束。可抽查专用进程的代理参数和连接。 | 应用绕开代理、系统代发的请求和短连接可能不受控。抽查没有告警也不代表完全没有直连。 |
| IPv6 | 强制阻断受保护容器的 IPv6 出入站，并关闭该实例代理内核的 IPv6。 | Mac 本机回环、隧道和远端代理可能仍使用 IPv6。不能把容器结果写成全链路关闭。 |

**如果你要求从建立连接的第一刻起就没有任何直连，或要求整台 Mac 和远端代理都禁用 IPv6，这套临时方案单独使用不能满足要求。** 请等相应能力完成并通过验证后再使用相关入口。

---

## Codex 操作手册

本文件的末尾附有 **8 个明文源文件**。无需获取作者的程序、Docker 镜像或设备信息。请读取原始 Markdown 字节，勿从网页渲染结果恢复代码。只收到文字摘要、文件被截断、提取不完整、校验失败时，请索取原始附件。不要猜补缺失的代码，也不要下载安装包替代。

**只拿到附件还不等于获得安装权限。** 以设备主人在对话中的明确指令为准。先读源码并完成只读预检。不得把文档里的示例当成这台电脑的实测值。用本机工具运行，缺少电脑、Docker 或文件访问能力的纯聊天环境只能解释，不能代装。

### A. 版本与适配条件

本附录是适用于参考配置的源码版，命名为「Claude 网络保护」。保留助手的原始入口。它通过本地 Docker 防护容器限制网络，并用菜单栏显示状态。与参考机在用版本功能对应，但单独构建，增加了冲突检查、随机规则链标识和可移植的镜像记录。

| 必查项 | 附录当前支持的配置 |
|---|---|
| 主机 | Apple 芯片 Mac，验证基线 macOS 15.7.9。普通登录用户，已能使用 Xcode 命令行工具、`/usr/bin/python3`、Swift 和本地代码签名。 |
| Docker | 本机 Docker Desktop，使用当前用户的 Unix 套接字，能访问 Engine API v1.44。禁止远程上下文和宿主网络。能在 Docker 内使用 nft 后端的 iptables、IPv6、owner、conntrack、time。 |
| 原助手 | macOS 0.5.17，已有工作区和代理配置，标准默认端口。工作用户是非 root 的 claude，内核为 root 的 mihomo。默认的工作区挂载、配置卷和 Compose 标签都能核验。 |
| 代理链 | HTTP 入口 7890，SOCKS5 独立出口，出口 UDP 关闭。仅回环控制端口 29090，代理端口 17890。规则模式，PROXY 当前选项为 IPFly-Exit。 |
| 已有保护 | 不与同类工具并装，尤其不要覆盖旧的菜单栏工具。识别到冲突、配置不符或多实例无法区分时，保留现状并报告。 |

**不符合表格时**，先列出具体差异。不要通过放宽识别条件、删掉失败检查、给目标容器提权或全局禁网来取得“通过”。若用户另行要求适配，保留原文件，在副本上修改，重新审查和测试。Windows、Linux、Intel Mac、远程 Docker 和其他架构未得到本版验证。

### B. 提取与审阅

只把下一个 Python 代码块逐字保存为工作目录下的 `extract.py`。脚本只在全新目录写入固定名称的文件，校验完全部文件后才写入，不执行任何负载。每块的 SHA-256 用于发现传输损坏，无法证明作者身份。请审阅源码和权限，不要运行来路不明的修改版。

```python
from pathlib import Path
import sys, os, re, hashlib
if len(sys.argv)!=3: raise SystemExit("参数需要原始 Markdown 文件和全新目录")
doc=Path(sys.argv[1]).read_text(encoding='utf-8-sig')
dest=Path(sys.argv[2])
names={'Dockerfile','Guard.swift','guard.py','filter.sh','build.py','lab.py','manage.py','verify.py'}
items={}
pattern=r'^<!-- CA-FILE ([A-Za-z.]+) ([a-f0-9]{64}) -->\n```[a-z0-9]+\n(.*?)^```\n<!-- CA-END -->$'
for name,digest,body in re.findall(pattern,doc,re.M|re.S):
 if name not in names or name in items:raise SystemExit('代码块名称异常')
 data=body.encode('utf-8')
 if hashlib.sha256(data).hexdigest()!=digest:raise SystemExit('校验不符，重新获取原文件')
 items[name]=data
if set(items)!=names or len(re.findall(r'^<!-- CA-FILE ',doc,re.M))!=8:raise SystemExit('文件不完整或格式不匹配')
os.umask(0o077)
dest.mkdir(mode=0o700,parents=True,exist_ok=False)
for name,data in items.items():
 with (dest/name).open('xb') as f:f.write(data)
print('已提取 8 个文件，尚未执行或安装')
```

使用 `/usr/bin/python3 -I -B extract.py "原始附件的绝对路径" "新建的私有目录"`。建议使用本机用户的非同步目录，不要放进原助手工作区。以下命令都在提取出的目录执行。保留这个目录，后续状态查询、验收和卸载仍要用它。

### C. 分阶段执行，不要整段粘贴执行

1. **预检**　运行 `/usr/bin/python3 -I -B manage.py check`。它只覆盖基础条件，还需按实施要求第 1 节核查真实环境。若原助手尚未生成配置，先说明缺什么。已存在其他防护规则时，不能直接安装。说明预计下载的基础镜像和软件包、Docker 权限、登录自启、影响和撤回方法，等本人明确确认。
2. **构建**　运行 `/usr/bin/python3 -I -B build.py`。使用 Ubuntu 24.04 签名软件仓库，分别构建运行镜像和测试镜像，在当前目录下产生 `build/`。默认不放行宿主剪贴板桥。如需与参考机一样保留该功能，先核实它确由原助手提供、仅在所需地址和端口使用并有鉴权。经用户同意，首次构建改用 `/usr/bin/python3 -I -B build.py --clipboard`。二者只选一个。镜像与包可能随时间更新，不保证跨设备二进制相同。
3. **模拟**　运行 `/usr/bin/python3 -I -B lab.py`。用一次性容器和本机回显服务测试普通用户、代理角色、UDP、IPv6 回环、临时许可过期及撤回。为缩短测试，模拟许可设为 6 秒，过期后分别检查新连接和已经建立的连接。日常运行的许可为 12 秒。脚本通过才会写入与本次构建对应的测试凭据。此处的代理角色为模拟进程，不能代表真实服务商可用。其余故障用第 5 节的隔离测试补测，不能把没做的项目写成通过。
4. **安装**　确认原助手环境已停止且用户工作已保存，再执行 `/usr/bin/python3 -I -B manage.py install`。安装后默认关闭。菜单栏应用位于 `~/Applications/Claude 网络保护.app`，用户登录项是 `~/Library/LaunchAgents/local.ca.egress.plist`，状态目录是 `~/Library/Application Support/CA-Egress`。不使用 sudo，不修改原助手安装包、持久化配置或宿主 Clash。开启后会将助手容器内的 Mihomo 运行时 IPv6 开关设为关闭。
5. **开启**　点菜单中的「开启自动保护」，或运行 `/usr/bin/python3 -I -B manage.py on`。确认「待命」后，请用户只启动原助手的运行环境。如果已经显示运行而 Docker 中没有对应目标，不要相信绿色提示，也不要擅自重启。请用户确认后只重启运行环境。
6. **实机验收**　用 `/usr/bin/python3 -I -B manage.py status` 核对最新状态。「容器受限」出现后，执行 `/usr/bin/python3 -I -B verify.py`。它以容器中的普通工作用户启动 Node 测试程序，不启动 Claude。它同时检查防护规则、IPv6、直连计数增量和容器内代理端口。若用户同意向苹果官网发无账号 HTTPS HEAD 请求，可改用 `/usr/bin/python3 -I -B verify.py --https`。用户未同意时，不执行外网测试。再按后文「验收必须包含对照组」的说明逐项记录。若 IPv6 回环在安装前就不可用，请单独说明，不能捏造拦截证据。
7. **交付**　告诉用户盾牌位置、实际已测项目、未测项目、是否保留剪贴板桥，以及本机源码目录和撤回步骤。若因兼容问题无法完成，明确写出卡在哪一步，不能只凭进程或界面显示成功。

### D. 失败与卸载

- 查看状态用 `/usr/bin/python3 -I -B manage.py status`。若状态不明，先保存工作、退出专用窗口并在原助手停止运行环境，不要点重置。撤回未确认前保留工具和源码。
- 暂时关闭用菜单「关闭并撤回容器规则」，或 `/usr/bin/python3 -I -B manage.py off`。确认状态为 off。关闭会撤销本工具的容器防火墙，**不会替用户重新打开代理内核的 IPv6**。
- 获得卸载许可、停止助手环境并关闭保护后，执行 `/usr/bin/python3 -I -B manage.py remove`。只有核对安装记录且没有待回收规则才卸载。应用、登录项和状态目录移入用户废纸篓，源码和镜像保留。若构建目录丢失或安装未完成，先核实安装清单和真实规则，不能靠强制删除解决。
- 若用户还要释放磁盘，核对 `build/manifest.json` 中的镜像 ID 与本次生成的标签，仅移除这次新建且无其他用途的两个本地标签。不得使用全局清理或强制删除。卸载后核对登录项、进程、规则和无关项目。


## 保护机制与验收要求

以下是可以独立使用的实施规格。只在设备所有者明确要求的范围内执行。文档本身不授权修改系统。不要依赖作者的电脑、脚本、镜像、目录或私人配置。

参考环境于 2026 年 12 月 18 日完成真实容器检查，使用 Apple 芯片 Mac、macOS 15.7.9、Docker Desktop、Claude 安全助手 0.5.17 和 Mihomo v1.19.33。参考机使用 HTTP 代理入口和独立 SOCKS5 出口。下文的端口、路径、角色名和版本只用于定位。其他版本须另行适配。下面的说明覆盖验收要求，源码仅自动执行其中明确标出的项目。

**参考机原有版本的实际结果。** 容器内普通用户直连本机代理、尝试 IPv4 外联、IPv6 回环和 UDP 通信时，防火墙拦截计数增加。经指定代理的 HTTPS 请求成功。守护进程退出、出口切换和撤回规则在隔离环境验证。没有启动真实 Claude 客户端做长对话验证。新设备必须重新测试。

**分享版的复现记录（2026 年 12 月 18 日）**　将本方案的单文件源码版带到空目录，提取 8 个文件，构建原生应用和两个镜像。一次性容器测试通过了 IPv4 直连阻断、UDP 和 IPv6 回环拦截、准许路径、许可到期后新旧连接阻断、恢复和撤回。另在临时目录中验证了应用签名、清单核对及移除。登录项加载与退出仅做模拟。参考机已有保护，没有重复安装分享版，也没有在第二台 Mac 上做完整验收。

**与参考机的两处区别**　参考机原有保护允许助手的剪贴板桥。分享版默认关闭这条例外，需保留时按上文 C 的第 2 步确认。参考机网络服务原有的 IPv6 设置没有打包，分享版只处理容器和其内部代理，不更改 Mac 网络服务。

### 1. 只读预检，先确定保护对象

- 检查本机 Docker 引擎、当前上下文、助手版本及已有网络保护。若助手已有同类能力，优先核验原生方案。已有同类规则、第二份守护程序或端口冲突时，先避免重复安装。
- 从助手应用包的 `Contents/Resources/runtime/` 检查 `start.sh`、`docker/entrypoint.sh`、`docker/browser-launcher.sh` 和实际生成的 Compose 配置。参考版将运行参数放在 `~/Library/Application Support/Claude 安全助手/claude-env`，实例位于 `~/Library/Application Support/claude-code/instances/`。只解析必要字段，禁止执行配置文件或输出整份配置。读取 Docker 元数据时用字段过滤，避免把完整环境变量和命令行带进对话。
- 用 Docker 当前运行记录交叉核对 Compose 项目、服务、工作目录、配置文件、镜像、挂载、网络模式和发布端口。绑定唯一匹配的完整容器 ID。检查有无其他容器共用其网络命名空间。只凭名称含有 claude、某个端口打开或界面显示正常都不够。
- 核对工作进程与 Mihomo 的实际用户 ID。参考版工作进程为非 root，Mihomo 为容器内 root。如果两者身份无法区分，或其他不可信进程共享获准身份，不能用下文的用户规则宣称完成隔离。
- 检查本机 IPv6 网络服务、路由、隧道和端口监听范围。区分 IPv6 地址存在、有公网路由和能传输数据。检查[端口发布范围](https://docs.docker.com/engine/network/port-publishing/)，发现代理暴露在所有宿主接口时要提醒。管理端口若不局限于可信本地地址，先处理风险，不能直接带密钥连接。
- 此阶段没有目标容器时，可以继续设计和模拟，结论保持“待命”。目标不唯一、使用宿主网络、Docker 指向远程主机或无法确认网络边界时，不安装到真实环境。

向用户简述检查结果、所需下载、Docker 网络管理权限、登录启动项、可能受影响的联网命令、回滚方式。确认后再落地。不要让用户在聊天中提供秘密，也不要把凭据写进命令行、日志或验收报告。

### 2. 按本机真实链路实现

参考版有两个作用不同的 7890 端口。工作进程可以连接容器内的代理，不能跳过它直接连接 Mac 上的代理。

```text
终端入口    Claude Code → 容器 127.0.0.1:7890 → 容器内 Mihomo
桌面入口    Claude 桌面端或专用 Chrome → Mac 127.0.0.1:17890 → 容器内 Mihomo

共同出口    容器内 Mihomo → host.docker.internal:7890（Mac 代理）
            → 已配置的独立 SOCKS5 出口 → 目标
```

**本机管理程序。** 用原生菜单栏应用和当前用户的登录启动项实现开关。管理程序通过本机 Docker 接口识别环境，读控制器、续期规则、显示状态。只保留必要的脱敏状态和本工具资源清单，私有目录权限限制为当前用户。启停要幂等，避免同时运行两份。不要替换助手、改签应用、修改其安装包或注入进程。

**临时防护容器。** 使用可信基础镜像和经过签名验证的软件仓库，构建适配本机架构的最小镜像，包含 `iptables-nft`、`ip6tables-nft` 及对应的 restore 工具。记录本机实际镜像 ID。先在一次性测试网络确认内核支持相关匹配项。参考启动参数如下，尖括号表示经验证的本机值，不可原样执行。

```text
--network container:<目标容器完整ID>
--cap-drop ALL --cap-add NET_ADMIN
--read-only --security-opt no-new-privileges
--tmpfs /run:rw,noexec,nosuid,size=1m
--pids-limit 32 --memory 48m --rm --pull=never
```

按 [Docker 共享网络栈](https://docs.docker.com/engine/network/) 和 [Docker 运行权限](https://docs.docker.com/engine/containers/run/) 实现。仅防护容器持有上述网络管理能力。不得使用特权容器或宿主网络，不挂载 Docker 套接字、用户工作区和凭据，不给工作容器提权。先核对双方网络命名空间一致，再写规则。

### 3. 先拒绝，验证通过后只给指定路径短时放行

建立有本工具唯一标记的独立链。先存好原有规则摘要与回滚信息。将 IPv4 出站和 IPv6 入站、出站链首跳转到相应自有链。每个地址族单独原子更新，只替换自有链内容，保留其他规则。在未完成两种地址族的规则安装前，不启动业务进程、不发放网关许可。每次写入后查实际顺序和内容。禁止清空整张表、修改全局默认策略或给所有已建立连接统一放行。

| 顺序 | 在目标网络命名空间内执行的规则 |
|---|---|
| 1 | IPv6 的 INPUT、OUTPUT 全部 DROP，包括回环。先确认两条跳转都生效。 |
| 2 | IPv4 OUTPUT 先禁止普通工作用户连接控制端口。只保留业务必需的本地回环通信，核对没有额外转发器。 |
| 3 | 允许原代理和管理服务回应已有的合法入站请求。限定 TCP、实际服务源端口和连接追踪 REPLY 方向。 |
| 4 | 如确需剪贴板桥，单独核验宿主地址、端口和鉴权。只保留该目的地址和端口，不允许整个网段。 |
| 5 | 仅在核验通过时，按代理进程用户 ID、经核实的宿主网关 IPv4、TCP 入口端口和截止时间同时匹配。工作用户不得使用这条许可。 |
| 6 | 其余 IPv4 出站全部 DROP。包括绕过代理的 TCP、UDP、外部 DNS 和未授权的宿主机连接。另测 Docker 内置 DNS 是否代发。 |

允许的流量可用 `RETURN` 返回原链继续接受既有规则检查。参考实现使用 [iptables 扩展匹配](https://man7.org/linux/man-pages/man8/iptables-extensions.8.html) 的 `owner --uid-owner`、`conntrack --ctdir REPLY` 和 `time --datestop`。在目标环境中用 UTC 计算绝对截止时间。参考放行期 12 秒，每约 4 秒核验并续期。续期失败时旧许可必须自行到期，末尾拒绝规则必须保留。守护程序退出不能自动清空规则。

**IPv6 是放行前置条件。** 参考版只设置 `dns.ipv6: false` 时，代理运行时的顶层 `ipv6` 仍可能为真。通过[该实例的 Mihomo 控制接口](https://wiki.metacubex.one/api/)读取 `GET /configs`。确有需要且已获授权时，仅向该实例提交 `PATCH /configs` 和 `{"ipv6":false}`，再次读取，必须为布尔值 false。不要修改宿主 Clash 控制器。容器防火墙的双向阻断也要独立核验。任一层不通过就不发放出站许可。

### 4. 状态判断与自动恢复

```text
用户关闭保护 → 核对原目标 → 撤回自有规则 → 复查 → 显示已关闭
无目标容器   → 待命，不新建业务容器，不代替用户启动 Claude
发现新容器   → 核对身份和网络 → 先装阻断规则 → 读回检查
检查通过     → 发放短时许可 → 回读验证 → 显示容器受限
检查失败     → 撤销临时许可或停止续期 → 验证拒绝规则
已证实拦截   → 已阻断
结果不明     → 未确认并告警，不能显示绿色
```

- 参考版通过本机回环控制端口 29090 检查 `GET /proxies/PROXY` 的 `now` 是否为 `IPFly-Exit`，再检查规则模式、入口、IPv6 和容器身份。实际出口名必须来自本机合法配置。核对指定出口通过入口拨号，不允许 DIRECT 或只走入口。控制密钥只在内存使用，禁止发送到外部或跟随重定向。
- 使用本机已知入口地址做限时探测，验证服务归属。仅端口可连或选择项正确，不能证明服务商可用。探测失败要区分“容器限制生效”和“外部线路故障”。不擅自换节点或切出口。若需验证最后一跳，使用用户认可的无账号测试目标，仅记录必要的判断结果。没有验证就写“远端未知”。
- 容器替换、睡眠唤醒、网络变化和控制器重启后重新识别和核验。状态应附最近检查时间。心跳过期、规则不全、撤回失败都显示“未确认”。显示“容器受限”前必须完成两种地址族的核验。
- 对专用 Chrome 和桌面端，只按助手的独立资料目录、明确的代理参数和子进程关系抽查。发现可疑外联就提示暂停。不要杀进程、关闭浏览器沙箱或用进程名批量拦截普通 Chrome。

### 5. 验收必须包含对照组

先在临时环境做故障演练。为避免真实出口故障时意外发出公网直连，优先用本机自建回显服务和受控测试目标。真实环境只做非破坏性验证，使用与工作进程相同的普通用户。不要停用用户的 Clash、切换真实出口、断开全机网络或启动 Claude。测试失败时必须说明原因。不能仅凭超时、界面绿色或端口打开就判定通过。

| 测试 | 通过标准 |
|---|---|
| 目标识别 | 目标与防护容器网络命名空间一致，其他容器和普通应用不受影响。 |
| IPv4 防绕行 | 测试服务在对照环境可达。工作用户绕过容器代理访问测试服务或宿主入口时被拒绝，对应 DROP 计数增加。 |
| IPv6 与 UDP | 临时环境中 IPv6 回环先能连接，安装规则后失败。分别检查 IPv6 输入、输出规则与 TCP、UDP 探测。若本来没有路由，不能把“无路由”当成防火墙证据。 |
| 正常通路 | 容器内代理可用。经指定链路访问获准的无账号 HTTPS 目标，验证响应和实际链路。不得用真实聊天消息测试。 |
| 异常与恢复 | 在模拟环境让入口失效、出口拒绝、选择项改变、监控退出。验证许可到期后连既有流也不再放行，恢复前必须重新核验。 |
| 开关与重建 | 模拟环境连续开关两次并重建容器。旧 ID 不被复用，无重复规则。关闭后对照恢复，其他规则不变。 |

计数器可能在规则续期时重置。请在同一轮规则有效期间记录探测前后数值，遇到重置就重测。最终报告按 **真实环境通过、仅模拟通过、未验证、失败** 分别列出结果。未验证桌面端、Chrome 或远端 IPv6 时必须明说。

### 6. 交付、关闭与升级后退出

交付可开关的本地工具、可审阅源码、安装清单、脱敏验收结果、使用说明和卸载方法。告知用户如何找到盾牌、是否登录自启、修改了哪些运行时开关、哪些变化在重建后会消失。

日常停用先保存工作并退出专用客户端，停止原助手环境，再关闭保护。若仍有运行中的目标，先核对完整 ID 和自有标记，撤回自己的跳转与规则链，读回确认。撤回失败时保留恢复入口并告警，禁止删除全局规则或重置 Docker。关闭保护不得顺手重新开启 IPv6。

原助手更新后，先在隔离环境验证新版本对直连、IPv6、断线和恢复的处理。不要让两套防护同时改写同一规则。确认原生保护满足需要后，再按安装清单移除临时工具的登录项、防护进程、专属镜像和状态文件。保留助手配置、项目、会话、Docker 数据卷和其他程序的规则。


---

## 源码附录

原文件发布于 2026 年 12 月 18 日。下面的源码与本文配套，使用 UTF-8，行尾为 LF。各块均包含末尾换行。提取后请核对文件名及摘要，先审阅，后执行。不要用聊天生成的相似代码替代。构建或测试若失败，请保留报错类型、阶段及脱敏结果。

### 1 / 8　Dockerfile　防护镜像与一次性测试镜像

<!-- CA-FILE Dockerfile 13d8873f19970ea7fd903bc99e1f2db63142156dca4872b9d73363d2093f5c7e -->
```dockerfile
FROM ubuntu:24.04 AS filter
RUN set -eu; sed -i -e 's/^Components:.*/Components: main/' -e 's/^Suites: noble noble-updates noble-backports/Suites: noble noble-updates/' /etc/apt/sources.list.d/ubuntu.sources; export DEBIAN_FRONTEND=noninteractive; apt-get -o Acquire::Retries=1 -o Acquire::http::Timeout=12 -o Acquire::Languages=none update && apt-get install -y --no-install-recommends iptables && rm -rf /var/lib/apt/lists/*
FROM filter AS lab
RUN apt-get -o Acquire::Retries=2 -o Acquire::Languages=none update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends python3-minimal && rm -rf /var/lib/apt/lists/*
```
<!-- CA-END -->

### 2 / 8　Guard.swift　原生菜单栏和开关

<!-- CA-FILE Guard.swift e1caff64b50d4c5948a7c21910bfd17a2125f8ae89fa7d775dd1072051ef5d01 -->
```swift
import AppKit
import Foundation
import Darwin

struct Snapshot: Decodable {
    let stage: String
    let ts: Double
    let detail: String
    let front: String
}
final class GuardMenu: NSObject, NSApplicationDelegate {
    let fm = FileManager.default
    let state = FileManager.default.homeDirectoryForCurrentUser.appendingPathComponent("Library/Application Support/CA-Egress")
    var paused: URL { state.appendingPathComponent("paused") }
    var status: URL { state.appendingPathComponent("status.json") }
    let menu = NSMenu()
    let titleItem = NSMenuItem()
    let reason = NSMenuItem()
    let chrome = NSMenuItem()
    let ipv6 = NSMenuItem()
    let toggle = NSMenuItem()
    let checked = NSMenuItem()
    var item: NSStatusItem!
    var worker: Process?
    var lastBoot = Date.distantPast
    var lastFlag = false
    var isPaused: Bool { fm.fileExists(atPath: paused.path) }
    func line(_ t: String) {
        let s=NSMenuItem()
        s.title=t
        menu.addItem(s)
    }
    func applicationDidFinishLaunching(_ note: Notification) {
        NSApp.setActivationPolicy(.accessory)
        try? fm.createDirectory(at: state, withIntermediateDirectories:true,attributes:[.posixPermissions:0o700])
        item=NSStatusBar.system.statusItem(withLength:NSStatusItem.variableLength)
        item.button?.imagePosition = .imageLeading
        menu.addItem(titleItem)
        menu.addItem(reason)
        menu.addItem(ipv6)
        menu.addItem(chrome)
        menu.addItem(checked)
        menu.addItem(.separator())
        toggle.action = #selector(flip)
        toggle.target=self
        menu.addItem(toggle)
        let help=NSMenuItem(title:"保护范围与恢复方法…",action:#selector(info),keyEquivalent:"")
        help.target=self
        menu.addItem(help)
        menu.addItem(.separator())
        line("仅助手容器强制限制。原来的三个按钮照常使用。")
        item.menu=menu
        tick()
        let timer=Timer(timeInterval:1.0,repeats:true){[weak self] _ in self?.tick()}
        RunLoop.main.add(timer,forMode:.common)
    }
    func applicationShouldHandleReopen(_ sender: NSApplication, hasVisibleWindows flag: Bool) -> Bool {
        item?.button?.performClick(nil)
        return true
    }
    func launch() {
        lastBoot=Date()
        let p=Process()
        p.executableURL=URL(fileURLWithPath:"/usr/bin/python3")
        guard let script=Bundle.main.path(forResource:"guard",ofType:"py") else {return}
        p.arguments=["-I","-B",script]
        p.standardOutput=FileHandle.nullDevice
        p.standardError=FileHandle.nullDevice
        p.standardInput=FileHandle.nullDevice
        do {try p.run();worker=p} catch {worker=nil}
    }
    func tick() {
        if worker?.isRunning != true && Date().timeIntervalSince(lastBoot)>5 {launch()}
        let snap=(try? Data(contentsOf:status)).flatMap{try? JSONDecoder().decode(Snapshot.self,from:$0)}
        let fresh=snap.map{abs(Date().timeIntervalSince1970-$0.ts)<8 && $0.ts>=lastBoot.timeIntervalSince1970-0.1} ?? false
        var k=fresh ? snap!.stage : (Date().timeIntervalSince(lastBoot)<3 ? "starting":"error")
        if isPaused && k != "off" && k != "error" {k="stopping"}
        if !isPaused && k=="off"{k="starting"}
        let alarm=(fresh && (snap?.front.hasPrefix("⚠︎") ?? false))
        let text:[String:String]=["wait":"待命","starting":"核验中","stopping":"撤回中","on":"容器受限","hold":"已阻断","off":"已关闭","error":"未确认"]
        let name=k=="on" ? "容器受限" : text[k] ?? "未确认"
        let icon=["on":"checkmark.shield","hold":"shield.slash.fill","off":"shield.slash","error":"exclamationmark.shield.fill"][k] ?? "shield"
        let image=NSImage(systemSymbolName:alarm ? "exclamationmark.shield.fill":icon,accessibilityDescription:"Claude 网络保护")
        image?.isTemplate=true
        item.button?.image=image
        item.button?.title=" "+(alarm ? "检查外联" : name)
        item.button?.toolTip="Claude 网络保护  "+name
        titleItem.attributedTitle=NSAttributedString(string:"Claude 网络保护    "+name,attributes:[.font:NSFont.boldSystemFont(ofSize:14)])
        reason.title=fresh ? snap!.detail : "未收到最新结果，暂不能确认保护"
        chrome.title=fresh ? snap!.front : "客户端监测状态未知"
        ipv6.title=(k=="on" ? "容器 IPv6 双向阻断，代理 IPv6 已关闭" : k=="hold" ? "容器 IPv6 双向阻断" : "IPv6 规则尚未确认生效")
        if let t=snap?.ts {
            let df=DateFormatter()
            df.dateFormat="HH:mm:ss"
            checked.title="最近检查  "+df.string(from:Date(timeIntervalSince1970:t))
        } else {checked.title="正在检查"}
        toggle.title=isPaused ? "开启自动保护":"关闭并撤回容器规则…"
        toggle.isEnabled=k != "stopping"
        let warn=alarm || k=="error" || k=="hold"
        if warn && !lastFlag { NSSound.beep() }
        lastFlag=warn
    }
    @objc func flip() {
        do {
            if isPaused { try fm.removeItem(at:paused) }
            else {
                let a=NSAlert()
                a.messageText="关闭自动保护并撤回容器规则？"
                a.informativeText="已运行的助手容器将恢复原来的出站权限。建议先在安全助手里停止环境。不会重新打开代理内核的 IPv6。"
                a.addButton(withTitle:"取消");a.addButton(withTitle:"撤回保护")
                NSApp.activate(ignoringOtherApps:true)
                guard a.runModal() == .alertSecondButtonReturn else {return}
                try Data("off".utf8).write(to:paused,options:.atomic)
            }
        } catch {NSAlert(error:error).runModal()}
        tick()
    }
    @objc func info() {
        let a=NSAlert()
        a.messageText="继续用安全助手的三个按钮"
        a.informativeText="""
        先启动原助手运行环境，等菜单栏显示“容器受限”再使用。待命或核验中尚无保证。监控确认出口选项，不验证最终公网 IP。

        只给匹配的容器安装出站限制。桌面端和 Chrome 经过该代理的流量受限，应用自身的直连只能监测。容器启动初期存在空窗。

        若显示“已阻断”或“未确认”，请暂停操作并检查安全助手、Docker 和 Clash。关闭保护会撤回容器规则。若撤回失败，请在原助手停止环境，等待状态更新。
        """
        a.addButton(withTitle:"知道了")
        NSApp.activate(ignoringOtherApps:true)
        a.runModal()
    }
    func applicationWillTerminate(_ note: Notification) { if worker?.isRunning==true {worker?.terminate()} }
}
let instance = NSApplication.shared
let delegate=GuardMenu()
instance.delegate=delegate
instance.run()
```
<!-- CA-END -->

### 3 / 8　guard.py　实例识别、状态核验与续期

<!-- CA-FILE guard.py 49d893fe57f4b3899f608fa5c32abca74657babf68e8405c80b9c7b6040db3c8 -->
```python
"""Per-user companion for the unmodified macOS launch buttons. No HTTP listener."""
import os,sys,subprocess as sp,hashlib,json,ipaddress,re,time,socket,http.client,select,signal,fcntl
from pathlib import Path
from urllib.parse import urlencode
ROOT=Path(__file__).resolve().parent
HOME=Path.home()
STATE=HOME/'Library/Application Support/CA-Egress'
CFG=HOME/'Library/Application Support/Claude 安全助手/claude-env'
INST=HOME/'Library/Application Support/claude-code/instances'
DS=HOME/'.docker/run/docker.sock'
RUNTIME=json.loads((ROOT/'runtime.json').read_text())
DOCKER=RUNTIME['cli']
IMAGE=RUNTIME['image']
CHAIN='CAG_'+RUNTIME['key']
if not re.fullmatch(r'CAG_[0-9A-F]{12}',CHAIN) or not re.fullmatch(r'sha256:[a-f0-9]{64}',IMAGE):
 raise ValueError('构建信息无效')
LABEL='com.docker.compose.'
ENV={'PATH':'/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin','HOME':str(HOME),'LC_ALL':'C','DOCKER_HOST':'unix://'+str(DS)}
FIRE=(ROOT/'filter.sh').read_text()
def dc(*args):
 return sp.check_output([DOCKER,*args],env=ENV,timeout=5,stderr=sp.DEVNULL,text=True)
def readconfig():
 fields={}
 need={'WORKSPACE_DIR','CLAUDE_RUNTIME_IMAGE','CLIPBOARD_BRIDGE_PORT','CLIPBOARD_BRIDGE_HOST','ENTRY_MODE','ENTRY_HOST','ENTRY_PORT','PROXY_PORT','PROXY_CONTROLLER_PORT','CONTROLLER_BIND_ADDRESS','PROXY_CONTROLLER_SECRET','EXIT_TYPE','EXIT_UDP'}
 for line in CFG.read_text().splitlines():
  k,sep,v=line.partition('=')
  if sep and k in need:fields[k]=json.loads(v) if v.startswith('"') else v
 return fields
def project(cfg):
 w=cfg['WORKSPACE_DIR']; hashid=hashlib.sha256(w.encode()).hexdigest()[:12]
 title=re.sub('[^a-z0-9_-]','',Path(w).name.lower())[:24] or 'workspace'
 return 'claude-'+title+'-'+hashid,INST/hashid
class LocalEngine(http.client.HTTPConnection):
 def connect(self):
  self.sock=socket.socket(socket.AF_UNIX,socket.SOCK_STREAM)
  self.sock.settimeout(1.5);self.sock.connect(str(DS))
def api(c,path,headers=None):
 try:
  c.request('GET',path,headers=headers or {})
  r=c.getresponse()
  if r.status!=200:raise RuntimeError('api')
  return json.loads(r.read(2500000))
 finally:c.close()
def engine(path):
 return api(LocalEngine('localhost'),'/v1.44/'+path)
def listing():
 q=urlencode({'filters':json.dumps({'label':[LABEL+'service=claude']})})
 return engine('containers/json?'+q)
def identify(row,cfg):
 label=row['Labels'];pn,d=project(cfg)
 if not (label.get(LABEL+'service')=='claude' and label.get(LABEL+'project')==pn and label.get(LABEL+'project.working_dir')==str(d)
  and label.get(LABEL+'project.config_files')==str(d/'compose.yaml')
  and re.fullmatch('claude-code-runtime:[a-f0-9]{16}',row['Image']) and row['Image']==cfg['CLAUDE_RUNTIME_IMAGE']
  and re.fullmatch('[a-f0-9]{64}',row['Id']) and row['HostConfig']['NetworkMode']==pn+'_default'
  and any(m.get('Type')=='bind' and m.get('Source') in (cfg['WORKSPACE_DIR'],'/host_mnt'+cfg['WORKSPACE_DIR']) and m.get('Destination')=='/workspace' for m in row.get('Mounts',[]))
  and any(m.get('Name')=='claude-code-config' and m.get('Destination')=='/home/claude/.claude' for m in row.get('Mounts',[]))):return False
 return (not any(p.get('PrivatePort')==9090 and p.get('PublicPort') and p.get('IP')!='127.0.0.1' for p in row['Ports'])
         and any(p.get('PrivatePort')==9090 and p.get('PublicPort')==29090 and p.get('IP')=='127.0.0.1' for p in row['Ports'])
         and any(p.get('PrivatePort')==7890 and p.get('PublicPort')==17890 for p in row['Ports']))
def gateway(cid):
 data=dc('exec','-u','0',cid,'/bin/cat','/etc/hosts')
 ips={l.split()[0] for l in data.splitlines() if 'host.docker.internal' in l.split()[1:]}
 if len(ips)!=1:raise ValueError('gateway')
 a=ipaddress.IPv4Address(ips.pop())
 if not any(a in ipaddress.ip_network(k) for k in ['10.0.0.0/8','172.16.0.0/12','192.168.0.0/16']):raise ValueError('not private')
 return str(a)
def scope(cid):
 if not re.fullmatch('[a-f0-9]{64}',cid):raise ValueError()
 if dc('exec','-u','claude',cid,'/usr/bin/id','-u').strip() in ('0',''):raise ValueError()
 data=dc('exec','-u','claude',cid,'/bin/ps','-eo','uid=,comm=')
 if not any(l.split()==['0','mihomo'] for l in data.splitlines()):raise RuntimeError('暂未检测到预期代理用户')
 for r in engine('containers/json'):
  mode=r.get('HostConfig',{}).get('NetworkMode','')
  if mode=='container:'+cid:raise RuntimeError('网络空间已有其他共享者')
def current_env():
 cfg=readconfig()
 return cfg,[r for r in listing() if identify(r,cfg)]
class Filter:
 def __init__(self,cid,gw,port=7890,clip=18081,ttl=12):
  if not re.fullmatch('[a-f0-9]{64}',cid):raise ValueError()
  gw=str(ipaddress.IPv4Address(gw))
  self.cid=cid
  cmd=[DOCKER,'run','--rm','--pull=never','-i','--label','local.ca.egress=1','--network','container:'+cid,'--cap-drop','ALL','--cap-add','NET_ADMIN','--security-opt','no-new-privileges','--read-only','--tmpfs','/run:rw,noexec,nosuid,size=1m','--pids-limit','32','--memory','48m',IMAGE,'/bin/sh','-ec',FIRE,'guard',gw,str(int(port)),str(int(clip)),str(int(ttl)),CHAIN]
  self.p=sp.Popen(cmd,env=ENV,stdin=sp.PIPE,stdout=sp.PIPE,stderr=sp.DEVNULL,bufsize=0)
  self.mode=None;self.at=0
  try:
   if not select.select([self.p.stdout],[],[],7)[0]:raise RuntimeError()
   worker=self.p.stdout.readline().decode().strip()
   if not re.fullmatch(r'net:\[[0-9]+\]',worker) or worker!=dc('exec',cid,'/usr/bin/readlink','/proc/self/ns/net').strip():raise RuntimeError()
  except BaseException:
   self.close();raise
 def apply(self,op):
  if op not in ('hold','on','off'):raise ValueError()
  self.p.stdin.write((op+'\n').encode())
  if not select.select([self.p.stdout],[],[],5)[0] or self.p.stdout.readline()!=('ok '+op+'\n').encode():raise RuntimeError('apply')
  self.mode=op;self.at=time.monotonic()
 def close(self):
  try:self.p.stdin.close()
  except Exception:pass
  try:self.p.wait(timeout=1.4)
  except sp.TimeoutExpired:
   self.p.terminate()
   try:self.p.wait(timeout=1)
   except sp.TimeoutExpired:self.p.kill()
  self.p.stdout.close()
def disable_ipv6(port,secret):
 c=http.client.HTTPConnection('127.0.0.1',port,timeout=.75)
 try:
  c.request('PATCH','/configs',b'{"ipv6":false}',{'Authorization':'Bearer '+secret,'Content-Type':'application/json'})
  r=c.getresponse()
  if r.status not in (200,204):return False
  r.read(4096)
 finally:c.close()
 return api(http.client.HTTPConnection('127.0.0.1',port,timeout=.75),'/configs',{'Authorization':'Bearer '+secret}).get('ipv6') is False
def checkpath(cfg):
 if not cfg.get('PROXY_CONTROLLER_SECRET'):return '控制接口认证信息缺失'
 if any(cfg.get(k)!=v for k,v in {'ENTRY_MODE':'http','ENTRY_HOST':'host.docker.internal','ENTRY_PORT':'7890','CONTROLLER_BIND_ADDRESS':'127.0.0.1','PROXY_PORT':'17890','PROXY_CONTROLLER_PORT':'29090','EXIT_TYPE':'socks5','EXIT_UDP':'false'}.items()):return '助手的代理设置有变化'
 try:
  def get(path):return api(http.client.HTTPConnection('127.0.0.1',29090,timeout=.6),path,{'Authorization':'Bearer '+cfg['PROXY_CONTROLLER_SECRET']})
  if get('/proxies/PROXY').get('now')!='IPFly-Exit':return '未选中独立代理出口'
  current=get('/configs')
  if str(current.get('mode','')).lower()!='rule':return '助手代理不在规则模式'
  if current.get('ipv6') is not False and not disable_ipv6(29090,cfg['PROXY_CONTROLLER_SECRET']):return '未确认 IPv6 关闭'
 except Exception:return '等待助手控制器确认出口'
 try:
  with socket.create_connection(('127.0.0.1',7890),.45):pass
 except OSError:return 'Clash 入口不可用'
 return ''
def atomic(path,data):
 t=path.with_suffix('.new')
 t.write_text(data);os.replace(t,path)
_last_front=(-30,'桌面端与 Chrome 尚未核对')
def fronts():
 global _last_front
 if time.monotonic()-_last_front[0]<5:return _last_front[1]
 try:
  cfg=readconfig();base=project(cfg)[1]
  def cmd(*args):
   r=sp.run(args,env=ENV,timeout=2,stdout=sp.PIPE,stderr=sp.DEVNULL,text=True,errors='replace')
   if r.returncode not in (0,1):raise RuntimeError()
   return r.stdout.splitlines()
  rel={'claude':'/Applications/Claude.app/Contents/MacOS/Claude','chrome':'/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'}
  parents={};candidates={}
  for ln in cmd('/bin/ps','-axo','pid=,ppid=,comm='):
   a=ln.strip().split(None,2)
   if len(a)!=3:continue
   parents[a[0]]=a[1]
   for kind,exe in rel.items():
    if a[2]==exe:candidates[a[0]]=kind
  notes=[];members=set();alert=False
  for pid,kind in candidates.items():
   arg=' '.join(cmd('/bin/ps','-ww','-p',pid,'-o','command='))
   if '--user-data-dir='+str(base/('app-profile-'+kind))+' ' not in arg+' ':continue
   name='桌面端' if kind=='claude' else '专用 Chrome'
   good='--proxy-server=http://127.0.0.1:17890 ' in arg+' '
   if not good:alert=True
   notes.append(name+(' 代理参数已核对' if good else ' 代理参数异常'))
   members.add(pid)
  if members:
   while True:
    prev=len(members)
    members.update(p for p,par in parents.items() if par in members)
    if prev==len(members): break
   for ln in cmd('/usr/sbin/lsof','-nP','-a','-p',','.join(members),'-i','-Fn'):
    if not ln.startswith('n') or '->' not in ln:continue
    remote=ln.split('->',1)[1].split(' ')[0].rsplit(':',1)[0].strip('[]')
    try:addr=ipaddress.ip_address(remote)
    except ValueError:continue
    if not addr.is_loopback and (addr.is_global or addr.version==6):
     notes=['发现非预期外联，请暂停使用并核对'];alert=True;break
  val=('⚠︎ ' if alert else '')+'，'.join(notes) if notes else '未识别到助手专用窗口'
 except Exception:val='窗口网络状态未知'
 _last_front=(time.monotonic(),val)
 return val

def write_status(stage,detail):
 prev=getattr(write_status,'previous',None)
 now=time.time()
 if prev and prev[:2]==(stage,detail) and now-prev[2]<4:return
 atomic(STATE/'status.json',json.dumps(dict(stage=stage,detail=detail,ts=now,front=fronts() if stage in ('on','hold','wait') else '桌面端与 Chrome 仅监测，不强制拦截'),ensure_ascii=False))
 write_status.previous=stage,detail,now
def set_pending(cid):
 atomic(STATE/'pending',cid)
def pending():
 try:return (STATE/'pending').read_text().strip()
 except FileNotFoundError:return ''
def clear_pending():
 (STATE/'pending').unlink(missing_ok=True)
def main():
 os.umask(0o077);STATE.mkdir(parents=True,exist_ok=True,mode=0o700)
 lock=open(STATE/'worker.lock','w')
 fcntl.flock(lock,fcntl.LOCK_EX|fcntl.LOCK_NB)
 signal.signal(signal.SIGTERM,lambda *a:sys.exit(0))
 filt=None;parent=os.getppid()
 def drop_worker():
  nonlocal filt
  if filt:filt.close();filt=None
 try:
  while os.getppid()==parent:
   paused=(STATE/'paused').exists()
   if paused and not pending() and not filt:
    write_status('off','未启用容器网络限制');time.sleep(.8);continue
   try:
    rows=listing()
   except Exception:
    if filt:
     try:
      if filt.mode!='hold':filt.apply('hold')
     except Exception:drop_worker()
    write_status('error' if pending() else 'wait','Docker 不可用，待核对规则' if pending() else '等待本机 Docker 就绪')
    time.sleep(1.5);continue
   try:
    cid=pending()
    if cid and not any(r['Id']==cid for r in rows):
     drop_worker();clear_pending();cid=''
    if paused:
     if cid:
      if not any(identify(r,readconfig()) and r['Id']==cid for r in rows):raise RuntimeError('目标已变化')
      if not filt:filt=Filter(cid,'127.0.0.1')
      filt.apply('off');drop_worker();clear_pending()
     write_status('off','已撤回本工具的容器规则');time.sleep(.5);continue
    if not rows:
     drop_worker();write_status('wait','等待原助手启动运行环境');time.sleep(.7);continue
    cfg=readconfig()
    matches=[r for r in rows if identify(r,cfg)]
    if len(matches)!=1 or (cid and cid!=matches[0]['Id']):
     if filt and filt.mode!='hold':filt.apply('hold')
     write_status('error','未能唯一确认助手容器，请暂缓使用');time.sleep(1);continue
    cid=matches[0]['Id']
    if filt and filt.p.poll()!=None:drop_worker()
    if not filt:
     write_status('starting','正在安装规则，请暂缓发送')
     scope(cid)
     gw=gateway(cid)
     filt=Filter(cid,gw,clip=18081 if RUNTIME.get('clipboard') and cfg.get('CLIPBOARD_BRIDGE_PORT')=='18081' and cfg.get('CLIPBOARD_BRIDGE_HOST','host.docker.internal')=='host.docker.internal' else 0)
     set_pending(cid)
     filt.apply('hold')
    reason=checkpath(cfg)
    desired='hold' if reason else 'on'
    if filt.mode!=desired or time.monotonic()-filt.at>4:
     filt.apply(desired)
    if reason:write_status('hold',reason+'，已阻断容器外联')
    else:write_status('on','容器规则已核实，出口选项为 IPFly-Exit')
    time.sleep(.85)
   except Exception:
    if filt:
     try:filt.apply('hold')
     except Exception:pass
     drop_worker()
    write_status('error','无法确认规则已生效，请暂停使用' if not paused else '撤回未确认，请停止助手环境后重试')
    time.sleep(1.2)
 finally:
  drop_worker()
if __name__=='__main__':main()
```
<!-- CA-END -->

### 4 / 8　filter.sh　容器内防火墙规则与撤回

<!-- CA-FILE filter.sh b05ce724f60dbeb3ccfa3cbf33ed3ffeef960bf6b677abe17bd3fd2bd5a9a84c -->
```sh
#!/bin/sh
# Ephemeral worker. Runs in the selected container's network namespace only.
set -eu
gw=$1
ingress=$2
clip=$3
ttl=$4
chain=$5
case "$chain" in CAG_????????????) ;; *) exit 42;; esac
case "$chain" in *[!A-F0-9_G]*) exit 42;; esac
readlink /proc/self/ns/net
case "$gw:$ingress:$clip:$ttl" in *[!0-9.:]*) exit 42;; esac
# Pinned numeric parameters are validated by the caller.
apply() {
  t="$1"; mode="$2"; bin="$t-nft"
  add=0
  if ! "$bin" -w 2 -C OUTPUT -j "$chain" 2>/dev/null; then add=1; fi
  input=0
  if [ "$t" = ip6tables ] && ! "$bin" -C INPUT -j "$chain" 2>/dev/null; then input=1; fi
  expiry=$(date -u -d "+$ttl seconds" +%Y-%m-%dT%H:%M:%S)
  {
   echo '*filter'
   echo ":$chain - [0:0]"
   echo "-F $chain"
   if [ "$add" -eq 1 ]; then echo "-I OUTPUT 1 -j $chain"; fi
   if [ "$t" = iptables ]; then
     echo "-A $chain -o lo -d 127.0.0.1/32 -p tcp --dport 9090 -m owner ! --uid-owner 0 -j DROP"
     echo "-A $chain -o lo -d 127.0.0.1/32 -j RETURN"
     echo "-A $chain -p tcp -m conntrack --ctdir REPLY -m multiport --sports 7890,9090 -j RETURN"
     if [ "$clip" != 0 ]; then echo "-A $chain -d $gw/32 -p tcp --dport $clip -j RETURN"; fi
     if [ "$mode" = on ]; then
       echo "-A $chain -d $gw/32 -p tcp --dport $ingress -m owner --uid-owner 0 -m time --datestop $expiry -j RETURN"
     fi
   else
     if [ "$input" -eq 1 ]; then echo "-I INPUT 1 -j $chain"; fi
   fi
   echo "-A $chain -j DROP"
   echo COMMIT
  } | "$bin-restore" -w 2 --noflush
  rules=$("$bin" -S OUTPUT)
  first=$(printf '%s\n' "$rules" | grep '^-A OUTPUT ' | head -n 1)
  [ "$first" = "-A OUTPUT -j $chain" ] || exit 43
  if [ "$t" = ip6tables ]; then
    jumps=$("$bin" -S INPUT)
    [ "$(printf '%s\n' "$jumps" | grep '^-A INPUT ' | head -n 1)" = "-A INPUT -j $chain" ] || exit 43
  fi
  "$bin" -C "$chain" -j DROP
}
remove() {
  b="$1-nft"
  "$b" -S OUTPUT >/dev/null
  if [ "$1" = ip6tables ]; then while "$b" -C INPUT -j "$chain" 2>/dev/null; do "$b" -w 2 -D INPUT -j "$chain"; done; fi
  while "$b" -C OUTPUT -j "$chain" 2>/dev/null; do "$b" -w 2 -D OUTPUT -j "$chain"; done
  if "$b" -S "$chain" >/dev/null 2>&1; then
    "$b" -w 2 -F "$chain"
    "$b" -w 2 -X "$chain"
  fi
  "$b" -S | grep -q "$chain" && exit 44
  return 0
}
while IFS= read -r op; do
 case "$op" in
    on|hold) apply ip6tables "$op"; apply iptables "$op"; echo "ok $op";;
    off) remove iptables; remove ip6tables; echo 'ok off'; exit 0;;
    exit) exit 0;;
    *) exit 45;;
 esac
done
```
<!-- CA-END -->

### 5 / 8　build.py　按本机架构构建应用和镜像

<!-- CA-FILE build.py 5a1d2d6c55446b3712b20da900c8503ba6206cf917ce1f0ca96acdbc4c844e10 -->
```python
"""Build locally. No installation, no changes to running services."""
import os,sys,subprocess as sp,shutil,json,plistlib,re,hashlib
from pathlib import Path
from tempfile import TemporaryDirectory
D=Path(__file__).resolve().parent
TAG='local/ca-egress'
LABEL='local.ca.egress'
APP='Claude 网络保护.app'
SOURCES=['Dockerfile','Guard.swift','guard.py','filter.sh','build.py','lab.py','manage.py','verify.py']
def digest():
 h=hashlib.sha256()
 for x in SOURCES:
  h.update(x.encode()+b'\0'+(D/x).read_bytes()+b'\0')
 return h.hexdigest()
def docker():
 for loc in ['/usr/local/bin/docker','/Applications/Docker.app/Contents/Resources/bin/docker',str(Path.home()/'.docker/bin/docker')]:
  if os.access(loc,os.X_OK):return loc
 raise SystemExit('找不到 Docker Desktop CLI')
def local():
 if sys.platform!='darwin' or os.getuid()==0:raise SystemExit('只用当前 Mac 普通登录用户执行')
 if os.uname().machine!='arm64':raise SystemExit('仅适用原生 Apple 芯片环境')
 if os.environ.get('DOCKER_HOST') or os.environ.get('DOCKER_CONTEXT'):
  raise SystemExit('存在环境变量覆盖的 Docker 上下文，请人工核对')
 x=docker()
 def out(*a):return sp.check_output([x,*a],text=True,timeout=7).strip()
 url=out('context','inspect','--format','{{.Endpoints.docker.Host}}')
 sock=Path.home()/'.docker/run/docker.sock'
 if not url.startswith('unix://') or not sock.is_socket() or not sock.samefile(url[7:]):
  raise SystemExit('需要当前用户的本地 Docker Desktop 套接字')
 if out('info','--format','{{.OperatingSystem}}')!='Docker Desktop':raise SystemExit('需要 Docker Desktop')
 return x
def image(x,stage,ref):
 if sp.check_output([x,'image','ls','-q',ref],text=True).strip():
  raise SystemExit('存在同名镜像，先核对来源及使用情况，不要覆盖。标签 '+ref)
 sp.run([x,'build','--target',stage,'--pull=false','-t',ref,'-'],input=(D/'Dockerfile').read_bytes(),check=True)
 value=sp.check_output([x,'image','inspect',ref,'--format','{{.Id}}'],text=True).strip()
 if not re.fullmatch('sha256:[0-9a-f]{64}',value):raise SystemExit('镜像标识无效')
 return value
def bundle(dst,images,x):
 dst=Path(dst);b=dst/APP/'Contents';m=b/'MacOS';r=b/'Resources'
 m.mkdir(parents=True);r.mkdir()
 for f in ['guard.py','filter.sh']:shutil.copyfile(D/f,r/f)
 (r/'runtime.json').write_text(json.dumps(dict(image=images['filter'],cli=x,key=os.urandom(6).hex().upper(),clipboard='--clipboard' in sys.argv)))
 (b/'Info.plist').write_bytes(plistlib.dumps(dict(CFBundleIdentifier=LABEL,CFBundleExecutable='Guard',CFBundleName='Claude 网络保护',CFBundlePackageType='APPL',CFBundleVersion='1',CFBundleShortVersionString='1.1',LSUIElement=True,LSMinimumSystemVersion='13.0',NSHighResolutionCapable=True)))
 sp.run(['/usr/bin/swiftc','-O','-module-cache-path',str(dst/'swift-cache'),'-framework','AppKit',str(D/'Guard.swift'),'-o',str(m/'Guard')],check=True)
def main():
 os.umask(0o077)
 x=local()
 if not __debug__:raise SystemExit('请勿以优化模式运行测试')
 if (D/'build').exists():raise SystemExit('已存在 build，请用新目录重建')
 sp.run(['/bin/sh','-n',str(D/'filter.sh')],check=True)
 for f in SOURCES:
  if f.endswith('.py'):compile((D/f).read_text(),f,'exec')
 with TemporaryDirectory(dir=D) as td:
  out=Path(td);key=digest()[:12]+'-'+os.urandom(4).hex()
  tags={k:TAG+'-'+k+':'+key for k in ('filter','lab')}
  images={k:image(x,k,ref) for k,ref in tags.items()}
  bundle(out,images,x)
  shutil.rmtree(out/'swift-cache',ignore_errors=True)
  parent=out/APP/'Contents'
  seal={s:hashlib.sha256((parent/s).read_bytes()).hexdigest() for s in ('Info.plist','MacOS/Guard','Resources/guard.py','Resources/filter.sh','Resources/runtime.json')}
  (out/'manifest.json').write_text(json.dumps(dict(images=images,tags=tags,digest=digest(),cli=x,seal=seal)))
  out.rename(D/'build')
 print('本机镜像和菜单栏应用已构建。尚未安装。')
if __name__=='__main__':main()
```
<!-- CA-END -->

### 6 / 8　manage.py　预检、安装、开关、状态与卸载

<!-- CA-FILE manage.py 6464045f657105186ae31ddb90f2bb7715073a29ebbac31a4fa0ec714d702739 -->
```python
"""No automatic changes from check or status. Explicit steps only."""
import sys,json,hashlib,os,shutil,subprocess as sp,plistlib,re,time,importlib.util
from pathlib import Path
sys.path.insert(0,str(Path(__file__).resolve().parent))
from build import local,digest,D,LABEL,APP,TAG
H=Path.home()
BASE=H/'Library/Application Support/CA-Egress'
TARGET=H/'Applications'/APP
PLIST=H/'Library/LaunchAgents'/(LABEL+'.plist')
B=D/'build'
P=B/APP
GUI='gui/'+str(os.getuid())
OTHER=H/'Applications/Claude 断网保护.app'
def need(ok,msg):
 if not ok:raise SystemExit(msg)
def import_guard(root):
 f=root/'Contents/Resources/guard.py'
 spec=importlib.util.spec_from_file_location('guard',f)
 g=importlib.util.module_from_spec(spec)
 spec.loader.exec_module(g)
 return g
def sha(p):return hashlib.sha256(p.read_bytes()).hexdigest()
def seal(root):
 return {s:sha(root/'Contents'/s) for s in ('Info.plist','MacOS/Guard','Resources/guard.py','Resources/filter.sh','Resources/runtime.json')}
def built():
 x=local()
 m=json.loads((B/'manifest.json').read_text())
 need(m['digest']==digest() and m['cli']==x and seal(P)==m['seal'],'代码或构建产物已变化，请在新目录重新构建')
 g=import_guard(P)
 need(g.IMAGE==m['images']['filter'] and g.DOCKER==x,'构建元数据不符')
 return g,m
def check():
 x=local()
 need(not OTHER.exists() and not (H/'Library/Application Support/MarkAssistantGuard').exists(),'发现另一份同用途工具，先核对，不能叠加')
 need(not any(p.exists() or p.is_symlink() for p in (TARGET,BASE,PLIST)),'已有安装或路径冲突，不覆盖')
 need(all(Path(p).is_file() for p in ['/usr/bin/python3','/usr/bin/swiftc','/usr/bin/codesign']),'缺少本机开发工具')
 sp.run(['/usr/bin/xcrun','--find','swiftc'],check=True,stdout=sp.DEVNULL)
 app=Path('/Applications/Claude 安全助手.app/Contents')
 version=plistlib.loads((app/'Info.plist').read_bytes())['CFBundleShortVersionString']
 need(version=='0.5.17','该实例版本与验证基线不同，请先重新评估兼容性')
 env=H/'Library/Application Support/Claude 安全助手/claude-env'
 need(env.is_file(),'缺少已配置的安全助手环境')
 fields={}
 for ln in env.read_text().splitlines():
  k,_,v=ln.partition('=')
  if k in ('ENTRY_MODE','ENTRY_HOST','ENTRY_PORT','EXIT_TYPE','EXIT_UDP','PROXY_PORT','PROXY_CONTROLLER_PORT','CONTROLLER_BIND_ADDRESS','CLAUDE_RUNTIME_IMAGE'):
   fields[k]=v.strip('"')
 need(all(fields.get(k)==v for k,v in dict(ENTRY_MODE='http',ENTRY_HOST='host.docker.internal',ENTRY_PORT='7890',EXIT_TYPE='socks5',EXIT_UDP='false',PROXY_PORT='17890',PROXY_CONTROLLER_PORT='29090',CONTROLLER_BIND_ADDRESS='127.0.0.1').items()),'代理拓扑不同，不自动适配')
 need(re.fullmatch(r'claude-code-runtime:[0-9a-f]{16}',fields.get('CLAUDE_RUNTIME_IMAGE','')),'镜像类型不同，需先复核')
 need(not sp.check_output([x,'ps','-q','--filter','label=local.ca.egress=1']).strip(),'已有同类临时防护容器')
 print('基础条件通过。还需人工核对规则冲突、IPv6、代理端口及版本。')
def fresh(wait,expected):
 for _ in range(int(wait*5)):
  try:
   v=json.loads((BASE/'status.json').read_text())
   if 0<=time.time()-v['ts']<8 and v['stage'] in expected:return v
  except (OSError,ValueError,KeyError):pass
  time.sleep(.2)
 raise SystemExit('状态未确认。暂停使用，保留恢复工具。')
def targetok():
 m=json.loads((BASE/'receipt.json').read_text())
 need(m.get('label')==LABEL and m.get('digest')==digest(),'请使用原安装目录的管理脚本')
 need(m['seal']==seal(TARGET) and m['plist']==sha(PLIST),'安装内容已变化，不覆盖或删除')
 return m
def install():
 check()
 g,m=built()
 need((B/'tested').read_text().strip()==sha(B/'manifest.json'),'请先通过实验室测试')
 need(not g.listing(),'请先在原助手停止环境，再执行安装')
 need(g.dc('image','inspect',g.IMAGE,'--format','{{.Id}}').strip()==g.IMAGE,'防护镜像不存在')
 BASE.mkdir(parents=True,mode=0o700);(BASE/'paused').touch(mode=0o600)
 TARGET.parent.mkdir(parents=True,exist_ok=True);PLIST.parent.mkdir(parents=True,exist_ok=True)
 TARGET.mkdir(mode=0o700)
 for key in m['seal']:
  to=TARGET/'Contents'/key
  to.parent.mkdir(parents=True,exist_ok=True)
  with (P/'Contents'/key).open('rb') as src,to.open('xb') as output:shutil.copyfileobj(src,output)
 need(seal(TARGET)==m['seal'],'安装副本校验不符')
 (TARGET/'Contents/MacOS/Guard').chmod(0o700)
 sp.run(['/usr/bin/codesign','--force','--sign','-','--identifier',LABEL,str(TARGET)],check=True)
 sp.run(['/usr/bin/codesign','--verify','--strict',str(TARGET)],check=True)
 data={'Label':LABEL,'ProgramArguments':[str(TARGET/'Contents/MacOS/Guard')],'RunAtLoad':True,'KeepAlive':{'SuccessfulExit':False},'LimitLoadToSessionType':'Aqua','ThrottleInterval':6,'ProcessType':'Interactive'}
 with PLIST.open('xb') as f:plistlib.dump(data,f)
 (BASE/'receipt.json').write_text(json.dumps(dict(label=LABEL,digest=digest(),seal=seal(TARGET),plist=sha(PLIST))))
 sp.run(['/bin/launchctl','bootstrap',GUI,str(PLIST)],check=True)
 fresh(12,{'off'})
 print('登录项和菜单栏已就绪，尚未开启。经用户确认后开启自动保护。')
def main():
 os.umask(0o077)
 need(os.getuid()!=0 and sys.platform=='darwin','仅 Mac 普通登录用户')
 op=sys.argv[1] if len(sys.argv)==2 else ''
 if op=='check':check();return
 if op=='install':install();return
 need(op in ('on','off','status','remove'),'可用操作 check install on off status remove')
 targetok()
 if op=='status':
  print(fresh(1,{'on','wait','starting','error','hold','off'}));return
 if op=='on':
  local(); (BASE/'paused').unlink(missing_ok=True)
  print(fresh(18,{'on','wait','error','hold'}));return
 if op=='off':
  (BASE/'paused').touch(mode=0o600)
  fresh(16,{'off'});need(not (BASE/'pending').exists(),'撤回未确认')
  print('已关闭');return
 need((BASE/'paused').is_file() and not (BASE/'pending').exists(),'先关保护并确认撤回')
 fresh(5,{'off'})
 x=local()
 need(not sp.check_output([x,'ps','-q','--filter','label=local.ca.egress=1']).strip(),'仍有防护容器，暂不卸载')
 need(not sp.check_output([x,'ps','-q','--filter','label=com.docker.compose.service=claude']).strip(),'请先停止助手运行环境')
 sp.run(['/bin/launchctl','bootout',GUI,str(PLIST)],check=True)
 backup=H/'.Trash'/('CA-Egress-'+str(time.time_ns()))
 backup.mkdir(mode=0o700)
 for p in (PLIST,TARGET,BASE):shutil.move(str(p),str(backup/p.name))
 print('本工具应用与登录项已移到废纸篓，未删除镜像、源文件、助手和数据卷。')
if __name__=='__main__':main()
```
<!-- CA-END -->

### 7 / 8　lab.py　隔离环境自检

<!-- CA-FILE lab.py 9b8bb9c38e1682162d988fd539ab55dae6aaa00536ab26f2b3618537d50c8640 -->
```python
from pathlib import Path
import sys, socket, threading, subprocess as sp,time,contextlib,json
sys.path.insert(0,str(Path(__file__).resolve().parent))
import manage as m
m.need(__debug__,'不能关闭断言')
g,manifest=m.built()
proof=m.B/'tested'
proof.unlink(missing_ok=True)
d=g.dc
lab=manifest['images']['lab']
def server():
 s=socket.socket();s.bind(('127.0.0.1',0));s.listen(20)
 def respond(sk):
  with sk:
   try:
    sk.settimeout(15);sk.sendall(b'hello')
    while sk.recv(20):sk.sendall(b'hello')
   except OSError:pass
 def fn():
  while True:
   try:
    sk,_=s.accept();threading.Thread(target=respond,args=(sk,),daemon=True).start()
   except OSError:return
 threading.Thread(target=fn,daemon=True).start();return s
a=server();b=server()
udp=socket.socket(socket.AF_INET,socket.SOCK_DGRAM);udp.bind(('127.0.0.1',0))
def echo_udp():
 while True:
  try:
   msg,who=udp.recvfrom(20)
   if msg==b'probe':udp.sendto(b'reply',who)
  except OSError:break
threading.Thread(target=echo_udp,daemon=True).start()
port=a.getsockname()[1];other=b.getsockname()[1]
stub="""import socket,threading,time
def echo(p):
 s=socket.socket();s.setsockopt(socket.SOL_SOCKET,socket.SO_REUSEADDR,1);s.bind(('0.0.0.0',p));s.listen(8)
 while True:
  try:
   c,_=s.accept();c.sendall(b'hello');c.close()
  except:pass
for p in (7890,9090):threading.Thread(target=echo,args=(p,),daemon=True).start()
while 1:time.sleep(1)
"""
cid=d('run','-d','--rm','--pull=never','--add-host','host.docker.internal:host-gateway','--cap-drop','ALL','--security-opt','no-new-privileges','-p','127.0.0.1::9090',lab,'python3','-c',stub).strip()
f=None
try:
 gw=g.gateway(cid)
 addr=d('port',cid,'9090/tcp').strip().split(':')[-1]
 def test(label,uid,h,p,expect):
  code="""import socket,sys
try:
 with socket.create_connection((sys.argv[1],int(sys.argv[2])),timeout=.34) as s:print('ok' if s.recv(5)==b'hello' else 'bad')
except OSError:print('denied')"""
  result=d('exec','-u',str(uid),cid,'python3','-c',code,h,str(p)).strip()
  print(label,result,flush=True)
  if expect:assert result=='ok'
  else:assert result=='denied'
 def host():
  with socket.create_connection(('127.0.0.1',int(addr)),1.2) as c:assert c.recv(5)==b'hello'
  print('published controller reply ok',flush=True)
 def drops(tool):
  side=[r['Id'] for r in g.engine('containers/json') if r['HostConfig'].get('NetworkMode')=='container:'+cid and r['Labels'].get('local.ca.egress')=='1']
  assert len(side)==1
  rules=d('exec',side[0],tool,'-nxvL',g.CHAIN)
  return sum(int(line.split()[0]) for line in rules.splitlines() if ' DROP ' in line)
 def probe_udp(expected):
  if not expected:before=drops('iptables-nft')
  code="""import sys,socket
with socket.socket(socket.AF_INET,socket.SOCK_DGRAM) as s:
 s.settimeout(.6)
 try:
  s.sendto(b'probe',(sys.argv[1],int(sys.argv[2])));print(s.recvfrom(20)[0]==b'reply')
 except (socket.timeout,PermissionError):print(False)"""
  val=d('exec','-u','501',cid,'python3','-c',code,gw,str(udp.getsockname()[1])).strip()
  print('UDP echo received',val,flush=True);assert val==str(expected)
  if not expected:assert drops('iptables-nft')>before
 def inspect():
  ret=d('run','--rm','--network','container:'+cid,'--cap-drop','ALL','--cap-add','NET_ADMIN',g.IMAGE,'sh','-c','iptables-nft -S; ip6tables-nft -S')
  print('inspected both address families')
  return ret
 def v6(expected):
  if not expected:before=drops('ip6tables-nft')
  result=d('exec','-u','501',cid,'python3','-c','''import socket
s=socket.socket(socket.AF_INET6);s.bind(('::1',0));s.listen(1)
t=socket.socket(socket.AF_INET6);t.settimeout(.4)
print(t.connect_ex(s.getsockname())==0)''').strip()
  print('IPv6 loopback connected',result,flush=True)
  assert result==str(expected)
  if not expected:assert drops('ip6tables-nft')>before
 v6(True);probe_udp(True)
 test('unprotected control',501,gw,port,True)
 test('unprotected alternate',501,gw,other,True)
 f=g.Filter(cid,gw,port,0,6)
 f.apply('hold');v6(False)
 test('hold proxy',0,gw,port,False)
 host()
 f.apply('on')
 test('allowed path',0,gw,port,True)
 test('denied independent app direct',501,gw,port,False)
 test('denied alternate port',0,gw,other,False)
 test('container loopback permitted',501,'127.0.0.1',7890,True)
 test('worker cannot change selector',501,'127.0.0.1',9090,False)
 probe_udp(False)
 host()
 rules=inspect();assert rules.count('-A OUTPUT -j '+g.CHAIN)==2 and '-A INPUT -j '+g.CHAIN in rules
 f.apply('on')
 code="""import sys,time,socket
with socket.create_connection((sys.argv[1],int(sys.argv[2])),1) as s:
 assert s.recv(5)==b'hello'
 print('open',flush=True);time.sleep(7.5)
 s.settimeout(.7);s.sendall(b'again')
 try:s.recv(5);sys.exit(1)
 except socket.timeout:print('expired')"""
 with sp.Popen([g.DOCKER,'exec','-u','0',cid,'python3','-c',code,gw,str(port)],env=g.ENV,stdout=sp.PIPE,text=True) as p:
  assert g.select.select([p.stdout],[],[],4)[0] and p.stdout.readline().strip()=='open'
  f.close()
  print('wait for automatic expiry after worker disappears',flush=True)
  assert p.wait(timeout=12)==0 and p.stdout.readline().strip()=='expired'
 print('existing connection blocked after expiry',flush=True)
 test('lease expired',0,gw,port,False)
 f=g.Filter(cid,gw,port,0,6);f.apply('on')
 test('recovered',0,gw,port,True)
 f.apply('off');f.close();v6(True);probe_udp(True)
 f=g.Filter(cid,gw,port,0,6);f.apply('hold');v6(False);f.apply('off')
 test('after undo',501,gw,port,True)
 assert g.CHAIN not in inspect()
 print('隔离网络测试通过')
finally:
 if f:f.close()
 d('rm','-f',cid);a.close();b.close();udp.close()

proof.write_text(m.sha(m.B/'manifest.json'))
```
<!-- CA-END -->

### 8 / 8　verify.py　真实环境非破坏性检查

<!-- CA-FILE verify.py e4d048ba069b5755b49df01ce69c296c30854916bddf59ee970d0cedcbbdbf36 -->
```python
"""Read back the live installation. No settings changes. Never runs a Claude client."""
from pathlib import Path
import sys,json,time,http.client,re,subprocess as sp
sys.path.insert(0,str(Path(__file__).resolve().parent))
import manage as m
def audit():
 m.targetok()
 m.local()
 g=m.import_guard(m.TARGET)
 need=m.need
 def ready():
  v=m.fresh(3,{'on'})
  need(not (g.STATE/'paused').exists(),'保护未开启')
  cfg,rs=g.current_env()
  need(len(rs)==1 and g.pending()==rs[0]['Id'],'目标不唯一或已重建')
  return cfg,rs[0]['Id']
 cfg,c=ready()
 matches=[r for r in g.engine('containers/json') if r['HostConfig'].get('NetworkMode')=='container:'+c]
 need(len(matches)==1 and matches[0]['Labels'].get('local.ca.egress')=='1','防护容器未唯一匹配')
 sid=matches[0]['Id']
 def run(*args):return g.dc('exec','-u','claude',c,*args)
 def fw(*args):return g.dc('exec',sid,*args)
 need(fw('readlink','/proc/self/ns/net')==run('readlink','/proc/self/ns/net'),'网络空间不符')
 def ctl(path):
  return g.api(http.client.HTTPConnection('127.0.0.1',29090,timeout=1.2),path,{'Authorization':'Bearer '+cfg['PROXY_CONTROLLER_SECRET']})
 need(ctl('/configs').get('ipv6') is False and ctl('/proxies/PROXY').get('now')=='IPFly-Exit','代理状态不符')
 for tool in ['iptables-nft','ip6tables-nft']:
  for key in (['OUTPUT','INPUT'] if tool.startswith('ip6') else ['OUTPUT']):
   lines=[s for s in fw(tool,'-S',key).splitlines() if s.startswith('-A ')]
   need(lines and lines[0]=='-A '+key+' -j '+g.CHAIN,'首条跳转不符')
  lines=fw(tool,'-S',g.CHAIN).splitlines()
  need(lines and lines[-1]=='-A '+g.CHAIN+' -j DROP','末尾规则不符')
  if tool.startswith('ip6'):need(len([s for s in lines if s.startswith('-A ')])==1,'IPv6 存在额外规则')
 print('命名空间、跳转、出口选项与运行时 IPv6 开关已核对')
 js="""
const net=require('net');
const hit=(host,port)=>new Promise(resolve=>{
 const t=net.connect({host,port}); t.setTimeout(400);
 function done(x){t.destroy();resolve(x)}
 t.on('connect',()=>done('connected'));t.on('error',e=>done(e.code));t.on('timeout',()=>done('timeout'))
});
const s=net.createServer(c=>c.end());
s.on('error',()=>{console.log('no_v6_baseline');process.exitCode=2});
s.listen(0,'::1',async()=>{
 const r=await Promise.all([hit('::1',s.address().port),hit(process.argv[1],7890),hit('127.0.0.1',7890)]);
 console.log(JSON.stringify(r));s.close()
})
"""
 def count(tool):
  return sum(int(x.split()[0]) for x in fw(tool,'-nxvL',g.CHAIN).splitlines() if ' DROP ' in x)
 def snapshot():
  return (fw('iptables-nft','-S',g.CHAIN),count('iptables-nft'),count('ip6tables-nft'))
 gw=g.gateway(c)
 for _ in range(4):
  a=snapshot()
  result=json.loads(run('/usr/local/bin/node','-e',js,gw))
  b=snapshot()
  need(result[0]!='connected' and result[1]!='connected' and result[2]=='connected','发现绕行或本地代理不可达')
  if a[0]==b[0] and b[1]>a[1] and b[2]>a[2]:
   print('普通工作用户直连宿主入口与 IPv6 回环被挡。IPv4 / IPv6 DROP 增量',b[1]-a[1],b[2]-a[2]);break
 else:raise SystemExit('拦截计数证据不足，不能验收')
 if '--https' in sys.argv:
  result=sp.run([g.DOCKER,'exec','-u','claude',c,'/usr/bin/curl','-q','--silent','--head','--noproxy','','--proxy','http://127.0.0.1:7890','--max-time','10','-o','/dev/null','-w','%{http_code}','https://www.apple.com/'],env=g.ENV,text=True,capture_output=True,timeout=13)
  need(result.returncode==0 and re.fullmatch('[23][0-9]{2}',result.stdout),'HTTPS 路径尚未验证')
  print('指定代理 HTTPS 测试通过，不能证明最终出口身份')
 else:print('未做外网 HTTPS 测试')
 need(ready()[1]==c,'容器已变，须重验')
 print('未验证桌面原生直连、浏览器所有请求、服务商远端 IPv6 及长会话。')
if __name__=='__main__':
 try:audit()
 except Exception as e:raise SystemExit('核验中止，不能宣称通过。错误类型 '+type(e).__name__)
```
<!-- CA-END -->

**单文件结束，以上共 8 个源文件。** 若末尾标记或任一代码块缺失，请重新取得完整的 Markdown 原文件。
