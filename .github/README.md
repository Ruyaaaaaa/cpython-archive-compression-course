# CPython 源码归档的压缩与投递优化

## 运行全部实验

在 x86-64 Linux 或 WSL2 Ubuntu 中解压本包，进入能看到 `scripts/` 的目录。实验需要 Python 3.10 或以上、4 个可用的逻辑 CPU、可用的本机回环网络，以及 Linux 工作盘上至少 300 MiB 可用空间。正式计时使用 Linux 文件系统，Windows 上的资料可以直接在 WSL 中读取。

首次安装 Ubuntu 依赖：

```bash
sudo apt update
sudo apt install python3 gzip pigz util-linux coreutils
```

顺序运行全部测量：

```bash
python3 scripts/run_all.py --output reproduced
```

