# CPython 源码备份压缩与交付实验

蔡景殊 · 51290713104

报告《归档压缩性能优化案例研究》比较压缩软件、压缩等级和可用 CPU，并测量一个备份从开始压缩到本机接收端确认的总耗时。

## 一次运行全部实验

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

完成后，`reproduced/` 中是新机器上的结果。再次运行时换一个空目录。已有独立安装的 pigz 时，可设置 `PIGZ_BIN` 为它的完整路径。带宽实验的接收端由脚本自行启动，只使用本机 IPv4 回环网络。正式计时请单独运行。

## 分项复现

| 测量 | 命令 | 随包实测记录 |
| --- | --- | --- |
| 基线、复制对照和两项优化的贡献 | `python3 scripts/benchmark.py --output run-base` | `results/` |
| 两种输入、两种压缩等级及 1/2/4 个逻辑 CPU | `python3 scripts/scaling.py --output run-scaling` | `results/scaling/` |
| 限速条件下压缩并交付归档 | `python3 scripts/transfer_bench.py --output run-transfer` | `results/transfer/` |

每组记录包含机器配置、逐次测量及统计汇总。基线场景的 `transfer_model.json` 从耗时与输出字节推算顺序传输的临界带宽。`results/transfer/` 保存从开始压缩到通过本机套接字发送并收到确认的计时。一键运行会用本机新测的基线预测后续传输结果。单独运行传输实验默认检验随包模型，也可用 `--model 文件路径` 指定另一份基线模型。数据来源与校验摘要见 [data/SOURCE.md](data/SOURCE.md)。

