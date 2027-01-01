# 没有陪伴服账号也能玩

本页适用于以下情况: 没有陪伴服账号, 或无法进入官服下载资源, 但电脑上已经安装 Windows 64 位官方客户端.

需要准备:

- Windows 64 位官方客户端.
- [Hoshimi 发布包](https://github.com/AGHoshimi/Hoshimi/releases)中的 `Hoshimi-windows-amd64-v[版本号].zip`.
- PowerShell 7.
- 网络连接和足够的存储空间. 按需下载需要若干 GB, 全量下载需要几十 GB.

> **路径不要包含中文.** 路径中包含空格时, 在 PowerShell 中使用单引号包围路径.

## 1. 放好资源清单

先退出游戏, 官方启动器和服务端.

1. 打开项目中的 [AssetHash_Info.bytes](https://github.com/AGHoshimi/Hoshimi/blob/main/AssetHash_Info.bytes), 点击页面上的 **Download raw file** 下载原文件.
2. 确认文件名为 `AssetHash_Info.bytes`. 不要保存为网页, 也不要多出 `.txt` 后缀.
3. 先备份游戏目录中的同名文件, 再将新文件放置到:

   ```text
   <客户端目录>\AetherGazer_Data\StreamingAssets\Windows\AssetHash_Info.bytes
   ```

当前清单对应应用版本 **307**, 资源版本 **332 (v5.3.6)**. 客户端应使用相同版本, 不要手动修改清单中的版本号.

## 2. 补齐资源

将 Hoshimi 压缩包解压到独立目录, 打开 PowerShell 7, 进入该目录.

按需下载:

```powershell
Set-Location 'E:\Hoshimi'
.\hoshimi.exe prepare --download-missing --client-dir 'D:\Games\AetherGazer'
```

如需一次下载全部语音, 模型和活动视频:

```powershell
.\hoshimi.exe prepare --download-missing --all --client-dir 'D:\Games\AetherGazer'
```

看到 **“准备完成”**, 并且目录中出现 `runtime/` 和 `config.json`, 即表示准备完成.

下载中断时, 重新运行同一命令即可继续下载.

## 3. 切到本地服

保持游戏关闭, 在 PowerShell 7 中执行:

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

看到 **“已切换: 本地服”** 后再启动服务端. 如提示权限不足, 使用管理员身份重新打开 PowerShell 7.

## 4. 启动并登录

```powershell
.\hoshimi.exe
```

看到 `Hoshimi 服务已启动` 后, 游戏会自动打开. 未自动打开时, 手动双击 `AetherGazer.exe`.

登录时选择 **密码登录**. Windows 版在“手机号”栏填写自行设置的本地账号名, 首次输入密码时会自动创建账号并绑定. 此处无需官服账号.

首次进入尚未下载的场景, 模型或语音时, 游戏可能出现黑屏或停留在进度条. 保持服务端窗口开启, 等待资源下载完成.
