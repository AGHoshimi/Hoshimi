# Windows 日常启动

完成首次准备后, 日常使用仅需启动 Hoshimi.

1. 打开 PowerShell 7.
2. 进入服务端目录, 例如:

   ```powershell
   Set-Location 'E:\Hoshimi'
   ```

3. 启动:

   ```powershell
   .\hoshimi.exe
   ```

启动时会先准备游戏脚本, 显示 `阶段=准备脚本补丁` 时请等待. 看到 `Hoshimi 服务已启动` 后, 游戏将自动打开. 如旧版本未自动启动游戏, 可在游戏目录中手动双击 `AetherGazer.exe`.

游玩期间应保持服务端窗口开启.

## 停止服务

在服务端窗口按 `Ctrl+C`. 此为正常停服, 不会强制结束游戏.

## 常用命令

- 仅启动服务端, 不自动打开游戏:

  ```powershell
  .\hoshimi.exe --no-client
  ```

  如需长期关闭自动启动, 可在 `config.json` 中修改 `auto_launch_client`. 其他设置见[进阶设置](advanced.md#修改端口或文件位置).

- 查看版本:

  ```powershell
  .\hoshimi.exe version
  ```
