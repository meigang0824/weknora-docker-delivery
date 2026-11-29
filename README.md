# WeKnora Docker 安装包

这是约 3.1 GB 的独立安装包。两个分卷合并后得到原始 ZIP。

## Windows 首次启动补丁

如果你已经解压安装包，下载 [修正版 manage.ps1](https://github.com/meigang0824/weknora-docker-delivery/releases/download/docker-amd64-20261122/manage.ps1) 并覆盖解压目录里的 `scripts\manage.ps1`，再双击 `启动.cmd`。这个修正解决 Windows PowerShell 5.1 在首次缺少镜像或数据卷时提前退出的问题。已经下载的 ZIP 和镜像可以照常使用。

## 手动下载和安装

1. 从本仓库的 Release 下载 `weknora-docker-empty-amd64-20261122.zip.001` 和 `weknora-docker-empty-amd64-20261122.zip.002`，放在同一目录。
2. 在该目录打开 PowerShell，按顺序合并并检查 SHA-256。

   ```powershell
   cmd.exe /c 'copy /b weknora-docker-empty-amd64-20261122.zip.001+weknora-docker-empty-amd64-20261122.zip.002 weknora-docker-empty-amd64-20261122.zip'
   Get-FileHash .\weknora-docker-empty-amd64-20261122.zip -Algorithm SHA256
   ```

   合并后的 SHA-256 应为 `939894790dd74dc5f3edb2674e035837edf4623750c47a19c3da3c3379090216`，文件大小为 3,126,277,871 字节。Linux 和 macOS 可运行 `cat weknora-docker-empty-amd64-20261122.zip.001 weknora-docker-empty-amd64-20261122.zip.002 > weknora-docker-empty-amd64-20261122.zip` 合并。
3. 校验通过后完整解压。在 Windows 上应用上面的首次启动补丁，打开 Docker Desktop，再双击包里的 `启动.cmd`。启动成功后，在同一台机器上打开 `http://localhost:18084`。

安装包包含六个 Linux AMD64 镜像。新安装从空白知识库开始，须自行注册和配置模型。在远程 Windows 部署时，下载、解压和启动都在远程桌面内完成。

## 给 WorkBuddy 的提示词

在 SessionDesktop 远程 Windows 的 WorkBuddy 桌面客户端里新建任务，复制下面整段。已经下载或解压过的文件可以继续用。

```text
请在当前 SessionDesktop 远程 Windows 上直接执行以下操作，完成 WeKnora 安装并验证能打开网页。

1. 优先使用现有目录 C:\WeKnora-Setup\WeKnora-Docker。检查里面是否已有 启动.cmd、compose.yaml、scripts\manage.ps1 和 images.tar.gz（3,035,822,007 字节）。如果这些文件齐全，直接到第 3 步，不要重复下载或解压。
2. 如果还没解压，优先复用已有 ZIP。没有完整 ZIP 时，再从下面的 GitHub Release 的 Assets 下载 .zip.001 和 .zip.002。保留下载了一部分的文件，网络中断可用 curl.exe -fL -C - 续传。把分卷放在同一目录，通过 CMD 的 copy /b 按 .001、.002 顺序合并。用 Get-FileHash 校验合并后的 ZIP，确认 SHA-256 是下面的值，才用 tar.exe -xf 完整解压到有足够空间的目录。完成后切换到实际的 WeKnora-Docker 目录。
   Release：https://github.com/meigang0824/weknora-docker-delivery/releases/tag/docker-amd64-20261122
   原 ZIP SHA-256：939894790dd74dc5f3edb2674e035837edf4623750c47a19c3da3c3379090216
3. 应用 Windows 首次启动补丁。先把以下 URL 下载到 scripts\manage.ps1.new，确认下载成功并用 Get-FileHash 检查 SHA-256，再用它覆盖 scripts\manage.ps1。如果现有脚本已经匹配该 SHA-256，直接复用。
   补丁 URL：https://github.com/meigang0824/weknora-docker-delivery/releases/download/docker-amd64-20261122/manage.ps1
   补丁 SHA-256：24fa706a29892b732ea1d431066e2b22937430cc27d6fd9a32ae4009b1119bd9
4. 确认 Docker Desktop 已运行。用 docker info --format '{{.OSType}}/{{.Architecture}}' 确认引擎能运行 Linux AMD64 镜像，再执行 docker compose version。若之前已手动开始导入镜像，等那次导入结束。进入 WeKnora-Docker 目录后运行下面的命令。这与双击 启动.cmd 要执行的启动流程相同，首次导入可能需要几分钟，等待命令结束。
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File ".\scripts\manage.ps1" start
5. 启动命令成功后，执行 docker compose ps，确认 app、docreader、frontend、neo4j、postgres、redis 都在运行。用 PowerShell 的 Invoke-RestMethod 请求 http://localhost:18084/api/v1/auth/config，确认 success 为 true，并打开 http://localhost:18084。报告网页地址、安装目录和容器状态。
6. 如果失败，停在出错的步骤，给我实际执行的命令和报错。保留已有的 .env、数据库卷、容器和镜像。只在目标安装目录操作，账号注册和模型配置由我完成。
```
