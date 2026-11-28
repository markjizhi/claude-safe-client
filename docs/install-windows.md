# Claude 安全助手 Windows x64 安装与使用指南

这份教程从安装 Docker 开始，带你完成小工具安装、授权、代理配置和首次登录。开始前，准备好自己的授权码和已有的静态 SOCKS5 代理。

## 第 1 步 安装 Docker Desktop

在 Windows 设置的「系统信息」里，确认「系统类型」显示 x64 处理器。下载安装 Docker Desktop for Windows x86_64，按提示完成安装。使用默认的 WSL 2 后端时，如果系统要求启用或更新 WSL，按 Docker 官方说明处理。

[Docker Desktop 官方 Windows 安装说明](https://docs.docker.com/desktop/setup/install/windows-install/)

![Docker Desktop 安装向导里的 WSL 2 选项](images/windows-v0.5.11/01-docker-wsl.png)

安装后打开 Docker Desktop，等它启动。已经装过的群友可以直接打开。在 PowerShell 运行下面两条命令。第一条返回 linux，第二条显示 Compose 版本，就可以继续。

```powershell
docker info --format '{{.OSType}}'
docker compose version
```

## 第 2 步 下载 Claude 安全助手

下载 Windows x64 的 v0.5.11 MSI 安装包。

[https://github.com/markjizhi/claude-safe-client/releases/download/v0.5.11/ClaudeSafeClient-0.5.11-x64.msi](https://github.com/markjizhi/claude-safe-client/releases/download/v0.5.11/ClaudeSafeClient-0.5.11-x64.msi)

## 第 3 步 安装并打开助手

双击下载的 ClaudeSafeClient-0.5.11-x64.msi，先点 Next。到安装目录这一步，沿用默认位置，再点 Next。接着点 Install，安装完成后点 Finish。

![Windows MSI 安装向导。从左上、右上、左下到右下依次操作。](images/windows-v0.5.11/02-msi-wizard.png)

在安装向导的最后一页，如果要马上打开助手，先勾选 Run Claude Safe Client，再点 Finish。也可以从 Windows「开始」菜单打开「Claude 安全助手」。

如果系统弹出管理员或安全提示，请先核对安装包来源和弹窗里的程序名称，再由本人确认。之前装过旧版的朋友，可以先退出旧版，再按安装向导的提示继续。

## 第 4 步 完成授权并检查网络

在「授权访问」页面填写自己的姓名、手机号和授权码，点「校验授权」。野路子 AI 内部群的群友可以私信我领一个授权码，激活后绑定一台电脑。

![授权访问页面](images/windows-v0.5.11/03-authorization.png)

### 检查本机代理

校验通过后，助手会进入「网络环境检测」。「本机代理」指这台电脑平时使用的代理。如果显示「未配置」或「未连通」，打开你平时用的代理软件和系统代理，再回到助手查看。

「静态代理」指你已有的静态 IP 对应的 SOCKS5 代理。本机代理已连通、静态代理仍未配置时，保持助手打开，继续下一步。

![本机代理已连通后，继续配置静态代理](images/windows-v0.5.11/04-network-detection.png)

## 第 5 步 安装 Skill 并配置静态代理

我在网上看到一个人做的SKill，可以用来配置这个小工具，关于配置静态IP的skill，按照下面这个步骤来使用，这个Skill虽然不是我做的。但是我已经实测过，是OK的。群友们放心使用。这个skill其实只需要做两步。第一步是安装。第二步是把你在静态IP上买到的代理地址。端口号用户名和密码。发给你的Codex。

### 第 1 小步 安装 Skill

在这台 Windows 电脑上打开 Codex，保持 Claude 安全助手运行。在 Codex 新建一个聊天，复制并发送下面两行。

```text
$skill-installer 请帮我安装这个 Codex Skill
https://github.com/woshishuiwozaina/configure-claude-static-proxy/tree/main/configure-claude-static-proxy
```

### 第 2 小步 执行 Skill，再发自己的代理信息

装好后，在同一个聊天里输入 `/skills`，选择「配置 Claude 静态代理」。找不到时，可以输入 `$`，搜索 `configure-claude-static-proxy`。

**发截图。** 在服务商页面截取同一条 SOCKS5 记录，让代理主机、端口号、账号和密码看得清楚。把截图附在自己的 Codex 聊天，再发送下面这句话。

```text
请用截图里的代理主机、端口号、账号和密码，帮我配置到 Claude 安全助手。提交后告诉我结果。
```

**发文字。** 也可以把这四项填好，直接发给自己的 Codex。

```text
请把这条静态 SOCKS5 代理配置到 Claude 安全助手。
代理主机  【填写】
端口号    【填写】
账号      【填写】
密码      【填写】
```

如果 Codex 明确提示从剪贴板读取完整 SOCKS5 地址，按它的提示复制后回复「已复制」。得到「静态代理配置已提交」的提示后，回到助手。

## 第 6 步 启动运行环境并登录 Claude

进入功能页后，左上角如果显示「启动运行环境」，点它并等待启动完成。刚进功能页时，即使已经显示「SOCKS5 · 已连接」，运行环境也可能还在等待启动。

![Windows 功能页的「启动运行环境」按钮](images/windows-v0.5.11/05-start-runtime.png)

等待「代理与出口」显示「SOCKS5 · 已连接」和「网络全部正常」。看到这两项，再打开 Claude。

![运行环境就绪后，显示「网络全部正常」](images/windows-v0.5.11/06-network-ready.png)

> [!IMPORTANT]
> **以后使用 Claude，必须从「Claude 安全助手」打开。** 终端点「Claude Code」，网页点「Google Chrome」或「Microsoft Edge」，桌面版点「Claude 客户端」。

### 首次登录和邮箱验证

可以先从助手打开 Chrome 或 Edge，登录 Claude 网页版。从助手打开「Claude 客户端」或「Claude Code」后，按提示输入邮箱。弹出网页授权时，把授权页地址复制到助手打开的浏览器里继续。

收到登录邮件后，**右键点击邮件里的登录或验证按钮，选择「复制链接地址」。** 把链接粘贴到助手打开的浏览器地址栏。如果邮件给的是数字验证码，把数字填回这个浏览器里的授权页。

### 遇到问题时

如果助手还有红色提示，先确认卡在 Docker、本机代理、静态代理还是运行环境。把相应报错截图发给 Codex 排查，发送前遮住授权码、手机号、代理信息和设备码。需要重置本机环境时，先确认你正在解决的问题和重置的影响，之后可能需要重新配置代理。
