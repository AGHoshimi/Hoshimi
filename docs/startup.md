# Windows 日常启动

已经完成第一次准备后, 以后开服只需要启动 Hoshimi.

1. 打开 PowerShell 7.
2. 进入服务端目录, 比如:

   ```powershell
   Set-Location 'E:\Hoshimi'
   ```

3. 启动:

   ```powershell
   .\hoshimi.exe
   ```

看到 `Hoshimi 服务已启动` 后, 游戏会自动打开. 旧版本没有自动拉起时, 手动双击游戏目录里的 `AetherGazer.exe`.

游玩期间保持服务端窗口开着.

## 停止服务

在服务端窗口按 `Ctrl+C`. 这是正常停服, 不会强杀游戏.

## 常用命令

- **只开服, 不自动打开游戏**:

  ```powershell
  .\hoshimi.exe --no-client
  ```

  想长期关闭自动拉起, 可以在 `config.json` 里改 `auto_launch_client`. 其他设置见[进阶设置](advanced.md#修改端口或文件位置).

- **查看版本**:

  ```powershell
  .\hoshimi.exe version
  ```
