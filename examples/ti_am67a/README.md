# zenoh-pico — T3 Gemstone O1 / TI AM67A (J722S) Cortex-R5F Examples

This directory contains three FreeRTOS + lwIP examples that run zenoh-pico on the **main-R5FSS0-0** Cortex-R5F core of the **T3 Gemstone O1** development board ([t3gemstone.org](https://t3gemstone.org)), which is based on the TI AM67A (J722S) SoC.

## Requirements

| Tool / Library | Version |
|---|---|
| MCU+ SDK (J722S) | 11.02.01 |
| TI ARM Clang | 3.2.2.LTS |
| TI SysConfig | **≥ 1.26.2** (tested: 1.28.0) |
| CMake | ≥ 3.20 |

Default install paths:
- SDK: `/opt/ti/mcu_plus_sdk_j722s_11_02_01_05/`
- SysConfig: `/opt/ti/sysconfig_1.28.0/`

## Examples

| Target | Description | Key expression |
|---|---|---|
| `z_pub` | Publisher — sends a message every second | `t3/pub/data` |
| `z_sub` | Subscriber — prints received samples via `DebugP_log` | `t3/pub/**` |
| `z_pubsub` | Both combined — two separate FreeRTOS tasks | `t3/pubsub/tx` / `t3/pubsub/rx` |

Session mode and locator are shared by all examples and set in
[`common/zenoh_session_config.h`](common/zenoh_session_config.h):

| Build | Default mode | Locator |
|---|---|---|
| IPC (`-DZENOH_TI_AM67A_IPC=ON`) | **client** of `zenohd` on the A53 | `udp/192.168.200.2:7447` |
| CPSW | peer, UDP multicast | `udp/224.0.0.224:7448#iface=ti0` |

Override any of them at build time, for example
`target_compile_definitions(z_pubsub PRIVATE CLIENT_OR_PEER=1)` for peer mode
(`udp/224.0.0.224:7448#iface=rp0` in IPC mode), or `ZENOH_ROUTER_LOCATOR="udp/..."`.

- TCP is disabled on this platform, so the client locator is `udp/`.
- zenoh-pico rejects UDP multicast locators without `#iface=`; `z_open()` then
  fails immediately with `_Z_ERR_CONFIG_LOCATOR_INVALID`.
- The multicast transport uses port 7448. 7446 is the multicast *scouting*
  port, and `zenohd` listens on UDP 7447 on all interfaces, so a zenoh peer on
  the same Linux host cannot bind a 7447 group (`Address already in use`).
- Peer mode does not negotiate the batch size (see
  [Peer mode](#peer-mode-udp-multicast) below).
- `zenoh_session_open()` retries `z_open()` every 2 s (`ZENOH_OPEN_RETRY_MS`,
  `ZENOH_OPEN_MAX_TRIES`), because the R5F usually boots before `zenohd`.

The examples support two transport backends selectable at build time:

| Mode | CMake flag | Hardware needed | Linux side |
|---|---|---|---|
| **CPSW Ethernet** (default) | *(none)* | CPSW PHY + cable | standard IP routing |
| **IPC / RPMsg** | `-DZENOH_TI_AM67A_IPC=ON` | none (shared DRAM) | `rpmsg_net.ko` kernel module |

---

## Build Steps

### 1. Generate SysConfig files

If CMake finds `sysconfig_cli.sh` at `/opt/ti/sysconfig_1.28.0/`, it **runs SysConfig automatically during `cmake --build`**. To run manually:

```bash
/opt/ti/sysconfig_1.28.0/sysconfig_cli.sh \
    -s /opt/ti/mcu_plus_sdk_j722s_11_02_01_05/.metadata/product.json \
    -o examples/ti_am67a/syscfg \
    examples/ti_am67a/example.syscfg
```

Generated files land in `syscfg/`. They are excluded by `.gitignore`; CMake regenerates them on a clean build.

> **Note:** If `sysconfig_cli.sh` is in a different location, tell CMake:
> ```bash
> cmake ... -DSYSCONFIG_CLI=/opt/ti/sysconfig_1.28.0/sysconfig_cli.sh
> ```

### 2. CMake configure

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain/ti-arm-clang-r5f.cmake \
    -DCGT_TI_ARM_CLANG_PATH=/opt/ti/ti-cgt-armllvm_3.2.2.LTS \
    -DZP_PLATFORM=ti_am67a \
    -DBUILD_EXAMPLES=ON \
    -DCMAKE_BUILD_TYPE=Release
```

> **Note:** `CGT_TI_ARM_CLANG_PATH` can also be set as an environment variable instead of passing `-D`.

### 3. Build

```bash
cmake --build build --target examples -j$(nproc)
```

Output files: `build/examples/ti_am67a/z_pub.out`, `z_sub.out`, `z_pubsub.out`

---

## IPC / RPMsg Transport Mode

When CPSW Ethernet is unavailable or undesirable (e.g. Ethernet PHY used by another core), zenoh-pico can tunnel all traffic over the TI IPC RPMessage channel between the R5F and the Linux A53 core. From zenoh-pico's perspective the transport is unchanged — it still uses lwIP + UDP; the difference is that Ethernet frames travel through shared DRAM VRINGs instead of over a PHY.

```
R5F (FreeRTOS)                          Linux A53
──────────────                          ─────────
zenoh-pico                              zenoh router / peer
   │ UDP/IP                                  │ UDP/IP
lwIP netif (rp0)                        rpmsg0 (virtual Ethernet)
   │ Ethernet frames                         │
rpmsg_lwip_netif.c                      rpmsg_net.ko
   │ RPMessage_send/recv                     │ rpmsg_endpoint
   └──────── VRING shared DRAM ──────────────┘
              (0xA2000000, non-cached)
```

**IP addressing** (static, compile-time defaults):

| Side | Interface | Address |
|---|---|---|
| R5F | lwIP `rp0` | `192.168.200.1/30` |
| Linux | `rpmsg0` | `192.168.200.2/30` |

Override the R5F address at compile time:

```cmake
target_compile_definitions(z_pub PRIVATE
    RPMSG_NETIF_IP="192.168.100.1"
    RPMSG_NETIF_MASK="255.255.255.252"
    RPMSG_NETIF_GW="192.168.100.2")
```

**MTU**: The default VirtIO VRING buffer is 512 bytes -> RPMsg payload max = 496 bytes -> IP MTU = **478 bytes** (496 − 14 ETH_HLEN − 4 ETH_FCS).

In IPC builds `cmake/platforms/ti_am67a.cmake` defaults `BATCH_UNICAST_SIZE`
and `BATCH_MULTICAST_SIZE` to **450** (478 − 20 IP − 8 UDP), so every zenoh
batch fits in one frame and zenoh fragments large messages itself
(`Z_FEATURE_FRAGMENTATION=1`, up to `FRAG_MAX_SIZE` = 4096 B). `zenohd` adopts
the smaller batch size during session setup. With 2048-byte batches the
datagrams were IP-fragmented, and Linux's default `fq_codel` qdisc on `rpmsg0`
can reorder non-first IP fragments against the next datagram (they carry no
UDP ports and hash into another flow); zenoh-pico then dropped the message as
out of order.

### Build — IPC mode

#### 1. Generate SysConfig files (IPC variant)

```bash
/opt/ti/sysconfig_1.28.0/sysconfig_cli.sh \
    -s /opt/ti/mcu_plus_sdk_j722s_11_02_01_05/.metadata/product.json \
    -o examples/ti_am67a/syscfg_ipc \
    examples/ti_am67a/example_ipc.syscfg
```

Generated files land in `syscfg_ipc/`. CMake regenerates them automatically if `sysconfig_cli.sh` is found.

#### 2. CMake configure — IPC mode

```bash
cmake -B build \
    -DCMAKE_TOOLCHAIN_FILE=cmake/toolchain/ti-arm-clang-r5f.cmake \
    -DCGT_TI_ARM_CLANG_PATH=/opt/ti/ti-cgt-armllvm_3.2.2.LTS \
    -DZP_PLATFORM=ti_am67a \
    -DZENOH_TI_AM67A_IPC=ON \
    -DBUILD_EXAMPLES=ON \
    -DCMAKE_BUILD_TYPE=Release
```

#### 3. Build

```bash
cmake --build build --target examples -j$(nproc)
```

#### 4. Linux side — load rpmsg_net kernel module

The `rpmsg_net` kernel module creates a virtual Ethernet device `rpmsg0` backed by the RPMsg channel. Source: [https://github.com/t3gemstone/rpmsg-net](https://github.com/t3gemstone/rpmsg-net)

```bash
# Clone and build the kernel module (once, on the target Linux system)
git clone https://github.com/t3gemstone/rpmsg-net
cd rpmsg-net
make -C /lib/modules/$(uname -r)/build M=$(pwd) modules

# Load and configure
sudo insmod rpmsg_net.ko
sudo ip addr add 192.168.200.2/30 dev rpmsg0
sudo ip link set rpmsg0 up

```

When the R5F firmware boots it announces the `"rpmsg-enet"` service; `rpmsg_net.ko` matches on that name and the `rpmsg0` device becomes active.

#### 5. Build zenoh-pico CLI examples for Linux A53

The `z_sub`, `z_pub`, etc. binaries come from zenoh-pico's own `examples/unix/c11/` sources. Cross-compile them from the development host:

```bash
# From the zenoh-pico repo root (development host, requires aarch64-linux-gnu-gcc):
cmake -B build_linux_aarch64 \
    -DCMAKE_SYSTEM_NAME=Linux \
    -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
    -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc \
    -DCMAKE_BUILD_TYPE=Release \
    -DBUILD_EXAMPLES=ON \
    -DBUILD_SHARED_LIBS=OFF \
    -DCMAKE_EXE_LINKER_FLAGS="-static" \
    -DZP_PLATFORM=linux

cmake --build build_linux_aarch64 --target examples -j$(nproc)
```

#### 6. Run zenoh on Linux

Ensure `rpmsg0` is configured (step 4 above), then:

The IPC examples are clients of a `zenohd` router on the A53. `zenohd` must
listen on UDP on all interfaces (`udp/0.0.0.0:7447` or `udp/[::]:7447`), since
`rpmsg0` only gets its address after the R5F has booted:

```bash
zenohd -l tcp/[::]:7447 -l udp/[::]:7447
```

The router bridges the R5F into the rest of the Zenoh network, e.g. from a PC
reaching the board over USB or Wi-Fi:

```bash
z_sub -m client -e tcp/192.168.7.2:7447 -k 't3/pubsub/tx'         # R5F -> PC
z_put -m client -e tcp/192.168.7.2:7447 -k t3/pubsub/rx -p hello  # PC -> R5F
```

#### Peer mode (UDP multicast)

For peer mode instead (no router), build with `CLIENT_OR_PEER=1`. Multicast
peers do not negotiate the batch size: every peer of the group must use the
same value as the R5F (`BATCH_MULTICAST_SIZE`, 450 B in IPC builds), otherwise
its JOIN is ignored and nothing is exchanged.

```bash
# zenoh-pico on Linux, built with -DBATCH_MULTICAST_SIZE=450
z_sub -m peer -l "udp/224.0.0.224:7448#iface=rpmsg0" -k "t3/pubsub/tx"

# zenoh (Rust) 1.10
z_sub -m peer --no-multicast-scouting -l "udp/224.0.0.224:7448#iface=rpmsg0" \
      --cfg 'transport/link/tx/batch_size:450' -k "t3/pubsub/tx"
```

Tested on the O1 with zenoh 1.10.2 on the A53:

- R5F -> Rust peer: works with `batch_size: 450`; with the default (8192) the
  R5F ignores the JOIN and nothing is received.
- Rust peer -> R5F: only messages that fit in one 450 B batch arrive. zenoh
  1.10 announces the configured `batch_size` in its JOIN but still sends
  multicast batches up to the link MTU (65487 B on Linux): a 1500 B message
  leaves as one 1523 B datagram, which the R5F cannot receive. The R5F drops
  such a batch and keeps the session.
- Larger messages in both directions need client mode, where the batch size is
  negotiated with `zenohd`.

Notes: `rpmsg_net` creates `rpmsg0` without the `MULTICAST` flag; joining a
group still works. Adding `224.0.0.0/4 dev rpmsg0` as a route is not needed
when the locator names the interface, and it would capture all other
multicast traffic of the board.

> **Common mistake**: `zenohd -l udp/192.168.200.2:7447` fails with `EADDRNOTAVAIL` (os error 99)
> if `rpmsg0` is not yet configured. Listen on `0.0.0.0` / `[::]` instead.

#### Stopping and reloading the firmware

The firmware answers the remoteproc shutdown request, so another image can be
loaded without a reboot:

```bash
echo stop > /sys/class/remoteproc/remoteproc3/state     # main-r5fss0-0
echo zenoh/other.out > /sys/class/remoteproc/remoteproc3/firmware
echo start > /sys/class/remoteproc/remoteproc3/state
```

On `stop`, the Linux `k3_r5_remoteproc` driver sends `RP_MBOX_SHUTDOWN` over
the mailbox and waits 5 s for `RP_MBOX_SHUTDOWN_ACK`, then for the core to be
in WFI. `rpmsg_lwip_netif.c` registers for that message, runs
`System_deinit()`, sends the ACK and parks the core in WFI (as in the MCU+ SDK
`ipc_rpmsg_echo_linux` example). Without this, `stop` fails with
`timeout waiting for rproc completion event` and only a reboot helps. A core
that has hit an assert cannot answer either.

Each boot uses a new zenoh ZID and UDP source port (the random generator is
seeded from the GTC counter, see `src/system/ti_am67a/system.c`). `zenohd`
keeps the old session until its lease (10 s) expires; that does not disturb
the new one.

### Device tree / VRING carveout

The VRING shared memory at `0xA2000000` must match the `reserved-memory` carveout in the Linux device tree for the J722S (`main-r5fss-dma-memory-region@a2000000`). If your DTS uses a different address, update `CONFIG_MPU_LINUX_IPC.baseAddr` in `example_ipc.syscfg` accordingly.

### MPU configuration requirements

Two MPU regions are critical for correct IPC operation. Both **must** use `attributes = "NonCached"` (tex=1, Normal Non-Cacheable). Using `"Device"` (tex=0) is architecturally incorrect for shared RAM — DCCIMVAC cache operations are UNPREDICTABLE on Device memory, making the trace buffer and VRING invisible to Linux.

| Region name | Base address | Size | Purpose |
|---|---|---|---|
| `CONFIG_MPU_LINUX_IPC` | `0xA2000000` | 2 MB | Linux VRING + resource table + trace buffer |
| `CONFIG_MPU_RTOS_IPC_VRING` | `0xA5000000` | 16 MB | R5F↔R5F VRING (NOLOAD section) |

Both are set correctly in `example_ipc.syscfg`. Do not change `attributes` to `"Device"`.

### Debug log (trace0) configuration

The R5F trace buffer (`/sys/kernel/debug/remoteproc/remoteproc3/trace0`) is populated via `DebugP_log()` → `putchar_()` → `DebugP_memLogWriterPutChar()`.

**Critical**: if `enableCssLog = true` (SysConfig default) or `enableUartLog = true`, SysConfig generates a `putchar_()` that calls the C stdlib `putchar(character)` **before** writing to the trace buffer. On bare-metal without a JTAG debugger, `putchar()` triggers ARM semihosting (`BKPT #0xAB`) and **hangs the firmware silently** — trace0 stays empty even though VirtIO is online.

`example_ipc.syscfg` already sets:
```js
debug_log.enableCssLog       = false;
debug_log.enableUartLog      = false;
debug_log.enableSharedMemLog = false;
```

This produces the minimal `putchar_()`:
```c
void putchar_(char character) {
    DebugP_memLogWriterPutChar(character);
}
```

### lwIP receive buffers

The SDK's prebuilt lwIP has `PBUF_POOL_SIZE = 0` (the CPSW driver brings its
own DMA pbufs) and allocates `PBUF_RAM` from three malloc pools (25×128 B,
18×1568 B, 4×4096 B, `MEM_USE_POOLS`). Only the 18 blocks of 1568 B hold a
received frame, and TX uses them too. A burst of a few fragmented zenoh
messages filled them: 10 concurrent 4000 B messages from the host caused 44
allocation failures.

The pool sizes are compiled into the SDK library, so `rpmsg_lwip_netif.c`
keeps received frames in its own pool of custom pbufs instead
(`RPMSG_NETIF_RX_BUFS`, default 64 × 496 B, `pbuf_alloced_custom()` like the
CPSW lwIP glue). When the pool is empty the receive task waits up to
`RPMSG_NETIF_RX_WAIT_MS` (500 ms) instead of dropping the frame. The frames
stay in the VRING and `rpmsg_net` on Linux holds back further transmits. With
it, 3 × 100 concurrent 4000 B messages were all delivered.

Build with `-DRPMSG_NETIF_STATS_PERIOD_MS=3000` to log the RX pool low-water
mark, drops and the lwIP pool and UDP counters every 3 s.

### lwIP core lock

The TI SDK builds lwIP with `LWIP_TCPIP_CORE_LOCKING = 1`. Any direct call to lwIP internal functions (e.g. `netif_find()`, `netif_ip4_addr()`) from a non-`tcpip_thread` task **must** hold the core lock:

```c
LOCK_TCPIP_CORE();
struct netif *netif = netif_find(iface);
// ... read netif fields ...
UNLOCK_TCPIP_CORE();
```

`LOCK_TCPIP_CORE()` uses a FreeRTOS recursive mutex, so it is safe to call while socket API functions (which also acquire the lock internally) are nested within the same call chain.

The `udp_multicast_lwip.c` `__get_ip_from_iface()` function already wraps `netif_find()` and `netif_ip4_addr()` with the lock.

---

## Architecture Notes

### FreeRTOS task flow

**CPSW Ethernet mode (default):**

```
main()
  └── xTaskCreateStatic(freertos_main)
        └── vTaskStartScheduler()
              └── freertos_main():
                    Drivers_open()
                    Board_driversOpen()
                    zenoh_net_init()   <- CPSW + lwIP + DHCP
                    z_open(session)
                    zp_start_read_task / zp_start_lease_task
                    └── application task(s)
```

**IPC / RPMsg mode (`ZENOH_TI_AM67A_IPC=ON`):**

```
main()
  └── xTaskCreateStatic(freertos_main)
        └── vTaskStartScheduler()
              └── freertos_main():
                    Drivers_open()
                    Board_driversOpen()
                    zenoh_net_init()   <- RPMsg netif + static IP
                      ├── tcpip_init -> rpmsg_lwip_netif_init()
                      │     ├── RPMessage_waitForLinuxReady()
                      │     ├── RPMessage_construct()
                      │     ├── RPMessage_announce("rpmsg-enet")
                      │     ├── xTaskCreateStatic(rpmsg_rx)  <- recv loop
                      │     └── xTaskCreateStatic(rproc_stop) <- remoteproc shutdown
                      └── rpmsg_lwip_netif_wait_peer()  <- waits for first frame
                    z_open(session)
                    zp_start_read_task / zp_start_lease_task
                    └── application task(s)
```

### Network init (`common/zenoh_net_init.c`)

`zenoh_net_init()`:

1. Calls `tcpip_init(_tcpip_init_done_cb)` — starts the lwIP tcpip_thread
2. Inside the callback (runs in tcpip_thread context):
   - `LwipifEnetApp_getHandle()` — obtain CPSW Enet driver handle
   - `LwipifEnetApp_netifOpen()` — open lwIP netif
   - `dhcp_start()` — start DHCP
   - `LwipifEnetApp_startSchedule()` — start Enet Rx/Tx polling task
3. Calling task waits for DHCP IP assignment on a binary semaphore (timeout: 15 s)

**To use a static IP**, define before including `zenoh_net_init.h`:
```c
#define ZENOH_NET_STATIC_IP   "192.168.1.100"
#define ZENOH_NET_STATIC_MASK "255.255.255.0"
#define ZENOH_NET_STATIC_GW   "192.168.1.1"
```

### Network init — IPC mode (`common/zenoh_net_init_rpmsg.c`)

`zenoh_net_init()` in IPC mode:

1. Calls `tcpip_init(_tcpip_init_done_cb)` — starts the lwIP tcpip_thread
2. Inside the callback:
   - `netif_add()` with `rpmsg_lwip_netif_init` — registers the RPMsg netif with static IP `192.168.200.1/30`
   - `netif_set_default()` / `netif_set_up()` / `netif_set_link_up()`
3. Calling task waits on the init semaphore
4. `rpmsg_lwip_netif_wait_peer()` — blocks until Linux sends the first frame (timeout: 15 s)

Inside `rpmsg_lwip_netif_init()`:

1. `RPMessage_waitForLinuxReady()` — waits for Linux remoteproc to finish booting (timeout: 10 s)
2. `RPMessage_construct()` — opens local endpoint `RPMSG_NETIF_ENDPT` (default: 14)
3. `RPMessage_announce(CSL_CORE_ID_A53SS0_0, RPMSG_NETIF_ENDPT, "rpmsg-enet")` — advertises the service; `rpmsg_net.ko` matches on `"rpmsg-enet"` and probes the device
4. Spawns `rpmsg_rx` FreeRTOS task (calls `RPMessage_recv` in a loop; injects frames into lwIP via `netif->input()`)
5. Creates the `rproc_stop` task and registers for `IPC_NOTIFY_RP_MBOX_SHUTDOWN` (see [Stopping and reloading the firmware](#stopping-and-reloading-the-firmware))
6. Sets `netif->mtu = 478`, `netif->output = etharp_output`, `netif->linkoutput = _netif_linkoutput`

### Memory map (linker file)

| Region | Address | Size | Usage |
|---|---|---|---|
| R5F_VECS | 0x00000000 | 64 B | Exception vectors |
| R5F_TCMA | 0x00000040 | 32 KB | TCM-A (fast code) |
| R5F_TCMB0 | 0x41010000 | 16 KB | TCM-B0 (fast data) |
| DDR_IPC_RSC_TABLE | 0xA2100000 | 1 KB | VirtIO resource table (Linux reads at boot) |
| DDR_IPC_TRACE_LINUX | 0xA2100400 | 4 KB | `gDebugMemLog` → Linux `trace0` debugfs |
| DDR_CODE_DATA | 0xA2200000 | 14 MB | Code + data + stack + heap |
| RTOS_VRING (NOLOAD) | 0xA5000000 | 16 MB | R5F↔R5F VRING (IPC mode only) |

Stack size: 16 KB | Heap size: 64 KB

> **Note:** Regions `0xA2000000–0xA21FFFFF` and `0xA5000000–0xA4FFFFFF` must be marked **NonCached** (tex=1) in the MPU. Linux maps these same physical addresses via the DTS `reserved-memory` carveout `main-r5fss-dma-memory-region@a2000000`.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `SysConfig CLI not found` | `sysconfig_cli.sh` not on search path | Pass `-DSYSCONFIG_CLI=...` |
| `SysConfig version mismatch` | SysConfig < 1.26.2 installed | Install SysConfig 1.28.0 |
| `LwipifEnetApp_netifOpen failed` | Enet driver did not start | Check `Drivers_open()` / `Board_driversOpen()` |
| DHCP timeout | Cable/switch issue | Check physical link; try static IP |
| `z_open failed` | Multicast unreachable | Verify router/switch allows `224.0.0.224` multicast |
| Linker error: `*.cmd` not found | `.gitignore` blocking | Extension must be `.cmd.ld`, not `.cmd` |

**IPC / RPMsg mode specific:**

| Symptom | Likely cause | Fix |
|---|---|---|
| `RPMessage_waitForLinuxReady timed out` | Linux remoteproc not started or DT mismatch | Verify remoteproc firmware loading; check VRING carveout address in DTS vs `example_ipc.syscfg` |
| `rpmsg_net.ko` not found after `insmod` | Service name mismatch | R5F announces `"rpmsg-enet"`; check `rpmsg_net.c` `RPM_ENET_CH_NAME` matches |
| `rpmsg0` device does not appear | Kernel module not loaded, or R5F firmware not booted yet | Boot R5F first, then `insmod rpmsg_net.ko`; check `dmesg` for `rpmsg_net` probe messages |
| `trace0` is empty even though `virtio0: rpmsg host is online` | `putchar(character)` semihosting hang in `putchar_()` | Ensure `example_ipc.syscfg` has `enableCssLog=false` and `enableUartLog=false`; SysConfig must regenerate `ti_dpl_config.c` |
| `trace0` is empty (wrong MPU attributes) | IPC region marked as Device (tex=0) instead of NonCached (tex=1) | Set `attributes = "NonCached"` in `example_ipc.syscfg` for both IPC MPU regions |
| `no RX buffer for 500 ms, frame dropped` | The application does not read fast enough | Raise `RPMSG_NETIF_RX_BUFS`; check with `-DRPMSG_NETIF_STATS_PERIOD_MS` |
| `echo stop > .../state`: `Device or resource busy`, `timeout waiting for rproc completion event` | Firmware without the shutdown handler, or the core hit an assert | Reboot; current firmware handles `stop` |
| Two boards / restarts with the same ZID | Unseeded `rand()` in older builds | Fixed: seeded from the GTC counter |
| Peer mode: nothing received, `Ignoring JOIN from incompatible peer (batch size 8192, expected 450)` | Peer uses another multicast batch size | Set the peer's batch size to 450 (`transport/link/tx/batch_size`) |
| Peer mode: `Dropping malformed batch` | A peer sent a batch larger than 450 B (zenoh 1.10 Rust does for large messages) | Use client mode for large messages |
| zenoh peer on Linux: `Address already in use` on `224.0.0.224:7447` | `zenohd` listens on UDP 7447 | Use port 7448 (default now) |
| `z_open failed` (immediate, before network traffic) | UDP multicast locator missing `#iface=rp0` | Use `common/zenoh_session_config.h` (adds `#iface=rp0`) |
| `z_open failed (-120)` once, then `session open` | R5F booted before `zenohd` | Expected; `zenoh_session_open()` retries |
| `Not enough memory to allocate transport defragmentation buffer`, then `Read task failed, closing session` | Largest pool block was 4096 B with a 4-byte header, so the 4096 B defragmentation buffer did not fit | Fixed: `Z_POOL_C3_BLOCK_SIZE` is sized from `Z_FRAG_MAX_SIZE` / `Z_BATCH_*_SIZE` |
| `First fragment received without the start marker` / `Reliable message dropped because it is out of order` | IP fragments reordered by `fq_codel` on `rpmsg0` | Keep the IPC default batch size of 450 B |
| `Function called without core lock` assertion in `sys_arch.c` | Direct lwIP internal calls without `LOCK_TCPIP_CORE()` | `udp_multicast_lwip.c` wraps `netif_find()` with core lock — already fixed; do not call lwIP internals without the lock |
| `ping 192.168.200.1` → Destination Host Unreachable | `rpmsg0` has no address or is down | Confirm `rpmsg0` has its IP and is up |
| Peer not ready after 15 s | Linux never sent first frame | Check `ip link set rpmsg0 up`; verify `ip addr` on `rpmsg0`; try `ping 192.168.200.1` from Linux |
| Large zenoh messages dropped | MTU mismatch, or payload > `FRAG_MAX_SIZE` (4096 B incl. headers) | Confirm `rpmsg_net.ko` (512-byte VRING, 478-byte MTU); raise `-DFRAG_MAX_SIZE` for bigger payloads |
| Linker: undefined `enet_cpsw` symbols in IPC mode | Old build directory used | Reconfigure with `-DZENOH_TI_AM67A_IPC=ON` in a fresh build dir |
