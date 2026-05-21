# FreeModbus TI 2833x Code Wiki

## 项目概述

FreeModbus TI 2833x 是 FreeModbus 协议栈在 Texas Instruments TMS320 F2833x DSP 平台上的移植版本。该项目提供了一个轻量级、可移植的 Modbus 从站协议实现，支持 RTU、ASCII 和 TCP 三种传输模式。

**项目特点：**
- 支持 Modbus RTU、ASCII 和 TCP 协议
- 可配置的功能码支持
- 事件驱动的状态机设计
- 硬件抽象层设计，便于平台移植
- 适用于资源受限的嵌入式系统

---

## 项目架构

### 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                      应用层 (Application)                       │
│  main.c | 用户应用 | 寄存器回调函数                              │
├─────────────────────────────────────────────────────────────────┤
│                    Modbus 协议核心层                            │
│  mb.c | 状态管理 | 事件处理 | 功能码分发                         │
├─────────────────────────────────────────────────────────────────┤
│                    传输模式层 (Transport)                       │
│  RTU (mbrtu.c) | ASCII (mbascii.c) | TCP (mbtcp.c)             │
├─────────────────────────────────────────────────────────────────┤
│                    功能码处理层 (Functions)                     │
│  Coils | Discrete Inputs | Holding Registers | Input Registers  │
├─────────────────────────────────────────────────────────────────┤
│                      平台移植层 (Port)                          │
│  Serial | Timer | Event                                        │
├─────────────────────────────────────────────────────────────────┤
│                    TI F2833x 硬件平台                           │
└─────────────────────────────────────────────────────────────────┘
```

### 目录结构

| 目录/文件 | 描述 |
|-----------|------|
| `modbus/` | Modbus 协议核心实现 |
| `modbus/ascii/` | ASCII 传输模式实现 |
| `modbus/functions/` | Modbus 功能码处理函数 |
| `modbus/include/` | 核心头文件 |
| `modbus/rtu/` | RTU 传输模式实现 |
| `modbus/tcp/` | TCP 传输模式实现 |
| `modbus/mb.c` | 协议栈主入口 |
| `port/` | TI F2833x 平台移植层 |
| `main.c` | 演示应用入口 |

---

## 核心模块说明

### 1. 协议核心模块

#### 1.1 主入口文件 [mb.c](file:///workspace/modbus/mb.c)

**核心职责：**
- 协议栈初始化与状态管理
- 事件循环处理
- 功能码分发

**关键函数：**

| 函数名 | 功能描述 |
|--------|----------|
| `eMBInit()` | 初始化 Modbus 协议栈（RTU/ASCII模式） |
| `eMBTCPInit()` | 初始化 Modbus TCP 协议栈 |
| `eMBEnable()` | 启用协议栈 |
| `eMBDisable()` | 禁用协议栈 |
| `eMBPoll()` | 主轮询循环，处理事件 |
| `eMBRegisterCB()` | 注册自定义功能码处理器 |

**状态机：**
```
STATE_NOT_INITIALIZED → STATE_DISABLED → STATE_ENABLED
                          ↑               ↓
                          └──── eMBDisable() ────┘
```

#### 1.2 配置文件 [mbconfig.h](file:///workspace/modbus/include/mbconfig.h)

**配置选项：**

| 配置宏 | 默认值 | 描述 |
|--------|--------|------|
| `MB_RTU_ENABLED` | 1 | 启用 RTU 模式 |
| `MB_ASCII_ENABLED` | 0 | 启用 ASCII 模式 |
| `MB_TCP_ENABLED` | 0 | 启用 TCP 模式 |
| `MB_FUNC_HANDLERS_MAX` | 16 | 最大功能码处理器数 |
| `MB_FUNC_READ_COILS_ENABLED` | 1 | 启用读线圈功能 |
| `MB_FUNC_READ_DISCRETE_INPUTS_ENABLED` | 1 | 启用读离散输入功能 |
| `MB_FUNC_READ_HOLDING_ENABLED` | 1 | 启用读保持寄存器功能 |
| `MB_FUNC_READ_INPUT_ENABLED` | 1 | 启用读输入寄存器功能 |
| `MB_FUNC_WRITE_COIL_ENABLED` | 1 | 启用写单个线圈功能 |
| `MB_FUNC_WRITE_MULTIPLE_COILS_ENABLED` | 1 | 启用写多个线圈功能 |
| `MB_FUNC_WRITE_HOLDING_ENABLED` | 1 | 启用写单个寄存器功能 |
| `MB_FUNC_WRITE_MULTIPLE_HOLDING_ENABLED` | 1 | 启用写多个寄存器功能 |
| `MB_FUNC_READWRITE_HOLDING_ENABLED` | 1 | 启用读写寄存器功能 |

---

### 2. 传输模式模块

#### 2.1 RTU 模式 [mbrtu.c/h](file:///workspace/modbus/rtu/mbrtu.h)

**RTU（Remote Terminal Unit）** 是 Modbus 串行通信的高效模式，使用二进制编码。

**关键函数：**

| 函数名 | 功能描述 |
|--------|----------|
| `eMBRTUInit()` | 初始化 RTU 模式 |
| `eMBRTUStart()` | 启动 RTU 接收器/发送器 |
| `eMBRTUStop()` | 停止 RTU 接收器/发送器 |
| `eMBRTUReceive()` | 接收 RTU 帧 |
| `eMBRTUSend()` | 发送 RTU 帧 |
| `xMBRTUReceiveFSM()` | 接收状态机 |
| `xMBRTUTransmitFSM()` | 发送状态机 |
| `xMBRTUTimerT35Expired()` | T3.5 超时处理 |

**RTU 帧格式：**
```
+-----------+---------------+----------------------------+--------+
| Address   | Function Code | Data                       | CRC    |
| (1 byte)  |  (1 byte)     | (N bytes)                  | (2 bytes)
+-----------+---------------+----------------------------+--------+
```

#### 2.2 ASCII 模式 [mbascii.c/h](file:///workspace/modbus/ascii/mbascii.h)

**ASCII 模式** 使用 ASCII 字符编码，每个字节转换为两个 ASCII 字符。

**关键函数：**

| 函数名 | 功能描述 |
|--------|----------|
| `eMBASCIIInit()` | 初始化 ASCII 模式 |
| `eMBASCIIStart()` | 启动 ASCII 接收器/发送器 |
| `eMBASCIIStop()` | 停止 ASCII 接收器/发送器 |
| `eMBASCIIReceive()` | 接收 ASCII 帧 |
| `eMBASCIISend()` | 发送 ASCII 帧 |

#### 2.3 TCP 模式 [mbtcp.c/h](file:///workspace/modbus/tcp/mbtcp.h)

**TCP 模式** 使用 TCP/IP 协议进行通信，默认端口 502。

---

### 3. 功能码处理模块

#### 3.1 功能码定义 [mbproto.h](file:///workspace/modbus/include/mbproto.h)

| 功能码 | 名称 | 描述 |
|--------|------|------|
| 0x01 | Read Coils | 读取线圈状态 |
| 0x02 | Read Discrete Inputs | 读取离散输入 |
| 0x03 | Read Holding Registers | 读取保持寄存器 |
| 0x04 | Read Input Registers | 读取输入寄存器 |
| 0x05 | Write Single Coil | 写入单个线圈 |
| 0x06 | Write Single Register | 写入单个寄存器 |
| 0x07 | Read Exception Status | 读取异常状态 |
| 0x08 | Diagnostic | 诊断功能 |
| 0x0B | Get Com Event Counter | 获取通信事件计数器 |
| 0x0C | Get Com Event Log | 获取通信事件日志 |
| 0x0F | Write Multiple Coils | 写入多个线圈 |
| 0x10 | Write Multiple Registers | 写入多个寄存器 |
| 0x17 | Report Slave ID | 报告从站ID |
| 0x16 | Read/Write Multiple Registers | 读写多个寄存器 |

#### 3.2 功能码实现文件

| 文件 | 功能码 |
|------|--------|
| `mbfunccoils.c` | 0x01, 0x05, 0x0F |
| `mbfuncdisc.c` | 0x02 |
| `mbfuncholding.c` | 0x03, 0x06, 0x10, 0x16 |
| `mbfuncinput.c` | 0x04 |
| `mbfuncother.c` | 0x17 |
| `mbfuncdiag.c` | 0x07, 0x08, 0x0B, 0x0C |

---

### 4. 平台移植层 [port/](file:///workspace/port/)

#### 4.1 端口抽象接口 [mbport.h](file:///workspace/modbus/include/mbport.h)

**事件接口：**
```c
BOOL xMBPortEventInit( void );
BOOL xMBPortEventPost( eMBEventType eEvent );
BOOL xMBPortEventGet( eMBEventType * eEvent );
```

**串口接口：**
```c
BOOL xMBPortSerialInit( UCHAR ucPort, ULONG ulBaudRate, UCHAR ucDataBits, eMBParity eParity );
void vMBPortSerialEnable( BOOL xRxEnable, BOOL xTxEnable );
BOOL xMBPortSerialGetByte( CHAR * pucByte );
BOOL xMBPortSerialPutByte( CHAR ucByte );
```

**定时器接口：**
```c
BOOL xMBPortTimersInit( USHORT usTimeOut50us );
void vMBPortTimersEnable( void );
void vMBPortTimersDisable( void );
```

#### 4.2 TI F2833x 移植实现

| 文件 | 功能描述 |
|------|----------|
| `port.h` | 平台类型定义和临界区保护 |
| `portserial.c` | 串口驱动实现（基于 SCI） |
| `porttimer.c` | 定时器驱动实现 |
| `portevent.c` | 事件队列实现 |

---

## 数据类型与枚举

### 核心枚举类型

#### eMBMode [mb.h](file:///workspace/modbus/include/mb.h#L85-L90)

```c
typedef enum {
    MB_RTU,      /* RTU 传输模式 */
    MB_ASCII,    /* ASCII 传输模式 */
    MB_TCP       /* TCP 传输模式 */
} eMBMode;
```

#### eMBErrorCode [mb.h](file:///workspace/modbus/include/mb.h#L112-L122)

```c
typedef enum {
    MB_ENOERR,       /* 无错误 */
    MB_ENOREG,       /* 非法寄存器地址 */
    MB_EINVAL,       /* 非法参数 */
    MB_EPORTERR,     /* 移植层错误 */
    MB_ENORES,       /* 资源不足 */
    MB_EIO,          /* I/O 错误 */
    MB_EILLSTATE,    /* 非法状态 */
    MB_ETIMEDOUT     /* 超时错误 */
} eMBErrorCode;
```

#### eMBEventType [mbport.h](file:///workspace/modbus/include/mbport.h#L41-L46)

```c
typedef enum {
    EV_READY,          /* 启动完成 */
    EV_FRAME_RECEIVED, /* 帧接收完成 */
    EV_EXECUTE,        /* 执行功能码 */
    EV_FRAME_SENT      /* 帧发送完成 */
} eMBEventType;
```

#### eMBException [mbproto.h](file:///workspace/modbus/include/mbproto.h#L58-L70)

```c
typedef enum {
    MB_EX_NONE = 0x00,              /* 无异常 */
    MB_EX_ILLEGAL_FUNCTION = 0x01,  /* 非法功能码 */
    MB_EX_ILLEGAL_DATA_ADDRESS = 0x02, /* 非法数据地址 */
    MB_EX_ILLEGAL_DATA_VALUE = 0x03,   /* 非法数据值 */
    MB_EX_SLAVE_DEVICE_FAILURE = 0x04, /* 从站设备故障 */
    MB_EX_ACKNOWLEDGE = 0x05,      /* 确认 */
    MB_EX_SLAVE_BUSY = 0x06,       /* 从站忙 */
    MB_EX_MEMORY_PARITY_ERROR = 0x08, /* 内存奇偶校验错误 */
    MB_EX_GATEWAY_PATH_FAILED = 0x0A, /* 网关路径失败 */
    MB_EX_GATEWAY_TGT_FAILED = 0x0B   /* 网关目标失败 */
} eMBException;
```

### 回调函数类型

#### 寄存器回调函数 [mb.h](file:///workspace/modbus/include/mb.h#L287-L412)

应用层必须实现以下回调函数来处理寄存器访问：

| 回调函数 | 功能描述 |
|----------|----------|
| `eMBRegInputCB()` | 输入寄存器读写回调 |
| `eMBRegHoldingCB()` | 保持寄存器读写回调 |
| `eMBRegCoilsCB()` | 线圈读写回调 |
| `eMBRegDiscreteCB()` | 离散输入读写回调 |

---

## 协议栈工作流程

### 初始化流程

```
1. eMBInit() / eMBTCPInit()
       ↓
2. 根据模式初始化对应传输层 (RTU/ASCII/TCP)
       ↓
3. 初始化事件系统 xMBPortEventInit()
       ↓
4. 状态变为 STATE_DISABLED
       ↓
5. eMBEnable() → 启动收发器 → 状态变为 STATE_ENABLED
```

### 主轮询循环 [eMBPoll()](file:///workspace/modbus/mb.c#L331-L411)

```
eMBPoll() 执行流程:
┌─────────────────────────────────────────┐
│ 检查状态是否为 STATE_ENABLED           │
│    ↓ 否 → 返回 MB_EILLSTATE            │
│ 是                                    │
│    ↓                                  │
│ xMBPortEventGet(&eEvent)              │
│    ↓                                  │
│ EV_FRAME_RECEIVED → 解析帧地址         │
│    ↓                                  │
│ 地址匹配 → 投递 EV_EXECUTE 事件        │
│    ↓                                  │
│ EV_EXECUTE → 根据功能码分发处理        │
│    ↓                                  │
│ 执行功能码处理器 → 构建响应帧          │
│    ↓                                  │
│ 发送响应帧 (非广播地址)                │
└─────────────────────────────────────────┘
```

---

## 应用开发指南

### 基本使用流程

```c
// 1. 初始化协议栈 (RTU模式, 从站地址0x01, 端口0, 9600波特率, 无奇偶校验)
eMBErrorCode eStatus = eMBInit( MB_RTU, 0x01, 0, 9600, MB_PAR_NONE );

// 2. 启用协议栈
eStatus = eMBEnable();

// 3. 主循环轮询
for( ;; ) {
    eMBPoll();
    // 用户应用逻辑
}
```

### 实现寄存器回调

```c
// 输入寄存器回调示例
eMBErrorCode eMBRegInputCB( UCHAR * pucRegBuffer, USHORT usAddress, USHORT usNRegs ) {
    eMBErrorCode eStatus = MB_ENOERR;
    if( (usAddress >= REG_INPUT_START) && 
        (usAddress + usNRegs <= REG_INPUT_START + REG_INPUT_NREGS) ) {
        // 将寄存器值写入 pucRegBuffer
        // 每个寄存器占2字节，高字节在前
        *pucRegBuffer++ = (UCHAR)(usRegInputBuf[i] >> 8);
        *pucRegBuffer++ = (UCHAR)(usRegInputBuf[i] & 0xFF);
    } else {
        eStatus = MB_ENOREG;
    }
    return eStatus;
}
```

---

## 依赖关系

### 头文件依赖层次

```
main.c
    ├── mb.h              // 协议栈核心接口
    │     ├── port.h      // 平台类型定义
    │     ├── mbport.h    // 移植层接口
    │     └── mbproto.h   // 协议常量定义
    └── mbport.h          // 移植层接口
```

### 模块依赖关系

```
mb.c (核心)
    ├── mbframe.h         // 帧格式定义
    ├── mbfunc.h          // 功能码处理器声明
    ├── mbrtu.h           // RTU模式 (条件编译)
    ├── mbascii.h         // ASCII模式 (条件编译)
    └── mbtcp.h           // TCP模式 (条件编译)

mbrtu.c
    ├── mbcrc.h           // CRC计算
    └── mbport.h          // 移植层接口

functions/*.c
    ├── mbfunc.h          // 功能码声明
    ├── mbutils.h         // 位操作工具函数
    └── mbproto.h         // 协议常量
```

---

## 项目构建与运行

### 开发环境

- **IDE**: Code Composer Studio v5+
- **目标平台**: TI TMS320 F2833x DSP
- **编译器**: TI C/C++ Compiler for C2000

### 项目导入

1. 打开 Code Composer Studio
2. 选择 `File > Import > Code Composer Studio > CCS Projects`
3. 浏览到项目目录，选择导入

### 配置选项

在 `mbconfig.h` 中配置：
- 选择传输模式（RTU/ASCII/TCP）
- 启用/禁用功能码
- 调整缓冲区大小

### 测试模式

`main.c` 支持三种测试模式：

| 测试宏 | 功能 |
|--------|------|
| `TEST_RX` | 测试串口接收 |
| `TEST_TX` | 测试串口发送 |
| `TEST_TIMER` | 测试定时器 |
| `NO_TEST` | 正常 Modbus 从站模式 |

---

## 附录

### Modbus 地址范围

| 寄存器类型 | 地址范围 | 说明 |
|-----------|----------|------|
| Coils | 00001-09999 | 可读写 |
| Discrete Inputs | 10001-19999 | 只读 |
| Input Registers | 30001-39999 | 只读 |
| Holding Registers | 40001-49999 | 可读写 |

### 时间参数

| 参数 | 说明 |
|------|------|
| T3.5 | RTU 帧间隔时间 = 3.5 * 字符时间 |
| T1S | ASCII 字符超时时间 |

### 错误码速查表

| 错误码 | 含义 | 处理建议 |
|--------|------|----------|
| MB_ENOERR | 成功 | - |
| MB_ENOREG | 非法寄存器地址 | 检查寄存器地址范围 |
| MB_EINVAL | 非法参数 | 检查输入参数 |
| MB_EPORTERR | 移植层错误 | 检查硬件驱动 |
| MB_ENORES | 资源不足 | 增加 MB_FUNC_HANDLERS_MAX |
| MB_EIO | I/O 错误 | 检查串口/网络连接 |
| MB_EILLSTATE | 非法状态 | 检查调用顺序 |
| MB_ETIMEDOUT | 超时 | 检查通信链路 |
