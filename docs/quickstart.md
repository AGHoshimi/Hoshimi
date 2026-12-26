# Windows 首次使用

在手机上玩? 先看[安卓安装与使用](android.md#第一次安装).

Windows 版分四步: 准备运行文件, 切到本地服, 启动服务, 登录游戏. 第一次大约 5 到 10 分钟.

**开始前确认**

- 已经用 PowerShell 7 (`pwsh`).
- 所有路径都带英文, 不要放中文目录.
- 官方 Windows 64 位客户端已经装好.

## 下载并解压

1. 打开 [GitHub Releases](https://github.com/AGHoshimi/Hoshimi/releases), 下载 `Hoshimi-windows-amd64-v[版本号].zip`.
2. 解压到不含中文的目录, 比如 `E:\Hoshimi`.
3. 解压后能看到 `hoshimi.exe` 和 `scripts/` 文件夹.

## 准备运行文件

先关掉游戏和官方启动器, 保持网络连接. 在 PowerShell 7 里执行:

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

看到 **“准备完成”**, 并且目录里出现 `runtime/` 和 `config.json`, 就可以下一步.

- 想把所有语音和剧情视频一起下齐, 追加 `--all`. 这会占几十 GB.
- 下载中断了, 重新运行同一条命令, 会继续补.
- 资源已经齐全, 只是离线重做配置, 去掉 `--download-missing`.
- 没有陪伴服账号, 或游戏里缺资源, 先看[无陪伴服账号游玩](no-companion-account.md).

## 切到本地服

游戏保持关闭. 在 PowerShell 7 里执行:

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

看到 **“已切换: 本地服”** 再继续.

- 第一次切换会在 `data/client-switch/` 保存官服还原备份. 别删它.
- 提示权限不足时, 用管理员身份打开 PowerShell 7, 再运行一次.
- 提示系统代理开启时, 先关掉代理或 VPN 再试.

## 启动并登录

在服务端目录执行:

```powershell
.\hoshimi.exe
```

1. 第一次启动会问是否开启统计. 直接回车是关闭, 输入 `y` 才开启.
2. 看到 **“Hoshimi 服务已启动”** 后, 游戏会自动打开. 旧版本没自动打开时, 手动双击游戏目录里的 `AetherGazer.exe`.
3. 登录方式选 **密码登录**.
4. 在“手机号”栏填 **本地账号名**, 不是手机号. Windows 版这里按账号名登录.
5. 输入密码:
   - 新账号第一次输入密码时, 会自动创建账号并记住密码.
   - 老账号填原来的密码.
   - 想直接体验满配, 可以用账号名 `Developer`, 第一次登录时设置密码.

> 电脑和安卓的账号规则不一样. 电脑用账号名, 安卓用数字 UID. 不要拿安卓 UID 当电脑账号名.

新普通账号初始货币是 0. 想调角色, 货币和邮件, 看 [GM 指令](gm.md).

## 玩完怎么停

在服务端窗口按 `Ctrl+C`. 这是正常停服, 不会强行关掉游戏.
