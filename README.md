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

在远程 Windows 的 WorkBuddy 桌面客户端里新建任务，复制下面整段。

```text
请直接在这台远程 Windows 上下载并解压 WeKnora 安装包。

下载页：
https://github.com/meigang0824/weknora-docker-delivery/releases/tag/docker-amd64-20261122

1. 在有足够空间的磁盘上新建 WeKnora-Setup 文件夹。
2. 从页面的 Assets 下载 .zip.001 和 .zip.002 两个分卷，放到同一文件夹。网络中断时尝试续传。
3. 用 Windows 的 copy /b 按 .001、.002 的顺序合并成 weknora-docker-empty-amd64-20261122.zip。
4. 用 Get-FileHash 校验合并后的 ZIP。SHA-256 必须是：
   939894790dd74dc5f3edb2674e035837edf4623750c47a19c3da3c3379090216
5. 校验通过后，用 Windows 自带的 tar.exe 完整解压。确认 WeKnora-Docker 目录里有 启动.cmd、compose.yaml 和 images.tar.gz。
6. 从 https://github.com/meigang0824/weknora-docker-delivery/releases/download/docker-amd64-20261122/manage.ps1 下载修正版 manage.ps1，覆盖解压目录下的 WeKnora-Docker\scripts\manage.ps1。
7. 完成后告诉我“启动.cmd”的完整路径，我会自己启动。
```
