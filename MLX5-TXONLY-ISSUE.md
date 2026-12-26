# mlx5: TX stops on ports configured with zero RX queues

TX-only mode (`--txonly-no-rxq`) brings a port up with `nb_rx_q = 0`. On
ConnectX-5 with the mlx5 PMD, such a port stops transmitting after roughly
100-200 K packets. The process stays alive, the TX worker cores spin in the
transmit retry loop, and no error is reported anywhere.

Use plain `--txonly` unless you specifically need the zero-RX-queue mode.

## Environment

- pktgen 24.10.3 (this repository), DPDK 24.11.5 shared build
- aarch64, openEuler 22.03 LTS-SP3, kernel 5.10.0-182
- ConnectX-5 MT27800, firmware 16.23.4000, MLNX OFED driver 23.10-7.1.8
- Devices stay bound to the kernel `mlx5_core` driver; the PMD probes them
  through ibverbs (`-a 03:00.0 -a 03:00.1`)

## Symptom

- TX stops after 63 K - 207 K packets per port. The exact count differs per
  run, which points to an internal race.
- The screen counters freeze and the rate column drops to 0. The process
  keeps running and keeps refreshing the screen.
- gdb backtraces of all 37 threads show every TX lcore inside the
  `tx_send_packets` retry loop calling `mlx5_tx_burst_mti_empw`, which no
  longer returns progress. The main thread is alive in the screen timer.
- No thread is ever observed in `mlx5_tx_error_cqe_handle`, and with
  `max_dump_files_num=1` no error-CQE dump files are written. TX completions
  stop silently, without any error CQE.

## Trigger conditions (measured with NIC counters)

| TX queues per port | RX queues per port | Result |
| --- | --- | --- |
| 5 (`-m "[0:8-11].0"`) | 0 | froze in 5 of 5 runs (63 K, 104 K, 104 K, 207 K) |
| 16 (`-m "[0:1-15].0"`) | 0 | no freeze in 2 of 2 runs, wire rate for 90+ s |
| 5 | 1 (plain `--txonly`) | no freeze, 1.9 G packets when stopped |

- Wire rates measured during healthy runs: 38 Mpps/port at 64 B and
  21.1 Mpps/port at 128 B, both equal to the 25 G line rate.
- The trigger is the combination of zero RX queues and a low TX queue count.
- Factors ruled out: `mprq_en=1,rxqs_min_mprq=8` devargs (freezes with and
  without them; the MPRQ condition `rxqs_n >= 8` cannot be true at 0 RX
  queues anyway), the pktgen build (both builds freeze), and incoming
  traffic (`rx_packets_phy = 0` on the NIC during every run, measured live
  through `ethtool -S`).

## Workarounds

1. Use plain `--txonly`. RX queues are configured and started as usual and
   only CPU-side RX processing is skipped. Verified with sustained traffic
   and an active return path from the DUT.
2. If you need the zero-RX-queue mode, map 16 or more TX lcores per port.
   The boundary between 5 and 16 queues is untested.
3. Drop the MPRQ devargs for TX-only runs. MPRQ is an RX feature and cannot
   engage at zero RX queues.

## Reproduction

```console
sudo ./build/app/pktgen -l 0-32 --main-lcore=32 -a 03:00.0 -a 03:00.1 -- \
    --rxd=1024 --txd=4096 -P -N -j --txonly-no-rxq \
    -f start-range.cmd -m "[0:8-11].0" -m "[16:24-27].1"
```

`start-range.cmd`:

```console
enable 0 range
enable 1 range
range 0 size start 128
range 0 size min 128
range 0 size max 128
range 0 size increment 0
set 0 size 128
range 1 size start 128
range 1 size min 128
range 1 size max 128
range 1 size increment 0
set 1 size 128
start all
```

TX stops at about 103 K packets per port. Replace the mapping with
`-m "[0:1-15].0" -m "[16:17-31].1"` and the same run sustains wire rate.

## Root cause status

Unknown. The mlx5 PMD reports no error CQE, so the completions stop before
any error is surfaced. The condition involves `nb_rx_q = 0` plus a low TX
queue count, which suggests a PMD or firmware path shared between RX and TX
queue resources. Next step is an MLX5_DEBUG build or a report to NVIDIA
support with the data in this document.

## 中文摘要

`--txonly-no-rxq` 以 `nb_rx_q = 0` 启动端口。在 ConnectX-5(mlx5 PMD,DPDK
24.11.5)上,该端口发送约 10-20 万包后 TX 停止:进程不退出、无任何报错、无错误
CQE,发送核在 `tx_send_packets` 重试循环中空转。实测触发条件为"零 RX 队列 + 每
口少量 TX 队列":5 个 TX 队列 5/5 次冻结,16 个 TX 队列 2/2 次满速(38 Mpps/口
@64B、21.1 Mpps/口 @128B,均为线速)。与 mprq devargs、构建版本、入流量均无关
(全程 `rx_packets_phy = 0`)。规避:改用普通 `--txonly`(保留 RX 队列),或零
队列模式映射 16 个以上 TX lcore/口。根因在 mlx5 PMD 或固件内部,待进一步定位。
