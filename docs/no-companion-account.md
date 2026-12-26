# 没有陪伴服账号也能玩

这页适合这种情况: 没有陪伴服账号, 或进不了官服下载资源, 但电脑上已经装了 Windows 64 位官方客户端.

你需要准备:

- Windows 64 位官方客户端.
- [Hoshimi 发布包](https://github.com/AGHoshimi/Hoshimi/releases) 里的 `Hoshimi-windows-amd64-v[版本号].zip`.
- PowerShell 7.
- 网络连接和足够空间. 按需下载要占若干 GB, 全量下载要几十 GB.

> **路径不要带中文.** 路径里有空格时, 在 PowerShell 里用单引号包起来.

## 1. 放好资源清单

先退出游戏, 官方启动器和服务端.

1. 打开项目里的 [AssetHash_Info.bytes](https://github.com/AGHoshimi/Hoshimi/blob/main/AssetHash_Info.bytes), 点页面上的 **Download raw file** 下载原文件.
2. 确认文件名是 `AssetHash_Info.bytes`. 别存成网页, 也别多出 `.txt`.
3. 先备份游戏目录里的同名文件, 再把新文件放到:

   ```text
   <客户端目录>\AetherGazer_Data\StreamingAssets\Windows\AssetHash_Info.bytes
   ```

当前清单对应应用版本 **307**, 资源版本 **332（v5.3.6）**. 请搭配同版本客户端, 不要手动改清单里的版本号.

## 2. 补齐资源

把 Hoshimi 压缩包解压到独立目录, 打开 PowerShell 7, 进入该目录.

平时按需下载:

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

想一次下完所有语音, 模型和活动视频:

```powershell
.\hoshimi.exe prepare --download-missing --all --client-dir 'D:\Games\AetherGazer'
```

看到 **“准备完成”**, 并且目录里出现 `runtime/` 和 `config.json`, 就完成了.

下载中断时, 重新运行同一条命令, 会接着下.

## 3. 切到本地服

游戏保持关闭, 在 PowerShell 7 里执行:

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

看到 **“已切换: 本地服”** 再启动服务端. 提示权限不足时, 用管理员身份重新打开 PowerShell 7.

## 4. 启动并登录

```powershell
.\hoshimi.exe
```

看到 `Hoshimi 服务已启动` 后, 游戏会自动打开. 没有自动打开时, 手动双击 `AetherGazer.exe`.

登录时选 **密码登录**. Windows 版在“手机号”栏填自己起的本地账号名, 第一次输入密码就会自动创建账号并绑定. 这里不需要官服账号.

首次进入没下载过的场景, 模型或语音时, 游戏可能黑屏或停在进度条. 保持服务端窗口开着, 等资源下载完.
