# 切回官服

**安卓手机**请看[如何回官服并保留伴侣存档](android.md#更新或回官服). 以下脚本只适用于 Windows.

先退出游戏, 再执行：

```powershell
Set-Location 'E:\Hoshimi'
.\scripts\switch-client.ps1 -Mode Official -ClientDir 'D:\Games\AetherGazer'
```

看到“已切换：官服”后, 用**官方启动器**打开游戏.

**保留 `data/client-switch/`.** 这里保存切换备份和两套登录缓存. 切到本地服时指定了 `-StateDir` 的, 切回官服和查询状态时也要传入同一个目录.

忘了当前连哪边？把命令中的 `Official` 改成 `Status`.
