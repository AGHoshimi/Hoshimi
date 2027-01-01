# 切回官服

安卓手机请参阅[如何回官服并保留伴侣存档](android.md#更新或回官服). 下述脚本仅适用于 Windows.

先退出游戏, 再执行:

```powershell
Set-Location 'E:\Hoshimi'
.\scripts\switch-client.ps1 -Mode Official -ClientDir 'D:\Games\AetherGazer'
```

看到“已切换: 官服”后, 使用**官方启动器**打开游戏.

**不要删除 `data/client-switch/`.** 其中保存切换备份与两套登录缓存. 切换至本地服时如指定了 `-StateDir`, 切回官服与查询状态时也应传入同一目录.

如不确定当前连接的是哪一端, 可将命令中的 `Official` 改为 `Status` 查询.
