# 连接朋友的服务器

玩家无需自行开服, 准备同版本客户端, PowerShell 7, Hoshimi 的 `scripts/` 文件夹, 以及 [GOST v3 Windows 版](https://github.com/go-gost/gost/releases) 即可.

## 1. 切换客户端

退出游戏并停止本机服务端, 然后执行下述命令, 其中游戏路径应替换为实际目录:

```powershell
.\scripts\switch-client.ps1 -Mode Local -ClientDir 'D:\Games\AetherGazer'
```

## 2. 开启连接

将第一行改为朋友提供的服务器地址, 第二行改为本机 GOST 路径:

```powershell
$serverAddress = '203.0.113.10'
& 'D:\Tools\gost.exe' -L "tcp://127.0.0.1:8080/${serverAddress}:8080" `
    -L "tcp://127.0.0.1:5001/${serverAddress}:5001" `
    -L "udp://127.0.0.1:5001/${serverAddress}:5001"
```

保持该窗口开启. 手动打开 `AetherGazer.exe`, 使用私服账号登录. 不同玩家应使用不同账号名, 进度保存在朋友的服务器上.

结束时退出游戏, 并在 GOST 窗口按 `Ctrl+C`. 返回官服时, 按[切回官服](switch-official.md)操作.

## 服主：部署到公网

1. 在 Windows 64 位服务器上准备同版本客户端, 并完成[首次使用](quickstart.md)中的准备步骤.
2. 在防火墙与云安全组中放行 **TCP 8080, TCP 5001, UDP 5001**; 家用网络还需设置端口转发.
3. 使用 `.\hoshimi.exe --no-client` 仅启动服务端, 并将服务器地址提供给玩家.

如使用自定义端口, 服主应向玩家说明实际 HTTP 端口, 游戏端口与外部映射端口. GOST 命令中的本机端口应分别填写服主的 HTTP 与游戏端口, 远端端口填写外部映射端口; 切换脚本应追加 `-LocalPort` 并填写 HTTP 端口.

登录连接未加密, 建议双方使用同一 VPN, 并仅向 VPN 网段开放端口. 如可进入大厅但战斗无法继续, 应优先检查 **UDP 游戏端口**的转发与放行情况.
