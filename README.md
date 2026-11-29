# WeKnora Docker 安装包

这是约 3.1 GB 的独立安装包。两个分卷合并后得到原始 ZIP。

1. 从本仓库的 Release 下载 `weknora-docker-empty-amd64-20261122.zip.001` 和 `weknora-docker-empty-amd64-20261122.zip.002`，放在同一目录。
2. 在该目录打开 PowerShell，按顺序合并并检查 SHA-256。

   ```powershell
   cmd.exe /c 'copy /b weknora-docker-empty-amd64-20261122.zip.001+weknora-docker-empty-amd64-20261122.zip.002 weknora-docker-empty-amd64-20261122.zip'
   Get-FileHash .\weknora-docker-empty-amd64-20261122.zip -Algorithm SHA256
   ```

   合并后的 SHA-256 应为 `939894790dd74dc5f3edb2674e035837edf4623750c47a19c3da3c3379090216`，文件大小为 3,126,277,871 字节。Linux 和 macOS 可运行 `cat weknora-docker-empty-amd64-20261122.zip.001 weknora-docker-empty-amd64-20261122.zip.002 > weknora-docker-empty-amd64-20261122.zip` 合并。
3. 校验通过后完整解压。在 Windows 上打开 Docker Desktop，再双击包里的 `启动.cmd`。启动成功后，在同一台机器上打开 `http://localhost:18084`。

安装包包含六个 Linux AMD64 镜像。新安装从空白知识库开始，须自行注册和配置模型。在远程 Windows 部署时，下载、解压和启动都在远程桌面内完成。
