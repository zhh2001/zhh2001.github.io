---
title: iPerf 网络吞吐测试与结果解读
description: 在 P4Net 的双主机 BMv2 拓扑中用 iperf 2 和 iperf 3 测试 TCP、UDP 流量，比较版本与参数差异，解读吞吐量、UDP 丢包和抖动。
outline: [2, 3]
---

# iPerf 网络吞吐测试 {#iperf}

先用 P4Net 启动两台主机和一台 BMv2 交换机，再用 iperf 生成 TCP、UDP 流量，观察端到端吞吐量、UDP 丢包和抖动。报告统计的是 socket 层的数据传输。解读链路利用率时，还需计入 IP、TCP/UDP 和链路层头部等开销。

## iperf 2 与 iperf 3

两者独立开发，测试协议不兼容。客户端和服务端需要使用同一系列工具。

| 项目         | iperf 2.1.9（Linux）                                     | iperf 3.16                        |
| ------------ | -------------------------------------------------------- | --------------------------------- |
| 默认端口     | `5001`                                                   | `5201`                            |
| 反向测试     | `-R` 或 `--reverse`                                      | `-R`                              |
| 同时双向     | `--full-duplex`，同一 socket 收发。`-d` 使用额外反向连接 | `--bidir`，两个方向分别使用数据流 |
| 顺序双向     | `-r`                                                     | 分别运行普通测试和 `-R` 测试      |
| `-P n`       | 客户端并行流数。服务端含义见后文                         | 客户端并行流数                    |
| 结构化输出   | `-y C` 输出 CSV                                          | `-J` 输出 JSON                    |
| TCP 拥塞算法 | `-Z algo`                                                | `-C algo`                         |
| IPv6         | `-V`                                                     | `-6`，`-V` 表示详细输出           |
| `-Z`         | 选择 TCP 拥塞算法                                        | 使用零拷贝发送                    |
| 线程模型     | 本文使用的构建支持 POSIX 线程                            | 从 3.16 起每条测试流使用独立线程  |

iperf 3.16 之前采用单线程处理测试流，3.16 起每条测试流使用独立线程。这个变化记录在 [3.16 发布说明](https://github.com/esnet/iperf/blob/f9481e1cd35159929458513692e4a8f9fdd1bd6f/RELNOTES.md#iperf-316-2023-11-30)中。iperf 3 的 `-d` 用于调试输出。

## 安装与实验环境

Debian、Ubuntu 可以通过包管理器安装：

```shell
sudo apt update
sudo apt install iperf iperf3
iperf --version
iperf3 --version
```

本文的测量命令和速查表中的变体均在 WSL2 上验证，使用 P4Net 1.12.0、BMv2 1.15.0、iperf 2.1.9 和 iperf 3.16。iperf 2 的版本输出如下。

```text
iperf version 2.1.9 (14 March 2023) pthreads
```

`pthreads` 表示这个构建启用了 POSIX 线程。包管理器提供的版本随发行版而变化，记录实验结果时要保存客户端和服务端的实际版本。

### 启动 P4Net 拓扑

按 [P4Net 安装指南](https://zhh2001.github.io/p4net/zh/getting-started/installation/) 准备 CLI、p4c 和 BMv2。在终端 A 启动 P4Net v1.12.0 自带的双栈示例，供后面的 IPv4 和 IPv6 测试共用。

```shell
git clone --branch v1.12.0 --depth 1 https://github.com/zhh2001/p4net.git
cd p4net
sudo "$(command -v p4net)" examples/dual_stack/topology.py
```

进入 P4Net CLI 后，先检查地址、连通性和两台主机的网络命名空间。

```shell
p4net> h1 cmd ip -brief address
p4net> h2 cmd ip -brief address
p4net> pingall
p4net> pingall6
p4net> h1 cmd ip netns identify
p4net> h2 cmd ip netns identify
```

h1、h2 的 IPv4 地址分别为 `10.0.0.1`、`10.0.0.2`，IPv6 地址分别为 `fd00::1`、`fd00::2`，命名空间名称就是 `h1`、`h2`。示例中的 BMv2 程序在端口 1 和 2 之间双向转发帧，两次连通性检查都应显示 `2/2 succeeded`。拓扑没有配置链路限速，实测值反映这套 BMv2 软件转发和 Linux 环境的处理能力。

`p4net>` 是提示符。`h1 cmd` 在 h1 的网络命名空间中执行命令，超时为 30 秒。更长的测试可在普通终端用 `sudo ip netns exec` 进入 h1 的命名空间运行，下面的 iperf 3 示例演示了这种用法。参见 [P4Net CLI 参考](https://zhh2001.github.io/p4net/zh/cli/)。

### 打开服务端终端

在普通终端 B 打开 h2 命名空间中的 Bash。后文的服务端启动、监听检查和停止命令都在这个 Bash 中执行。

```shell
sudo ip netns exec h2 bash
```

进入 h2 后，为本次实验单独创建一个日志目录。

```shell
iperf_log_dir=$(mktemp -d)
printf '日志目录 %s\n' "$iperf_log_dir"
```

## 最小 TCP 测试

在终端 B 启动 TCP 服务端，用 `$!` 保存 PID，便于结束时清理。

```shell
iperf -s -p 5001 -i 1 > "$iperf_log_dir/tcp.log" 2>&1 &
tcp_server=$!
ss -ltn 'sport = :5001'
```

确认端口已监听后，回到终端 A 从 h1 发起测试。

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -p 5001 -t 5 -i 1
```

默认方向为客户端 h1 向服务端 h2 发送数据。省略 `-t` 时，客户端默认发送 10 秒。后续 TCP 示例继续使用这个服务端，全部测试结束后再清理。

普通 TCP 报告包含三个主要字段：

| 字段        | 含义                               |
| ----------- | ---------------------------------- |
| `Interval`  | 本行统计的时间区间                 |
| `Transfer`  | 本端在该区间内写入或读出的数据量   |
| `Bandwidth` | 该数据量除以统计时长得到的平均速率 |

TCP 客户端通常报告写入 socket 的数据，服务端报告从 socket 读出的数据。两端的统计区间和结束时刻可能不同，短测试中数值也可能有差异。分析交付到接收端的吞吐量时，应同时保存服务端日志。

## 通用选项

### `-f` 输出单位

`-f` 改变报告的显示单位，不改变发送速率：

| 取值               | 速率单位与换算                                 |
| ------------------ | ---------------------------------------------- |
| `b`、`k`、`m`、`g` | bit/s、Kbit/s、Mbit/s、Gbit/s，倍率为 1000     |
| `B`、`K`、`M`、`G` | Byte/s、KByte/s、MByte/s、GByte/s，倍率为 1024 |
| `a`、`A`           | 自动选择合适量级，分别显示 bit/s、Byte/s       |

默认使用 `a`。报告中的 `Transfer` 仍以字节计量，例如 `MBytes` 按 2²⁰ 字节换算，`Mbits/sec` 则按 10⁶ bit/s 换算。

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -t 5 -f m
p4net> h1 cmd iperf -c 10.0.0.2 -t 5 -f K
```

数值参数的后缀是另一套规则。iperf 2.1.9 的 `-b`、`-n`、`-l`、`-w` 使用小写 `k/m/g` 表示 10³、10⁶、10⁹，大写 `K/M/G` 表示 2¹⁰、2²⁰、2³⁰。参数本身决定单位：`-b 10M` 是 10,485,760 bit/s，`-n 100M` 是 104,857,600 字节。

iperf 3.16 的速率参数 `-b` 使用十进制倍率，`-b 10M` 是 10,000,000 bit/s。跨工具比较时，可以直接写 `-b 10000000`，避免后缀差异。

### `-i` 报告间隔

`-i n` 每隔 n 秒输出一次区间统计，结束时再输出汇总。iperf 2 默认不打印周期报告：

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -t 10 -i 2
```

区间平均值会掩盖区间内的短暂突发。

### `-l` 应用缓冲区和 UDP 数据报长度

普通 TCP 测试默认使用 `128K`，即 131,072 字节的应用读写缓冲区。socket 缓冲区通过 `-w` 请求设置，TCP 分段由内核根据 MSS、拥塞控制和卸载设置处理。

UDP 模式下，`-l` 指定 UDP 载荷长度，其中包含 iperf 自己的测量头。iperf 2.1.9 的 IPv4 默认值为 1470 字节，IPv6 客户端默认值为 1450 字节。

UDP 载荷上限需根据路径上的 IP MTU 和实际头部计算。路径 MTU 为 1500，且没有 IP 选项、IPv6 扩展头或额外封装时，IPv4 UDP 载荷上限为 1472 字节，IPv6 为 1452 字节。隧道等场景需要按实际路径 MTU 和封装开销重新计算。

过大的数据报可能在发送时被拒绝。如果系统允许分片，也可能被拆成多个 IP 分片。[IPv6 路由器不执行分片](https://www.rfc-editor.org/rfc/rfc8200.html#section-4.5)。若实验希望避免分片，应设置适合路径的长度，并通过抓包确认。

### `-m` 查看 MSS

`-m` 打印 TCP MSS，`-M n` 则请求设置 `TCP_MAXSEG`，两者作用不同：

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -t 5 -m -e
```

计算 TCP MSS 选项值时，只扣除固定 IP 和 TCP 头部。IP MTU 为 1500 时，IPv4 为 1460 字节，IPv6 为 1440 字节。发送数据时还要为实际使用的 IP、TCP 选项留出空间，具体规则见 [RFC 6691 §2](https://www.rfc-editor.org/rfc/rfc6691.html#section-2)。

iperf 2.1.9 的普通 TCP 客户端在 `connect()` 前生成[设置报告](https://sourceforge.net/p/iperf2/code/ci/7ab75afd882a6595b1187d2e7fa6b4019aa45c17/tree/src/Client.cpp?format=raw)，`-m` 此时读取的 MSS 可能尚未反映连接状态。本环境中，`-m` 打印 `MSS size 536 bytes`，连接行中的 `icwnd/mss/irtt` 却显示 MSS 为 1448。前者不能直接代表连接建立后的分段上限，排查时应结合连接报告、`ss -ti` 和抓包。

### `-p` 端口

`-p n` 指定服务端监听端口或客户端目标端口，两端应一致。iperf 2 默认为 5001。相同地址、端口上的 TCP 和 UDP 是不同 socket，启动 TCP 服务端不会同时提供 UDP 接收服务。

### `-n` 与 `-t` 结束条件

`-n` 指定传输字节数，`-t` 指定发送时长，通常选择其中一种：

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -n 100M
p4net> h1 cmd iperf -c 10.0.0.2 -t 20 -i 1
```

iperf 2.1.9 按这两个选项的解析顺序切换结束模式。进程总运行时间还包括连接建立、数据排空和结果交换。

### `-w` socket 缓冲区

`-w n` 请求设置内核 socket 缓冲区。iperf 2.1.9 的普通正向测试中，客户端设置发送缓冲区，服务端设置接收缓冲区。UDP 也按发送或接收角色使用相应缓冲区。

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -t 5 -w 64K
```

TCP 接收窗口、拥塞窗口、RTT 和主机处理能力都会影响吞吐量。`-w` 请求设置 socket 缓冲区，TCP 实际通告窗口需结合连接状态查看。Linux 对这些缓冲区值的记账还包含额外空间，读回值可能是请求值的两倍，也可能受内核上限约束。本环境中请求 `64K` 后报告显示 `128 KByte`。排查时应检查两端实际设置和内核限制。

### `-N` 关闭 Nagle

`-N` 设置 `TCP_NODELAY`，禁用 Nagle 算法。它主要影响小块 TCP 写入的合并行为，实际效果取决于应用写入模式和网络条件。对比实验应保持该选项一致。

### `-B` 绑定本地地址或接口

服务端使用 `-B` 可限定监听地址，客户端使用它可指定源地址。例如：

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -B 10.0.0.1 -t 5
```

指定源地址不会替代路由选择。多网卡或多链路环境中，应先检查路由，必要时配置策略路由。Linux 上可使用 `%dev` 请求绑定设备，通常需要 root 或相应能力：

```shell
p4net> h1 cmd ip route get 10.0.0.2 from 10.0.0.1
p4net> h1 cmd iperf -c 10.0.0.2 -B 10.0.0.1%h1-eth0 -t 5
```

UDP 组播服务端还可以通过 `-B` 指定加入的组地址。组播转发是否可用，需要另行检查接口、组成员关系和网络配置。

### `-V` 使用 IPv6

iperf 2 使用 `-V`。双栈拓扑已经配好两端的 IPv6 地址，在终端 B 启动 UDP 服务端。

```shell
iperf -s -u -V -p 5004 > "$iperf_log_dir/ipv6.log" 2>&1 &
ipv6_server=$!
ss -lun 'sport = :5004'
```

确认服务端已监听后，在终端 A 发起 IPv6 测试。

```shell
p4net> h1 cmd iperf -c fd00::2 -V -u -p 5004 -b 1m -l 1400 -t 5
```

结束后，在终端 B 停止 IPv6 服务端。

```shell
kill "$ipv6_server"
wait "$ipv6_server" || true
```

iperf 3 使用 `-6` 发起 IPv6 测试。

## UDP 测试与报告

在终端 B 为 h2 启动 UDP 服务端。这次使用 5002，与前面的 TCP 服务区分。

```shell
iperf -s -u -p 5002 -i 1 > "$iperf_log_dir/udp.log" 2>&1 &
udp_server=$!
ss -lun 'sport = :5002'
```

确认监听就绪后，在终端 A 执行 UDP 客户端命令。

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -u -p 5002 -b 10m -l 1400 -t 2 -i 1
```

下面是 P4Net 1.12.0 和 BMv2 1.15.0 上一次实测的汇总。

```text
[  1] 0.0000-2.0015 sec  2.39 MBytes  10.0 Mbits/sec
[  1] Sent 1790 datagrams
[  1] Server Report:
[ ID] Interval       Transfer     Bandwidth        Jitter   Lost/Total Datagrams
[  1] 0.0000-2.0014 sec  2.39 MBytes  10.0 Mbits/sec   0.046 ms 0/1789 (0%)
```

发送端的速率说明它写出了多少数据，接收端报告则用于判断有多少数据到达应用。`Server Report` 依靠 UDP 结束交互返回，可能因丢包而缺失，禁用结束交互时也不会返回。收集结果时应保存服务端日志。

### 丢包计数

`Lost/Total Datagrams` 是接收端按数据报序号推算的丢失数和预期数据报数。括号中为丢失比例。与客户端 `Sent` 对照时，应结合结束报文的计数口径解释差值。

上例中的 1790 和 1789 就存在结束报文计数口径差异。乱序、测试末尾数据报和结束交互也会影响统计。UDP 丢失既可能发生在网络中，也可能发生在接收主机的队列或 socket 缓冲区，需要结合接口计数、抓包和主机负载定位。

### Jitter

iperf 的常规 UDP jitter 采用 RTP 到达间隔抖动的平滑估计，算法可对照 [RFC 3550 §6.4.1](https://www.rfc-editor.org/rfc/rfc3550.html#section-6.4.1)。它比较相邻数据报的发送间隔与接收间隔，再平滑两者差值的绝对值，报告单位为 ms。iperf 2.1.9 回传的汇总 jitter 是测试期间这些平滑估计值的平均值，具体可查看[报告实现](https://sourceforge.net/p/iperf2/code/ci/7ab75afd882a6595b1187d2e7fa6b4019aa45c17/tree/src/Reports.c?format=raw)。

这个值反映到达间隔的变化，与 RTT、平均单向时延或时延标准差含义不同。稳定的时钟偏移可在间隔差中抵消，时钟速率差、主机调度和排队都会影响结果。分析拥塞时，应结合 jitter 的变化、丢包和吞吐量。

### `-b` 目标速率

普通正向客户端的 `-b n` 设置应用层目标发送速率，单位为 bit/s，可用于 TCP 或 UDP。接收端的实际吞吐量以其报告为准。

iperf 2.1.9 的 UDP 默认目标为 1,048,576 bit/s，约 1.049 Mbit/s。TCP 默认不设置这个应用限速。为了便于比较，UDP 实验应显式指定速率：

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -u -p 5002 -b 10000000 -l 1400 -t 10
```

iperf 2.1.9 的 TCP 在低目标速率下还会检查 `-l` 是否过大，例如 `-b 1m` 与默认 `-l 128K` 会产生不兼容提示。可以减小应用写入长度：

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -b 1m -l 8K -t 5
```

对于 `-R` 的 TCP 测试，这个版本的 `-b` 限制的是客户端的读取速率，通过 TCP 流控间接影响反向发送。它与普通正向客户端限制写入速率的行为不同。

## 测试方向与并行流

### `-R` 反向单向

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -R -t 5
```

连接仍由 h1 发起，数据改由 h2 发向 h1。iperf 2.1.9 使用已建立的 socket 完成角色反转，通常比需要额外回连的测试更容易用于 NAT 或防火墙路径。

### `--full-duplex` 与 `-d` 同时双向

```shell
p4net> h1 cmd iperf -c 10.0.0.2 --full-duplex -t 5
p4net> h1 cmd iperf -c 10.0.0.2 -d -L 5011 -t 5
```

`--full-duplex` 在同一个 TCP 连接上同时收发。用 `-d` 时，抓包显示 h2 在正向连接建立后随即回连 h1 的 TCP/5011。`-L` 指定 h1 接收回连的端口。

两个方向的负载会同时竞争主机或路径资源。应分别记录各方向结果，双向速率之和用于描述本次测试的合计吞吐量。

### `-r` 顺序双向

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -r -L 5012 -t 5
```

先测 h1 到 h2，再通过额外连接测 h2 到 h1。本例抓到 h2 在正向连接发起约 5 秒后回连 h1 的 TCP/5012。两个方向各发送约 5 秒，总运行时间还包括连接和收尾。结果可能受两个测试时段的背景负载变化影响。

### `-P` 并行流

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -P 4 -t 10 -i 1
p4net> h1 cmd iperf -c 10.0.0.2 -u -p 5002 -P 2 -b 1m -t 5
```

`-P n` 在客户端创建 n 条并行流，`[SUM]` 汇总其速率。iperf 2.1.9 和 iperf 3.16 的 `-b` 都按每条流设置。上面的两条 UDP 流总目标约为 2 Mbit/s，一次实测的客户端汇总为 2.01 Mbit/s。

并行流可能提高总吞吐量，也会改变 CPU 开销、拥塞控制竞争和多路径散列结果。对比单流与多流时，应记录流数，并分别报告单流速率和 `[SUM]` 汇总速率。

### `-Z` 选择 TCP 拥塞算法

Linux 上可以先查看内核可用算法，再指定其中一种：

```shell
p4net> h1 cmd cat /proc/sys/net/ipv4/tcp_available_congestion_control
p4net> h1 cmd iperf -c 10.0.0.2 -Z reno -t 5
```

`-Z` 设置本端 socket 的拥塞算法。反向或同时双向测试中，应分别检查实际发送端的拥塞算法。iperf 3 的对应选项为 `-C`。

### `-T` 与 `-F`

`-T n` 用于设置组播 TTL，默认组播 TTL 为 1。iperf 2.1.9 的 Linux 实现也可设置 IPv4 单播 TTL。

`-F file` 从文件读取内容作为测试数据。接收端只统计测试数据，不保存原文件或校验其完整性。报告可能包含 iperf 测试头部，`Transfer` 表示测试传输量。

## 服务端与日志

`-s` 启动服务端。Linux 上的 `-D` 让服务端自行后台化。上面的实验用 Bash 将服务端放到后台，直接记录 `$!` 便于清理本次启动的进程。

`-o file` 将 iperf 2 的报告写入指定文件：

```shell
p4net> h1 cmd iperf -c 10.0.0.2 -t 5 -o /tmp/h1-iperf.log
```

iperf 2.1.9 服务端的 `-P n` 限制接受连接的累计次数，达到次数后停止继续监听，已经启动的测试线程可以完成。服务端的 `-1` 用于串行处理客户端。

不要把 `iperf -s -c host` 当作来源白名单。在本文版本的实测中，这种写法没有拒绝其他源地址的客户端。需要限制访问范围时，应配置监听地址或防火墙规则，监听地址本身也不是客户端身份认证。

## iperf 3 的 JSON 输出

需要自动处理结果时，可以使用 iperf 3 的 `-J`，本文版本在测试结束后输出完整 JSON。先在终端 B 启动 h2 的 iperf 3 服务端。

```shell
iperf3 -s -1 -p 5201 > "$iperf_log_dir/iperf3.log" 2>&1 &
server3=$!
ss -ltn 'sport = :5201'
```

确认服务端已监听后，在另一个普通终端执行客户端。客户端在 h1 内运行，JSON 由当前用户的 shell 写到当前目录。

```shell
sudo ip netns exec h1 \
  iperf3 -c 10.0.0.2 -p 5201 -t 5 -J --get-server-output > iperf3-tcp.json
```

iperf 3 的 `-1` 表示完成一次测试后退出，与 iperf 2 的 `-1` 含义不同。测试结束后，可在终端 B 用 `wait "$server3"` 检查退出状态。下次测试要重新启动服务端。

普通 shell 中可这样读取接收端汇总速率：

```python
import json
from pathlib import Path

report = json.loads(Path('iperf3-tcp.json').read_text())
if 'error' in report:
    raise RuntimeError(report['error'])

rate = report['end']['sum_received']['bits_per_second']
print(f'{rate / 1_000_000:.3f} Mbit/s')
```

`sum_sent` 和 `sum_received` 分别汇总发送端与接收端统计。iperf 3.16 的 UDP 接收汇总中还有 `jitter_ms`、`lost_packets`、`packets`、`lost_percent` 等字段，同时双向测试则增加反向汇总字段。解析脚本应记录版本、协议和方向，并按对应测试模式读取字段。

iperf 3 即使测试 UDP，也需要 TCP 控制连接来协商参数并交换结果。防火墙规则应允许控制连接和相应的数据流。它与 iperf 2 的 UDP 结束报告交互不同。

## 速查与收尾

下表中的 iperf 2 客户端命令以对应服务端仍在运行为前提：

| 场景                  | 客户端命令                                          |
| --------------------- | --------------------------------------------------- |
| 普通 TCP              | `iperf -c 10.0.0.2 -t 10 -i 1`                      |
| UDP，十进制 10 Mbit/s | `iperf -c 10.0.0.2 -u -p 5002 -b 10m -l 1400 -t 10` |
| 反向单向              | `iperf -c 10.0.0.2 -R -t 10`                        |
| 同一 socket 同时双向  | `iperf -c 10.0.0.2 --full-duplex -t 10`             |
| 顺序双向              | `iperf -c 10.0.0.2 -r -L 5012 -t 10`                |
| 四条 TCP 流           | `iperf -c 10.0.0.2 -P 4 -t 10`                      |
| 固定传输量            | `iperf -c 10.0.0.2 -n 100M`                         |

在 P4Net CLI 中执行时，客户端命令前加 `h1 cmd`。全部测试完成后，在终端 B 用保存的 PID 停止 TCP 和 UDP 服务端。只运行了其中一个服务端时，只关掉对应进程即可。

```shell
kill "$tcp_server" "$udp_server"
wait "$tcp_server" "$udp_server" || true
exit
```

回到终端 A，输入 `exit`，让 P4Net 停止 BMv2 并回收本次实验的命名空间和链路。服务端日志可以从终端 B 打印的目录中取出。
