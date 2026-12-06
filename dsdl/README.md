# 迅蚁电调 DroneCAN DSDL 消息与签名校验

## 说明

`antwork/` 目录下的 `.uavcan` 文件是**迅蚁（Antwork）定义的 DroneCAN（UAVCAN v0）DSDL 消息文件**，用于飞控与电调之间的 CAN 通信。签名由类型全名（如 `antwork.esc.Throttle`）与字段定义共同决定，请直接使用`antwork` 目录名，不要修改。

状态上报 1150.Stat1 ～ 1154.Stat5 采用单帧传输，线上为 7 个有效字节加 1 个 DroneCAN 尾部字节（见协议文档 3.2 节）。

涉及多帧传输的消息，请使用 **DroneCAN 开源工具**（如 pydronecan 的 DSDL 编译工具）计算数字签名；也可以使用迅蚁提供的 `dsdl_signature_tool.py` 进行校验，两者的计算结果应当一致。`dsdl_signature_tool.py` 内置的签名算法即源自 pyuavcan（MIT 许可）。

## 目录结构

```text
Antwork_DroneCAN/
  dsdl/
    README.md                  ← 本说明
    dsdl_signature_tool.py     ← 迅蚁提供的签名校验工具（Python 3.6+，无第三方依赖）
    antwork/                   ← 根命名空间目录
      esc/
        Head.uavcan            ← 嵌套类型：通用指令内部协议头
        Thr.uavcan             ← 嵌套类型：单个电调的油门控制字
        999.Reply.uavcan       ← 通用指令应答（999，电调→飞控）：读取电调固件版本应答、固件升级各应答
        1000.Command.uavcan    ← 通用指令（1000，飞控→电调）：航灯控制/使能上报/频率设置/固件升级等
        1150.Stat1.uavcan      ← 状态上报一（单帧）
        1151.Stat2.uavcan      ← 状态上报二（单帧）
        1152.Stat3.uavcan      ← 状态上报三（单帧）
        1153.Stat4.uavcan      ← 状态上报四（单帧）
        1154.Stat5.uavcan      ← 状态上报五（单帧）
        1160.Throttle.uavcan   ← 油门控制指令（1160，飞控→电调，多帧）
```

## 使用方法

### 批量模式（推荐，无参数）

在本目录执行：

```powershell
py -3 .\dsdl_signature_tool.py          # Windows
python3 dsdl_signature_tool.py          # Linux
```

自动检索当前目录下的 `antwork`，只计算多帧传输消息，按消息 ID 排序输出：

```text
Multi-frame messages under ...\dsdl\antwork (DTID: 999, 1000, 1160):
  999.Reply.uavcan      antwork.esc.Reply         0x49B3A570F59C631FULL
  1000.Command.uavcan   antwork.esc.Command       0x090BB88185235591ULL
  1160.Throttle.uavcan  antwork.esc.Throttle      0x6CD59FB0D39D511FULL
```

检索规则：优先使用当前目录下直接存在的 `antwork`；否则递归向下查找，找到多个时会报错并列出全部位置。

### 单消息模式

需要查看某个具体消息的签名时，传消息文件路径：

```powershell
py -3 .\dsdl_signature_tool.py .\antwork\esc\999.Reply.uavcan
```

输出与批量模式相同的单行格式：

```text
999.Reply.uavcan        antwork.esc.Reply         0x49B3A570F59C631FULL
```

## 当前多帧消息的签名核对基准

飞控端与电调端对同一消息的签名必须一致（多帧传输 CRC 校验使用，先以签名初始化 CRC，再叠加消息负载）。

| 消息文件 | 类型全名 | 数据类型签名 |
| --- | --- | --- |
| 999.Reply.uavcan | antwork.esc.Reply | `0x49B3A570F59C631FULL` |
| 1000.Command.uavcan | antwork.esc.Command | `0x090BB88185235591ULL` |
| 1160.Throttle.uavcan | antwork.esc.Throttle | `0x6CD59FB0D39D511FULL` |
