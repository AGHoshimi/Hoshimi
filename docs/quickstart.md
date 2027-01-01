# Windows 首次使用

在手机上游玩时, 先查看[安卓安装与使用](android.md#第一次安装).

Windows 版共四个步骤: 准备运行文件, 切到本地服, 启动服务, 登录游戏. 首次操作大约需要 5 到 10 分钟.

开始前请确认:

- 使用 PowerShell 7 (`pwsh`).
- 所有路径均为英文, 不要使用中文目录.
- 官方 Windows 64 位客户端已经安装完成.

## 下载并解压

1. 打开 [GitHub Releases](https://github.com/AGHoshimi/Hoshimi/releases), 下载 `Hoshimi-windows-amd64-v[版本号].zip`.
2. 解压到不含中文的目录, 例如 `E:\Hoshimi`.
3. 解压后应能看到 `hoshimi.exe` 和 `scripts/` 文件夹.

## 准备运行文件

先关闭游戏和官方启动器, 保持网络连接. 在 PowerShell 7 中执行:

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

看到 **“准备完成”**, 并且目录中出现 `runtime/` 和 `config.json`, 即可进入下一步.

- 如需同时下载全部语音和剧情视频, 追加 `--all`. 这将占用几十 GB.
- 下载中断时, 重新运行同一命令即可继续补齐.
- 资源已经齐全, 仅需离线重新生成配置时, 去掉 `--download-missing`.
- 没有陪伴服账号, 或游戏内缺少资源时, 先查看[无陪伴服账号游玩](no-companion-account.md).

## 切到本地服

保持游戏关闭, 在 PowerShell 7 中执行:

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

看到 **“已切换: 本地服”** 后再继续.

- 首次切换会在 `data/client-switch/` 保存官服还原备份, 不要删除.
- 提示权限不足时, 使用管理员身份打开 PowerShell 7, 然后重新运行.
- 提示系统代理开启时, 先关闭代理或 VPN, 然后再试.

## 启动并登录

在服务端目录执行:

```powershell
.\hoshimi.exe
```

1. 首次启动会询问是否开启统计. 直接回车为关闭, 输入 `y` 才开启.
2. 看到 **“Hoshimi 服务已启动”** 后, 游戏会自动打开. 旧版本未自动打开时, 手动双击游戏目录中的 `AetherGazer.exe`.
3. 登录方式选择 **密码登录**.
4. 在“手机号”栏填写 **本地账号名**, 不是手机号. Windows 版按账号名登录.
5. 输入密码:
   - 新账号首次输入密码时, 会自动创建账号并记住密码.
   - 已有账号填写原密码.
   - 如需直接体验满配, 可以使用账号名 `Developer`, 首次登录时设置密码.

> 电脑和安卓的账号规则不同. 电脑使用账号名, 安卓使用数字 UID. 不要将安卓 UID 用作电脑账号名.

新普通账号的初始货币为 0. 如需调整角色, 货币和邮件, 见 [GM 指令](gm.md).

## 玩完怎么停

在服务端窗口按 `Ctrl+C`. 这是正常停服, 不会强行关闭游戏.
