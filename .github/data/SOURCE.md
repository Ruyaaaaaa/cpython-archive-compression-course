# 实验输入

数据来自 Python Software Foundation 于 2024 年 10 月 1 日发布的 CPython 3.12.7 源码归档。首次测量从官方 TGZ 文件展开 tar；随包复现使用同一发布的 XZ 文件，以减小附件体积。分别展开两种封装后，两份 tar 的长度和 SHA-256 完全相同。基线压缩和投递从原始 tar 开始，线程扩展实验另将 XZ 文件自身作为已压缩输入；下载和首次展开属于准备阶段。[官方发布页](https://www.python.org/downloads/release/python-3127/) · [随包复现的 XZ 文件](https://www.python.org/ftp/python/3.12.7/Python-3.12.7.tar.xz) · [首次测量的 TGZ 文件](https://www.python.org/ftp/python/3.12.7/Python-3.12.7.tgz)

| 对象 | 字节数 | SHA-256 |
| --- | ---: | --- |
| 随包复现的 `Python-3.12.7.tar.xz` | 20,444,032 | `24887b92e2afd4a2ac602419ad4b596372f67ac9b077190f459aba390faf5550` |
| 首次测量的 `Python-3.12.7.tgz` | 27,016,272 | `73ac8fe780227bf371add8373c3079f42a0dc62deff8d612cd15a618082ab623` |
| 两种封装展开后的 tar | 104,734,720 | `9778a3a9df2e85f48e434f08fc2baa9c59aaeded15c3ef500e76538f20b9071c` |

已逐个读取 tar 成员。共 4,521 个普通文件和 350 个目录，普通文件内容合计 101,039,110 字节。其中有 2,020 个 Python 文件、366 个 C 文件、492 个头文件和 502 个 reStructuredText 文件。tar 的总长度还包含头部、对齐填充和结尾记录。

两个下载包的 MD5 均与发布页一致。XZ 为 `c6c933c1a0db52597cb45a7910490f93`，TGZ 为 `5d0c0e4c6a022a87165a9addcd869109`。表中的 SHA-256 均为本地实测。原包内的 `Python-3.12.7/LICENSE` 及随附第三方许可文件完整保留。
