# 更新指南

**安卓手机**不用照着本页操作. 先看[安卓更新步骤](android.md#更新或回官服):

- 先备份存档并停止服务.
- 用同签名的新 APK 覆盖安装伴侣.
- 不要卸载伴侣, 也不要清除它的数据.

旧版还带 QQ 激活的, 也可以直接覆盖安装. 更新后联网启动服务, 会自动完成免费设备注册.

下面只讲 Windows.

## 更新前

1. 退出游戏, 在服务端窗口按 `Ctrl+C` 停服.
2. 备份整个服务端文件夹.

只备份必要内容时, 至少保留 `data/`, `config.json` 和 `runtime/`. 用过自定义存档, 运行文件或切服备份目录的, 把那些实际目录也一起备份. 更多说明见[保存进度与备份](backup.md).

## 替换 Windows 程序

1. 从 [GitHub Releases](https://github.com/AGHoshimi/Hoshimi/releases) 下载 `Hoshimi-windows-amd64-v[版本号].zip`.
2. 先看一眼发布说明, 确认是否还要更新游戏客户端.
3. 把新版解压到另一个文件夹.
4. 将 `hoshimi.exe`, 随包 DLL, `scripts/` 和说明文件复制到原目录, 覆盖同名文件.

**保留原来的 `data/`, `runtime/` 和 `config.json`.** 不要用 `config.example.json` 覆盖自己的配置.

只更新服务端时, 通常不需要重新运行 `prepare`. 如果游戏客户端也更新了, 或发布说明要求重新准备, 按[官方客户端更新后](troubleshooting.md#官方客户端更新后)处理.

## 检查是否更新成功

在服务端目录打开 PowerShell 7:

```powershell
.\hoshimi.exe version
.\hoshimi.exe
```

看到版本号正确, 服务能启动后, 用原来的账号进游戏, 核对角色, 货币和进度.

## 想回退

1. 退出游戏并停服.
2. 保留更新后的文件夹, 以免还要排查问题.
3. 用更新前的完整备份恢复.

恢复后的进度以备份时为准.
