# FreeModbus TI F2833x 项目 Code Wiki

## 1. 项目概述

### 1.1 项目简介
这是一个 **FreeModbus** 协议栈针对 **TI TMS320 F2833x DSP** 芯片的移植项目。FreeModbus 是一个开源的 Modbus 协议实现库，支持 Modbus ASCII、RTU 和 TCP 三种传输方式。该项目允许您在 TI F2833x DSP 上快速实现 Modbus 从站功能。

### 1.2 主要特性
- 支持 Modbus RTU 模式（ASCII 和 TCP 模式可配置）
- 完整的功能码实现（读输入寄存器、读保持寄存器、写单个/多个寄存器等）
- 针对 TI F2833x 优化的硬件移植层
- Code Composer Studio (CCS) 项目支持
- 可配置的协议功能

### 1.3 项目结构
```
/workspace/
├── modbus/               # FreeModbus 核心库
│   ├── ascii/            # Modbus ASCII 实现
│   ├── functions/        # Modbus 功能码实现
│   ├── include/          # 头文件
│   ├── rtu/              # Modbus RTU 实现
│   ├── tcp/              # Modbus TCP 实现
│   └── mb.c              # 核心协议控制逻辑
├── port/                 # 移植层（针对 TI F2833x）
│   ├── port.h            # 端口配置和类型定义
│   ├── portevent.c       # 事件处理
│   ├── portserial.c      # 串口实现
│   └── porttimer.c       # 定时器实现
├── main.c                # 示例应用程序
└── README.md             # 项目说明
```

---

## 2. 整体架构

### 2.1 架构层次
项目采用清晰的分层架构，从下到上依次为：

```
+-----------------------------+
|      应用层 (main.c)        |  用户应用，实现寄存器回调
+-----------------------------+
|   Modbus 协议核心层         |  协议处理、帧解析、功能码处理
+-----------------------------+
|   传输层 (RTU/ASCII/TCP)    |  数据帧格式化、CRC/LRC校验
+-----------------------------+
|      移植层 (port/)         |  硬件抽象：串口、定时器、事件
+-----------------------------+
|      硬件层 (TI F2833x)     |  实际硬件外设
+-----------------------------+
```

### 2.2 数据流向
1. **接收数据流程**：
   串口硬件 → 中断处理 → RTU层帧接收 → 核心协议层 → 功能码处理 → 应用层回调

2. **发送数据流程**：
   应用层数据 → 功能码处理 → 核心协议层 → RTU层帧发送 → 串口硬件

---

## 3. 主要模块职责

### 3.1 协议核心层 (modbus/mb.c)

**职责**：
- 管理协议栈状态机（初始化、启用、禁用）
- 协调各模块之间的交互
- 处理 Modbus 事件循环
- 管理功能码处理函数表

**关键函数**：
- [`eMBInit()`](file:///workspace/modbus/mb.c#L130) - 初始化 Modbus 协议栈
- [`eMBEnable()`](file:///workspace/modbus/mb.c#L292) - 启用协议处理
- [`eMBDisable()`](file:///workspace/modbus/mb.c#L310) - 禁用协议处理
- [`eMBPoll()`](file:///workspace/modbus/mb.c#L332) - 主事件循环函数，必须定期调用

### 3.2 传输层 (modbus/rtu/, modbus/ascii/, modbus/tcp/)

#### RTU 传输模块 (modbus/rtu/)
**职责**：
- RTU 帧格式化与解析
- CRC 校验计算与验证
- 处理 RTU 特有的时序要求（T3.5 字符超时）

**关键文件**：
- [`mbrtu.h`](file:///workspace/modbus/rtu/mbrtu.h) - RTU 模块接口
- [`mbrtu.c`](file:///workspace/modbus/rtu/mbrtu.c) - RTU 实现
- [`mbcrc.c/h`](file:///workspace/modbus/rtu/mbcrc.h) - CRC16 校验

#### ASCII 传输模块 (modbus/ascii/)
**职责**：
- ASCII 帧格式化与解析
- LRC 校验计算与验证

#### TCP 传输模块 (modbus/tcp/)
**职责**：
- Modbus TCP 帧处理
- MBAP 头封装/解封

### 3.3 功能码处理层 (modbus/functions/)

**职责**：
- 实现各个 Modbus 功能码
- 与应用层回调交互
- 处理异常响应

**功能码列表**（可在 mbconfig.h 中启用/禁用）：
- 0x01 - 读线圈 (Read Coils)
- 0x02 - 读离散输入 (Read Discrete Inputs)
- 0x03 - 读保持寄存器 (Read Holding Registers)
- 0x04 - 读输入寄存器 (Read Input Registers)
- 0x05 - 写单个线圈 (Write Single Coil)
- 0x06 - 写单个寄存器 (Write Single Register)
- 0x0F - 写多个线圈 (Write Multiple Coils)
- 0x10 - 写多个寄存器 (Write Multiple Registers)
- 0x17 - 读/写多个寄存器 (Read/Write Multiple Registers)

**关键文件**：
- [`mbfunccoils.c`](file:///workspace/modbus/functions/mbfunccoils.c) - 线圈功能
- [`mbfuncinput.c`](file:///workspace/modbus/functions/mbfuncinput.c) - 输入寄存器功能
- [`mbfuncholding.c`](file:///workspace/modbus/functions/mbfuncholding.c) - 保持寄存器功能
- [`mbfuncdisc.c`](file:///workspace/modbus/functions/mbfuncdisc.c) - 离散输入功能
- [`mbutils.c`](file:///workspace/modbus/functions/mbutils.c) - 工具函数

### 3.4 移植层 (port/)

移植层负责将协议栈与具体硬件连接，是平台相关的代码。

#### 类型定义 (port/port.h)
**职责**：
- 定义平台相关的基本数据类型
- 实现临界区保护（中断禁用/启用）
- 包含 TI F2833x 的设备头文件

**关键宏**：
- `ENTER_CRITICAL_SECTION()` - 进入临界区，禁用中断
- `EXIT_CRITICAL_SECTION()` - 退出临界区，启用中断
- 类型别名：`UCHAR`, `USHORT`, `ULONG`, `BOOL` 等

#### 串口驱动 (port/portserial.c)
**职责**：
- 初始化 SCI (UART) 外设
- 发送/接收字节
- 管理收发中断
- 配置波特率、数据位、校验位

**关键函数**：
- [`xMBPortSerialInit()`](file:///workspace/port/portserial.c#L64) - 初始化串口
- [`vMBPortSerialEnable()`](file:///workspace/port/portserial.c#L34) - 启用/禁用收发
- [`xMBPortSerialPutByte()`](file:///workspace/port/portserial.c#L131) - 发送单字节
- [`xMBPortSerialGetByte()`](file:///workspace/port/portserial.c#L141) - 接收单字节
- `prvvUARTTxReadyISR()` - 发送中断处理
- `prvvUARTRxISR()` - 接收中断处理

**硬件配置**：
- 使用 SCI-A 外设
- 支持 100MHz 和 150MHz 系统时钟
- 默认波特率 9600（可配置）

#### 定时器驱动 (port/porttimer.c)
**职责**：
- 初始化硬件定时器
- 提供 Modbus RTU 需要的定时功能（T1.5、T3.5）
- 管理定时器中断

#### 事件队列 (port/portevent.c)
**职责**：
- 提供事件队列机制
- 用于在中断和主循环之间传递事件

**事件类型**：
- `EV_READY` - 就绪
- `EV_FRAME_RECEIVED` - 帧接收完成
- `EV_EXECUTE` - 执行功能码
- `EV_FRAME_SENT` - 帧发送完成

---

## 4. 关键类与函数说明

### 4.1 核心 API 函数

#### eMBInit()
```c
eMBErrorCode eMBInit(eMBMode eMode, UCHAR ucSlaveAddress, 
                     UCHAR ucPort, ULONG ulBaudRate, eMBParity eParity);
```
**功能**：初始化 Modbus 协议栈
- `eMode`：传输模式（`MB_RTU`, `MB_ASCII`, `MB_TCP`）
- `ucSlaveAddress`：从站地址（1-247）
- `ucPort`：端口号（移植层使用）
- `ulBaudRate`：波特率
- `eParity`：校验方式（`MB_PAR_NONE`, `MB_PAR_ODD`, `MB_PAR_EVEN`）
- **返回值**：错误码

#### eMBEnable()
```c
eMBErrorCode eMBEnable(void);
```
**功能**：启用协议栈，开始接收和处理 Modbus 帧

#### eMBDisable()
```c
eMBErrorCode eMBDisable(void);
```
**功能**：禁用协议栈，停止处理

#### eMBPoll()
```c
eMBErrorCode eMBPoll(void);
```
**功能**：主事件循环函数，必须在主循环中持续调用。此函数会：
- 检查事件队列
- 处理接收到的帧
- 执行相应的功能码
- 发送响应

### 4.2 应用层回调函数

应用程序必须实现以下回调函数，协议栈通过这些回调访问实际的寄存器/线圈数据。

#### eMBRegInputCB() - 读输入寄存器
```c
eMBErrorCode eMBRegInputCB(UCHAR * pucRegBuffer, USHORT usAddress, 
                           USHORT usNRegs);
```
**功能**：提供输入寄存器（只读）的数据
- `pucRegBuffer`：输出缓冲区，用于存放寄存器值（高字节在前）
- `usAddress`：起始寄存器地址
- `usNRegs`：要读取的寄存器数量
- **返回值**：错误码，`MB_ENOERR` 表示成功

#### eMBRegHoldingCB() - 读/写保持寄存器
```c
eMBErrorCode eMBRegHoldingCB(UCHAR * pucRegBuffer, USHORT usAddress, 
                             USHORT usNRegs, eMBRegisterMode eMode);
```
**功能**：读写保持寄存器（可读写）
- `eMode`：操作模式，`MB_REG_READ` 或 `MB_REG_WRITE`

#### eMBRegCoilsCB() - 读/写线圈
```c
eMBErrorCode eMBRegCoilsCB(UCHAR * pucRegBuffer, USHORT usAddress, 
                           USHORT usNCoils, eMBRegisterMode eMode);
```
**功能**：读写线圈（位操作）

#### eMBRegDiscreteCB() - 读离散输入
```c
eMBErrorCode eMBRegDiscreteCB(UCHAR * pucRegBuffer, USHORT usAddress, 
                              USHORT usNDiscrete);
```
**功能**：读取离散输入（只读位）

---

## 5. 配置选项

配置文件位于 [`modbus/include/mbconfig.h`](file:///workspace/modbus/include/mbconfig.h)

### 5.1 传输模式配置
```c
#define MB_ASCII_ENABLED         (0)    // 禁用 ASCII
#define MB_RTU_ENABLED           (1)    // 启用 RTU（默认）
#define MB_TCP_ENABLED           (0)    // 禁用 TCP
```

### 5.2 功能码启用配置
```c
#define MB_FUNC_READ_INPUT_ENABLED              (1)
#define MB_FUNC_READ_HOLDING_ENABLED            (1)
#define MB_FUNC_WRITE_HOLDING_ENABLED           (1)
#define MB_FUNC_WRITE_MULTIPLE_HOLDING_ENABLED  (1)
#define MB_FUNC_READ_COILS_ENABLED              (1)
#define MB_FUNC_WRITE_COIL_ENABLED              (1)
#define MB_FUNC_WRITE_MULTIPLE_COILS_ENABLED    (1)
#define MB_FUNC_READ_DISCRETE_INPUTS_ENABLED    (1)
#define MB_FUNC_READWRITE_HOLDING_ENABLED       (1)
```
将不需要的功能码设置为 0 可以减小代码体积。

### 5.3 其他配置
```c
#define MB_FUNC_HANDLERS_MAX        (16)   // 最大功能码处理器数量
#define MB_ASCII_TIMEOUT_SEC        (1)    // ASCII 超时时间（秒）
```

---

## 6. 依赖关系

### 6.1 外部依赖
- **TI DSP/BIOS 或裸机运行环境**
- **Code Composer Studio (CCS)** - 用于编译和调试
- **TI F2833x 设备支持库** (`DSP28x_Project.h`)

### 6.2 内部模块依赖
```
main.c
  ↓
mb.h (核心 API)
  ↓
  ├─ mbconfig.h (配置)
  ├─ mbport.h (移植层接口)
  ├─ mbproto.h (协议常量)
  ├─ mbframe.h (帧处理)
  └─ mbfunc.h (功能码)
       ↓
  传输层 (rtu/ascii/tcp)
       ↓
  移植层 (port/)
       ↓
  硬件 (F2833x)
```

---

## 7. 项目运行方式

### 7.1 快速开始

#### 步骤 1：配置硬件
在 [`main.c`](file:///workspace/main.c) 中：
- 配置系统时钟（`InitSysCtrl()`）
- 配置 GPIO（`InitSciGpio()`）
- 配置 PIE 向量表

#### 步骤 2：初始化 Modbus
```c
// 初始化 RTU 模式，从站地址 1，端口 0，波特率 9600，无校验
eStatus = eMBInit(MB_RTU, 0x01, 0, 9600, MB_PAR_NONE);
```

#### 步骤 3：启用协议栈
```c
eStatus = eMBEnable();
```

#### 步骤 4：主循环中轮询
```c
for (;;) {
    eMBPoll();  // 必须持续调用
    // 您的其他应用代码
}
```

#### 步骤 5：实现回调函数
实现四个寄存器回调函数，连接您的实际数据。

### 7.2 测试模式

在 [`main.c`](file:///workspace/main.c) 中提供了几种测试模式：
- `TEST_RX` - 测试串口接收
- `TEST_TX` - 测试串口发送
- `TEST_TIMER` - 测试定时器
- `NO_TEST` - 正常运行模式（默认）

---

## 8. 常见用法示例

### 8.1 基本应用示例
参考 [`main.c`](file:///workspace/main.c) 中的代码：

```c
// 定义输入寄存器缓冲区
#define REG_INPUT_START  1000
#define REG_INPUT_NREGS  4
static USHORT usRegInputBuf[REG_INPUT_NREGS];

// 输入寄存器回调实现
eMBErrorCode eMBRegInputCB(UCHAR * pucRegBuffer, USHORT usAddress, 
                           USHORT usNRegs) {
    eMBErrorCode eStatus = MB_ENOERR;
    int iRegIndex;
    
    if ((usAddress >= REG_INPUT_START) && 
        (usAddress + usNRegs <= REG_INPUT_START + REG_INPUT_NREGS)) {
        iRegIndex = (int)(usAddress - usRegInputStart);
        while (usNRegs > 0) {
            *pucRegBuffer++ = (UCHAR)(usRegInputBuf[iRegIndex] >> 8);
            *pucRegBuffer++ = (UCHAR)(usRegInputBuf[iRegIndex] & 0xFF);
            iRegIndex++;
            usNRegs--;
        }
    } else {
        eStatus = MB_ENOREG;
    }
    return eStatus;
}
```

### 8.2 自定义功能码

可以使用 `eMBRegisterCB()` 注册自定义功能码：

```c
eMBErrorCode eMBRegisterCB(UCHAR ucFunctionCode, 
                           pxMBFunctionHandler pxHandler);
```

---

## 9. 错误码说明

| 错误码 | 说明 |
|--------|------|
| `MB_ENOERR` | 无错误，成功 |
| `MB_ENOREG` | 非法寄存器地址 |
| `MB_EINVAL` | 非法参数 |
| `MB_EPORTERR` | 移植层错误 |
| `MB_ENORES` | 资源不足 |
| `MB_EIO` | I/O 错误 |
| `MB_EILLSTATE` | 协议栈处于非法状态 |
| `MB_ETIMEDOUT` | 超时错误 |

---

## 10. 移植到其他 TI DSP 的注意事项

如果需要将此代码移植到其他 TI DSP 芯片，需要修改以下内容：

1. **port/port.h** - 更新设备头文件包含
2. **port/portserial.c** - 修改 SCI 初始化代码以适应新芯片
3. **port/porttimer.c** - 修改定时器配置
4. **main.c** - 更新系统初始化代码

---

## 11. 许可证信息

FreeModbus 采用 BSD 许可证，详细信息请参考源文件中的版权声明。

---

*文档生成时间：2026-05-21*
