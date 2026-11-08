# SAE J1939 协议库

这是一个使用 C 实现的 SAE J1939 协议库，提供 CAN 标识符/PGN 处理、单帧消息收发以及 J1939 传输协议（TP）的 BAM 和连接模式（RTS/CTS）多帧消息处理。协议通过用户提供的发送、接收和时钟回调对接底层 CAN 驱动。

> 当前仓库包含协议静态库和虚拟总线测试代码，不包含通用硬件 CAN 驱动。接入目标硬件前，需要在应用中实现底层回调。

## 功能概览

- C API，可由 C 和 C++ 代码调用。
- 支持由配置的 `J1939_SIZE_DATAFIELD` 指定的数据域长度；默认配置为 8 字节。
- 提供动态长度 PDU 和固定长度 SPDU 两种消息类型。
- 对大于单帧数据域的 PDU 执行 BAM 或 RTS/CTS 传输。
- 使用接收回调交付完整的单帧或重组后的多帧消息。
- 提供虚拟 CAN 总线示例，便于在无硬件环境下测试协议流程。

## 构建和运行测试

依赖 CMake 3.5.1 或更新版本，以及支持 C++17 的编译器。

```sh
cmake -S . -B build
cmake --build build
./build/test/test
```

顶层 CMake 会构建 `j1939` 静态库和使用虚拟总线的测试程序。测试入口位于 [`test/main.cpp`](test/main.cpp)，虚拟总线实现位于 [`test/j1939_virtual.cpp`](test/j1939_virtual.cpp)。

## 集成

将 [`src/j1939.c`](src/j1939.c)、[`src/j1939.h`](src/j1939.h) 和 [`src/j1939_types.h`](src/j1939_types.h) 加入工程，或者使用 CMake 构建 `j1939` 静态库并链接到应用。头文件包含 `j1939_config.h`，请将你的配置头文件所在目录加入 include path。仓库根目录的 [`j1939.h`](j1939.h) 是对 `src/j1939.h` 的转发头文件。

### 配置底层接口

通过 `j1939_config_t` 提供应用的设备地址、底层回调和端口上下文：

| 配置项 | 说明 |
| --- | --- |
| `self_address` | 本地 J1939 源地址 |
| `recv_cb` | 收到单帧或重组完成的多帧消息时调用 |
| `timeout_cb` | 超时回调配置项；当前实现尚未调用此回调 |
| `send` | 发送固定长度 CAN PDU |
| `read` | 读取固定长度 CAN PDU |
| `tick` | 获取递增的时钟计数，用于传输协议超时管理 |
| `port` | 传递给上述回调的底层端口上下文 |

`send` 和 `read` 的回调应返回 `j1939_status_t`；`tick` 应返回递增的毫秒计数。`j1939_port_t` 是不完整类型，库不定义端口结构，应用可将自己的驱动上下文通过 `port` 传给回调。

```c
#include "j1939.h"

/* 由应用实现，声明需与 j1939_config_t 中的回调类型一致。 */
static void on_receive(j1939_port_t *port, const j1939_pdu_t *msg);
static void on_timeout(j1939_port_t *port, const j1939_pdu_t *msg);
static j1939_status_t can_send(j1939_port_t *port,
                               const j1939_spdu_t *msg,
                               int timeout_ms);
static j1939_status_t can_read(j1939_port_t *port,
                               j1939_spdu_t *msg,
                               int timeout_ms);
static uint32_t get_tick(j1939_port_t *port);

j1939_t *create_j1939_node(j1939_port_t *can_port)
{
    j1939_config_t config = {
        .self_address = 0x00,
        .recv_cb = on_receive,
        .timeout_cb = on_timeout,
        .send = can_send,
        .read = can_read,
        .tick = get_tick,
        .port = can_port,
    };

    j1939_t *node = j1939_create(&config);
    return node;
}
```

底层回调负责实际收发 CAN 帧；协议实例通过 `port` 将上下文传回这些回调。`j1939_receive()` 读取并处理一帧，应用应按自身调度周期调用。处理多帧发送时，还需按协议流程调用 `j1939_tp_cm_transmit_manager()` 推进传输。

### 主要 API

声明见 [`src/j1939.h`](src/j1939.h)，数据类型和状态定义见 [`src/j1939_types.h`](src/j1939_types.h)。

| API | 说明 |
| --- | --- |
| `j1939_get_pgn()` / `j1939_set_pgn()` | 从 CAN ID 获取 PGN，或将 PGN 写入 CAN ID |
| `j1939_pdu_create()` / `j1939_pdu_delete()` | 创建或释放动态长度 PDU |
| `j1939_create()` / `j1939_delete()` | 创建或释放协议实例 |
| `j1939_transmit()` | 发送动态长度 PDU；大于单帧数据域时使用传输协议 |
| `j1939_transmit_static()` | 发送固定长度 SPDU |
| `j1939_receive()` | 读取并处理一帧，完整消息通过 `recv_cb` 交付 |
| `j1939_receive_static()` | 读取一帧到调用方提供的 SPDU |
| `j1939_tp_cm_transmit_manager()` | 推进传输协议发送状态 |
| `j1939_status()` | 查询协议实例是否空闲 |

`j1939_status_t` 的常用返回值包括 `J1939_OK`、`J1939_ERROR`、`J1939_TIMEOUT`、`J1939_BUSY` 和 `J1939_BLOCKED`。

## 配置

配置项在 [`config/j1939_config.h`](config/j1939_config.h) 中定义。集成时应按目标项目调整配置，并确保编译时包含该配置头文件。`J1939_SIZE_DATAFIELD` 默认为 `8`；虚拟总线宏和日志宏也在此文件中声明。当前仓库的默认配置启用了 `J1939_MOCK`，用于本地虚拟总线测试，不代表实际硬件驱动。

## 许可

本项目使用 Apache License 2.0，详见 [`LICENSE`](LICENSE)。

## 参考资料

1. 丁海涛、杨建森. [SAE J1939协议](http://blog.gitdns.org/2017/12/05/j1939-pctool/ourdev_509914(SAE-J1939).pdf), 2008-10-30.
2. Simma Software, Inc. [Understanding SAE J1939](https://www.simmasoftware.com/j1939-presentation.pdf), 2016-01-14.
3. 宋超超. [AUTOSAR架构的CAN通信配置之CANTP和J1939TP模块](https://neyzoter.cn/2020/01/15/AUTOSAR-Can-J1939TPandCANTP-Conf/), 2020-01-15.
