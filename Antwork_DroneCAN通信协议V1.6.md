# Antwork_DroneCAN通信协议V1.6

| **版本号** | **时间**     | **说明**                                                                                                                                                                                                                                                                                                        |
| ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| V1.0    | 2025/10/22 | 初版                                                                                                                                                                                                                                                                                                            |
| V1.1    | 2026/07/10 | 补充飞控端具体的uavcan消息文件；修正数字签名部分内容                                                                                                                                                                                                                                                                                 |
| V1.2    | 2026/07/16 | 补充约定的CAN ID；补充CRC校验算法;<br>补充消息优先级；补充通用指令的收发逻辑；<br>补充测试方案；补充电调状态信息的描述；<br>明确通用指令len的定义；                                                                                                                                                                                                                        |
| V1.3    | 2026/07/30 | 清晰描述尾字节的定义；油门控制指令改为多帧传输;<br>（待补充：油门控制多帧传输时的签名值）                                                                                                                                                                                                                                                               |
| V1.4    | 2026/08/31 | 设置状态上报频率的指令由4668改为4667                                                                                                                                                                                                                                                                                        |
| V1.5    | 2026/09/25 | 2.4 尾部字节定义中的Toggle bit，对于单帧传输，由始终为1改为始终为0；                                                                                                                                                                                                                                                                    |
| V1.6    | 2026/12/05 | 状态上报新增状态五（1154.Stat5，电调MOS/主板/电机温度）；<br>飞控端DSDL消息更新为antwork.esc命名空间：通用指令改为1000.Command/999.Reply（动态payload数组）+共用Head，油门控制改为1160.Throttle（动态Thr数组）；<br>补充油门控制指令的签名值，更新通用指令签名值；<br>修正vdq0/vdq1_duty的单位描述（d-q轴电压指令标幺值）；<br>CRC校验说明与飞控实现（libuavcan）对齐；<br>状态上报DSDL末尾字段由 resv\_tail 改为保留字节 param 与尾字节 tail（线上格式不变） |

---
## 总述

1.  CAN底层通信协议需要遵循CAN 2.0B协议，B版本协议为29位标识符（扩展帧）；
2.  具体通信采用 **DroneCAN** 协议；
3.  CAN总线波特率为**1 MHz**。
## DroneCAN协议介绍
### 1 通信模型

有两种通信模型，本协议使用的是第二种：消息模型。

**（1）服务**: 服务器/客户端模式(RPC)，点对点；

**（2）消息**: 发布/订阅模式，一对多，广播

### 2 CAN ID定义
ID Field：
![CAN ID 位段定义](images/CAN_ID位段定义.svg)

*图：CAN ID（29 位扩展帧）位段定义*

当使用消息模型时，29位标识符的定义如下

| ID                  | DRONECAN (V0.9)                   |
| ------------------- | --------------------------------- |
| **NODE ID**         | bit0-bit6                         |
| Service not message | bit7                              |
| **消息 ID**           | bit8-bit23                        |
| **优先级**             | bit24-bit28 **（所有发布的消息全部将优先级设为8）** |

### 3 单帧/多帧传输

CAN 2.0B 协议的CAN帧是由29位的标识符和最多8个字节数据组成。尾部字节占1个字节，CRC校验值占2个字节。DRONECAN 协议的 CRC 字节是在包消息的头部。

![单帧传输](images/单帧传输格式.svg)

*图：单帧传输格式*

![多帧传输](images/多帧传输格式.svg)

*图：多帧传输格式*

**单帧传输**：当发送数据长度 <= 7 时，只需要1帧数据即可发送完成，不需要CRC校验。

**多帧传输**：当发送数据长度 >= 8 时，需要多帧CAN帧才能发送完成，最后一帧如果不足7个数据，尾部字节之前不需要补0。且多帧需要CRC校验，CRC以本次传输的数据类型签名为初值、依次覆盖全部负载字节，详见【数字签名】章节。

![单帧/多帧传输字节布局示例](images/单帧与多帧传输字节布局示例.svg)

### 4 尾部字节定义

尾部1字节（8个位）拆分为不同字段，用于携带协议信息。

![尾部字节位定义](images/尾部字节位定义.svg)

*图：尾部字节位定义*

| 字段                    | 位 (bits)      | 描述                                                                                                                                                                                                                                                                |
| --------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Start of transfer** | bit7 (1)      | 标识该帧是此次传输的第一帧。对于单帧传输，该字段始终为1；对于多帧传输，第一帧为1，其余为0。                                                                                                                                                                                                                   |
| **End of transfer**   | bit6 (1)      | 标识该帧是此次传输的最后一帧。对于单帧传输，该字段始终为1；对于多帧传输，最后一帧为1，其余为0。                                                                                                                                                                                                                 |
| **Toggle bit**        | bit5 (1)      | 对于单帧传输，该字段始终为0； <br>对于多帧传输，该字段将在各帧之间切换。第一帧该位为0，下一帧为1，如此翻转下去，用于检测和避免重复CAN帧的错误。                                                                                                                                                                                     |
| **Transfer ID**       | bit0～bit4 (5) | 包含当前传输的传输ID值，范围为0至31（含）。从0开始，到 31 后回绕到 0，如此循环<br>不同的消息ID，对应不同的**Transfer ID**计数器。<br>    <br>举例连续发送5条消息的场景：<br>（1）第一条消息A：Transfer ID = 0；<br>（2）第一条消息B：Transfer ID = 0；<br>（3）第二条消息A：Transfer ID = 1；<br>（4）第二条消息B：Transfer ID = 1；<br>（5）第三条消息A：Transfer ID = 2； |

## 协议说明
### 1 使用约定

#### 1.1 节点ID约定

节点ID取值范围：协议栈为【0～127】；电调为【0～63】；CAN总线上节点ID不能相同，具有唯一性。

具体约定：飞控节点ID为 **100**；电调节点ID（6个）为 **1、2、3、4、5、6**，按安装位置分别设置不同节点ID：

| 安装位置 | 左侧<br>（S2） | 右侧<br>（S1） | 左前方<br>（S3） | 左后方<br>（S6） | 右前方<br>（S5） | 右后方<br>（S4） |
| --- | --- | --- | --- | --- | --- | --- |
| 节点ID | 2 | 1 | 3 | 6 | 5 | 4 |

![电调安装位置示意图](images/电调安装位置示意图.png)

#### 1.2 消息ID约定

以下消息ID已被占用，严禁其他设备使用。

<table>
  <thead>
    <tr><th>指令描述</th><th>Message-type-ID</th><th>传输方向</th></tr>
  </thead>
  <tbody>
    <tr><td>状态一上报</td><td>1150</td><td>电调 -&gt; 飞控</td></tr>
    <tr><td>状态二上报</td><td>1151</td><td>电调 -&gt; 飞控</td></tr>
    <tr><td>状态三上报</td><td>1152</td><td>电调 -&gt; 飞控</td></tr>
    <tr><td>状态四上报</td><td>1153</td><td>电调 -&gt; 飞控</td></tr>
    <tr><td>状态五上报</td><td>1154</td><td>电调 -&gt; 飞控</td></tr>
    <tr><td rowspan="2">通用指令</td><td>999</td><td>电调 -&gt; 飞控</td></tr>
    <tr><td>1000</td><td>飞控 -&gt; 电调</td></tr>
    <tr><td>油门控制指令</td><td>1160</td><td>飞控 -&gt; 电调</td></tr>
  </tbody>
</table>

### 2 通用指令

#### 2.1 总则

*   通用指令的消息ID：飞控向电调传输是1000，电调向飞控传输是999。其内部又包含了一层自定义协议，用于支持多种低频数据交互。
*   通用指令携带的消息 = 内部协议头 + 内部消息结构体。
*   内部协议头 = magic + 内部协议消息ID + 消息长度。
*   消息长度 = 内部消息的长度（不含协议头）。

```cpp
#define APP_PROTO_MAGIC 0xabcd 

typedef struct { 
    uint16_t magic; 
    uint16_t msg_id; 
    uint16_t len; 
} CAN_APP_PROTO_HEAD;
```
#### 2.2 DSDL文件说明

999/1000 通用指令对应的 DSDL 消息文件位于仓库 `dsdl/antwork/esc/` 目录：**Head.uavcan**（999/1000 共用的内部协议头）、**1000.Command.uavcan**（飞控 → 电调）与 **999.Reply.uavcan**（电调 → 飞控），字段定义以该目录内的文件为准，本文不再赘述。

内部消息（由 msg\_id 区分）的载荷按 16 位小端字存入 `payload` 动态数组，线上不携带长度字段。不同消息对应的内部消息长度：

1. 设置状态上报频率 / 使能状态上报 / 读取电调固件版本号：占 2 个槽，len = 4；
2. 航灯控制：每槽控制1 个航灯，len = 2×槽位数（迅蚁目前机型为6个电调，固定 6 槽，len = 12）。
3. 电调固件升级：各内部消息的结构体依次放入槽位，len = 结构体字节数。
	- 指令→ 飞控发出的指令最大为升级写扇区（`ESC_UPD_WD_REQ`，占 130 槽，len = 260）；
	- 应答 → 电调发出的应答放在 999 中，最大为读取版本应答（占 52 槽，len = 104）。详见【电调固件升级】章节。
#### 2.3 收发逻辑

电调默认不向飞控发送通用指令，当且仅当电调收到飞控发来的通用指令后，电调才做出反应

以下是使用通用指令传输的消息。

#### 2.4 设置状态上报频率

*   状态上报默认频率为10HZ，实际频率由设置状态上报频率指令决定
*   支持通过【1000】指令设置频率，至少支持1HZ、2HZ、5HZ、10HZ
*   内部协议消息ID：SET\_STATUS\_FREQ\_MSG\_ID = 0x123B
```cpp
typedef struct 
{ 
    uint32_t freq; // 状态上报频率 
} SET_STATUS_FREQ_T;
```
#### 2.5 开关状态上报
*   电调上电默认不上报状态。
*   飞控通过【1000】指令打开/关闭电调的状态上报功能。
*   内部协议消息ID：ENA\_ESC\_STAT\_REP\_MSG\_ID = 4670（0x123E）
```cpp
typedef struct { 
    uint32_t enable; // 0-关闭电调状态上报; 1-打开电调状态上报 
} ENA_ESC_STAT_REP_T;
```
#### 2.6 航灯控制
1. 飞控通过【1000】指令控制电调上的航灯状态（颜色和闪烁模式），内部协议消息ID为 CTRL\_LED\_MSG\_ID = 0x123D
2. 内部消息为每槽控制一个电调的LED，槽内 node_id 标识目标电调，电调只处理 node_id 等于自身节点ID的槽位。（迅蚁目前机型为六旋翼，消息长度 len = 2* 6=12）
3. ABC代表3种颜色的灯，默认为 A – 白灯，B – 绿灯，C – 红灯
4. 补充说明：
	* 电调出厂时上电默认熄灭所有航灯，上电后的航灯状态为默认出厂设置；
	* 运行过程中由飞控指令控制，灯光交替闪烁的频率为1HZ；
	* 暂时没有多种颜色同时亮的需求
##### 2.6.1 消息定义

```cpp
struct  CAN_LED_bitS {    // bits  description 
   uint16_t state:10;     // 9:0   refer to LED_STATE 
   uint16_t node_id:6;    // 15:10 node_id, range 0~63 
}; 

union CAN_LED_UN { 
   uint16_t    all; 
   struct CAN_LED_bitS bit; 
}; 
typedef struct { 
    union CAN_LED_UN esc[6]; //当前机型6个电调 
} CAN_ESC_LED; 

enum LED_STATE {
    LED_STATE_OFF = 0,   // ABC 常灭
    LED_STATE_A_ON,      // A 灯常亮
    LED_STATE_B_ON,      // B 灯常亮
    LED_STATE_C_ON,      // C 灯常亮
    LED_STATE_AB_ON,     // AB 灯同时亮
    LED_STATE_AC_ON,     // AC 灯同时亮
    LED_STATE_BC_ON,     // BC 灯同时亮
    LED_STATE_A_BLINK,   // A 灯闪烁
    LED_STATE_B_BLINK,   // B 灯闪烁
    LED_STATE_C_BLINK,   // C 灯闪烁
    LED_STATE_AB_BLINK,  // AB 灯交替闪烁
    LED_STATE_AC_BLINK,  // AC 灯交替闪烁
    LED_STATE_BC_BLINK,  // BC 灯交替闪烁
    LED_STATE_ABC_BLINK, // ABC 灯交替闪烁
};
```

#### 2.7 读取电调固件版本号

##### 2.7.1 消息定义

| 业务逻辑 | 内部消息名称 | 内部消息ID | 通用指令ID | 消息结构体 | 传输方向 |
| --- | --- | --- | --- | --- | --- |
| 获取版本信息的请求 | GET\_ESC\_VER\_REQ\_MSG\_ID | 0x1248 | 1000 | CAN\_GET\_ESC\_VER\_REQ | 飞控 **→** ESC |
| 获取版本信息的响应 | GET\_ESC\_VER\_RES\_MSG\_ID | 0x1249 | 999 | CAN\_GET\_ESC\_VER\_RES | 飞控 **←** ESC |

```cpp
// 1.飞控发送给电调的消息
typedef struct 
{ 
  uint32_t resv; 
} CAN_GET_ESC_VER_REQ; 

// 2.电调给飞控的响应
typedef struct 
{ 
  uint16_t hw_type;         // 硬件型号 
  uint16_t esc_lib_ver[3];  // 底层算法库版本 
  uint16_t esc_lib_date[3]; // 底层算法库日期 
  uint16_t soft_ver[3];     // 软件主版本 
  uint32_t soft_svn_ver;    // 软件SVN版本 
  uint16_t soft_is_dirty;   // dirty 标志
  uint16_t soft_date[3];    // 软件日期
  uint16_t param_name[32];  // 表单全称 
  uint16_t param_date[3];   // 表单日期 
  uint16_t esc_idx;         // 电调节点ID
} CAN_GET_ESC_VER_RES;
```
#####  2.7.2 版本定义
见 `dsdl/antwork/esc/999.Reply.uavcan` 与 Head.uavcan。版本应答共占104 字节：

| 字段              | 槽位       | 槽数  | 字节数 | 说明                                          |
| --------------- | -------- | --- | --- | ------------------------------------------- |
| hw\_type        | [0]      | 1   | 2   | 硬件型号，位定义见 2.7.3                             |
| esc\_lib\_ver   | [1..3]   | 3   | 6   | 底层算法库版本                                     |
| esc\_lib\_date  | [4..6]   | 3   | 6   | 底层算法库日期（年,月,日）                              |
| soft\_ver       | [7..9]   | 3   | 6   | 软件主版本                                       |
| soft\_svn\_ver  | [10..11] | 2   | 4   | 软件SVN版本号，uint32 小端                          |
| soft\_is\_dirty | [12]     | 1   | 2   | dirty 标志：0-干净，1-有改动                         |
| soft\_date      | [13..15] | 3   | 6   | 软件日期（年,月,日）                                 |
| param\_name     | [16..47] | 32  | 64  | 表单全称，每元素低8位为一个ASCII字符，高8位无效；不足32个字符时，剩余槽位补0 |
| param\_date     | [48..50] | 3   | 6   | 表单日期（年,月,日）                                 |
| esc\_idx        | [51]     | 1   | 2   | 电调CAN节点ID                                   |
| 合计              | [0..51]  | 52  | 104 |                                             |

##### 2.7.3  硬件型号（hw\_type） 
硬件版本变更后，请同步说明硬件改动

| bit位            | 含义    | 更新时机                                                                                         |
| --------------- | ----- | -------------------------------------------------------------------------------------------- |
| 【bit0 ～ bit5】   | 厂商标识  | 固定值永远不变                                                                                      |
| 【bit6 ～ bit10】  | 硬件版本  | 硬件版本第一版从 \[01\] 开始，后续涉及PCB变更则更新硬件版本号，更新为  \[02\]、\[03\] ....  依次类推。PCB版本变更后，BOM版本从 \[00\] 开始 |
| 【bit11 ～ bit15】 | BOM版本 | 仅当BOM元器件变更时，才更新BOM版本。第一版为 \[00\] ，后续为 \[01\] 、 \[02\] ... 依次类推                               |


#### 2.8 电调固件升级
##### 2.8.1 升级流程
![电调升级流程](images/电调升级流程.svg)
*图：固件升级流程*
##### 2.8.2 升级消息列表

| 业务逻辑     | 内部消息名称                                | 内部消息ID | 通用指令ID | 消息结构体                   | 传输方向         |
| -------- | ------------------------------------- | ------ | ------ | ----------------------- | ------------ |
| 获取固件名称请求 | ESC\_HW\_INFO\_GET\_REQ\_CAN\_MSG\_ID | 0x125D | 1000   | ESC\_HW\_INFO\_GET\_REQ | 飞控 **→** ESC |
| 获取固件名称响应 | ESC\_HW\_INFO\_GET\_RES\_CAN\_MSG\_ID | 0x125E | 999    | ESC\_HW\_INFO\_GET\_RES | 飞控 **←** ESC |
| 升级开始请求   | ESC\_UPD\_START\_REQ\_CAN\_MSG\_ID    | 0x125F | 1000   | ESC\_UPD\_START\_REQ    | 飞控 **→** ESC |
| 升级开始响应   | ESC\_UPD\_START\_RES\_CAN\_MSG\_ID    | 0x1260 | 999    | ESC\_UPD\_START\_RES    | 飞控 **←** ESC |
| 升级擦除扇区请求 | ESC\_UPD\_WSTART\_REQ\_CAN\_MSG\_ID   | 0x1261 | 1000   | ESC\_UPD\_WSTART\_REQ   | 飞控 **→** ESC |
| 升级擦除扇区响应 | ESC\_UPD\_WSTART\_RES\_CAN\_MSG\_ID   | 0x1262 | 999    | ESC\_UPD\_WSTART\_RES   | 飞控 **←** ESC |
| 升级写扇区请求  | ESC\_UPD\_WD\_REQ\_CAN\_MSG\_ID       | 0x1263 | 1000   | ESC\_UPD\_WD\_REQ       | 飞控 **→** ESC |
| 升级写扇区响应  | ESC\_UPD\_WD\_RES\_CAN\_MSG\_ID       | 0x1264 | 999    | ESC\_UPD\_WD\_RES       | 飞控 **←** ESC |
| 升级结束请求   | ESC\_UPD\_END\_REQ\_CAN\_MSG\_ID      | 0x1265 | 1000   | ESC\_UPD\_END\_REQ      | 飞控 **→** ESC |
| 升级结束响应   | ESC\_UPD\_END\_RES\_CAN\_MSG\_ID      | 0x1266 | 999    | ESC\_UPD\_END\_RES      | 飞控 **←** ESC |
| 获取版本信息请求 | GET\_ESC\_VER\_REQ\_MSG\_ID           | 0x1248 | 1000   | CAN\_GET\_ESC\_VER\_REQ | 飞控 **→** ESC |
| 获取版本信息响应 | GET\_ESC\_VER\_RES\_MSG\_ID           | 0x1249 | 999    | CAN\_GET\_ESC\_VER\_RES | 飞控 **←** ESC |
##### 2.8.3 升级协议说明

以下所有结构体中的esc\_idx，均代表电调的CAN NODE ID。 
###### 2.8.3.1 获取固件名称

```cpp
// 1.飞控发给电调的消息
typedef struct 
{ 
    uint32_t esc_idx; // 0-63
} ESC_HW_INFO_GET_REQ; 

// 2.飞控收到电调的响应
typedef struct 
{ 
    uint32_t esc_idx;//0-63 
    uint16_t app_fw_name[24];//APP固件名称(high 8 bit is useless) 
    uint16_t boot_fw_name[24];//BOOT固件名称(high 8 bit is useless) 
} ESC_HW_INFO_GET_RES; 

// 1. 飞控端发送： 
ESC_HW_INFO_GET_REQ req; 
req.esc_idx = 5; 
CAN_app_send_msg(ESC_HW_INFO_GET_REQ_CAN_MSG_ID,&req, sizeof(req)); 

// 2. 电调端回复： 
ESC_HW_INFO_GET_RES res; 

memset(&res, 0, sizeof(res)); 
res.esc_idx = req.esc_idx; 
char app_fw_name[] = "ESC_A1.bin"; 
char boot_fw_name[] = "ESC_A1_BOOT.bin";

for(i = 0; i < strlen(app_fw_name); i++) {
  res.app_fw_name[i] = (uint16_t)app_fw_name[i];
}
for(i = 0; i < strlen(boot_fw_name);i++) {
  res.boot_fw_name[i] =(uint16_t)boot_fw_name[i];
}
CAN_app_send_msg(ESC_HW_INFO_GET_RES_CAN_MSG_ID,&res, sizeof(res));
```
**总结**
1. 对于电调回复，需要判断res.esc\_idx与飞控发送请求的esc\_idx是否一致，如果不一致， 则终止升级流程。 
2.  对于电调回复，需要特别注意，数组app\_fw\_name和boot\_fw\_name的每个元素为16位，低8位存放ASCII字符，高8位无效
3. app\_fw\_name 和 boot\_fw\_name 不足 24 个字符时，剩余元素补 0。

**注意事项**
- 执行升级前，飞控需要通过该指令获取固件名称（电调型号有多种，电调主控平台不同，固件名称也就不同。同一款的电调，固件名称需要相同），并与所提供的升级包固件名称做字符串匹配，如果不匹配，则终止升级流程，防止升错固件，电调变砖。  
- boot\_fw\_name\[\] 为电调boot固件名称，飞控无需处理 。
###### 2.8.3.2 升级开始

```cpp
// 1.飞控发给电调的消息
typedef struct 
{ 
  uint32_t esc_idx;//0-63 
} ESC_UPD_START_REQ; 

// 2.飞控收到电调的响应
typedef struct 
{ 
  uint16_t esc_idx;//0-63 
  int16_t ret;//0 success, -1 fail
} ESC_UPD_START_RES;
```
```cpp
// 1.飞控端发送： 
ESC_UPD_START_REQ req; 
req.esc_idx = 5; 
CAN_app_send_msg(ESC_UPD_START_REQ_CAN_MSG_ID,&req, sizeof(req));

// 2. 电调端回复
ESC_UPD_START_RES res;
res.esc_idx = req.esc_idx;
//中间操作省略
res.ret = 0; 
CAN_app_send_msg(ESC_UPD_START_RES_CAN_MSG_ID,&res, sizeof(res));
```
**总结**
1.  对于电调回复，需要判断res.esc\_idx与飞控发送请求的esc\_idx是否一致，如果不一致， 则终止升级流程。
2.  对于电调回复，需要判断res.ret是否等于0，如果不等于0，表示电调端报错，终止升 级流程。 
3.  该步骤如果交互正常，需要延时2秒，再开始下一个步骤，因为电调重启需要时间。经 过该步骤，电调主控会软重启进入bootloader运行，进入升级模式，不跳转app。
###### 2.8.3.3 升级擦除扇区
```cpp
// 1.飞控发给电调的消息
typedef struct { 
    uint32_t esc_idx;//0-63 
    uint32_t file_size;//升级固件大小，单位Byte 
} ESC_UPD_WSTART_REQ; 

// 2.飞控收到电调的响应
typedef struct { 
    uint16_t esc_idx;//0-63 
    int16_t ret;//0 success, -1 fail 
} ESC_UPD_WSTART_RES; 

// 1.飞控端发送： 
ESC_UPD_WSTART_REQ req; 

req.esc_idx = 5; 
req.file_size = 93440; 
CAN_app_send_msg(ESC_UPD_WSTART_REQ_CAN_MSG_ID,&req, sizeof(req)); 

// 2. 电调端回复： 
ESC_UPD_WSTART_RES res; 

res.esc_idx = req.esc_idx; 
//中间操作省略 
res.ret = 0; 
CAN_app_send_msg(ESC_UPD_WSTART_RES_CAN_MSG_ID,&res, sizeof(res)); 
```
**总结**
1.  对于电调回复，需要判断res.esc\_idx与飞控发送请求的esc\_idx是否一致，如果不一致，则终止升级流程
2.  对于电调回复，需要判断res.ret是否等于0，若不等于0，表示电调端报错，终止升级流程
3.  对于飞控发送，file\_size代表电调APP固件实际大小。（电调端会保存该信息，在升级 流程最后，电调端会作校验，电调接收到的固件数据总大小必须等于file\_size） 
4.  该步骤，飞控等待电调回复的超时时间要设的长一点，比如设为8到10秒。因为该步 骤，电调端会擦除app扇区数据，耗时比较久。除此之外的其他步骤，耗时较短，超时 时间设为1到2秒即可。
###### 2.8.3.4 升级写扇区
```cpp
// 1.飞控发给电调的消息
typedef struct 
{ 
    uint16_t buf[128];//升级文件数据，每次传输256个字节 
    uint16_t frame_idx;//升级文件按照256个字节进行分段传输，段序号从0开始 
    uint16_t esc_idx;//0-63 
} ESC_UPD_WD_REQ; 

// 2.飞控收到电调的响应
typedef struct 
{ 
    uint32_t esc_idx;//0-63 
    uint16_t frame_idx;//升级文件按照256个字节进行分段传输，段序号从0开始 
    int16_t ret;//0 success, -1 fail 
} ESC_UPD_WD_RES;

// 1.飞控端发送： 
ESC_UPD_WD_REQ req; 

req.esc_idx = 5; 
req.frame_idx = xxx;//升级文件按照256个字节进行分段传输，段序号从0开始 
//对req.buf进行赋值操作 
CAN_app_send_msg(ESC_UPD_WD_REQ_CAN_MSG_ID,&req, sizeof(req)); 

// 2.电调端回复： 
ESC_UPD_WD_RES res; 

res.esc_idx = req.esc_idx; 
res.frame_idx = req.frame_idx; 
//中间操作省略 
res.ret = 0; 
CAN_app_send_msg(ESC_UPD_WD_RES_CAN_MSG_ID,&res, sizeof(res)); 
```
**总结**
1.  对于电调回复，需要判断res.esc\_idx与飞控发送请求的esc\_idx是否一致，如果不一致， 则终止升级流程。 
2.  对于电调回复，需要判断res.frame\_idx与飞控发送请求的frame\_idx是否一致，如果不 一致，则终止升级流程。 
3.  对于电调回复，需要判断res.ret是否等于0，如果不等于0，表示电调端报错，终止升 级流程。 
4.  升级文件按照256个字节进行分段传输，段序号frame\_idx从0开始，依次递增。假设 电调app固件大小是93440，按 256个字节进行切割，可以切割365份数据，则frame\_idx 范围是0～364。 
5.  该步骤会重复多次，直到固件数据发送完成。
###### 2.8.3.5 升级结束 
```cpp
// 1.飞控发给电调的消息
typedef struct { 
  uint32_t esc_idx;//0-63 
} ESC_UPD_END_REQ;
// 2.飞控收到电调的响应
typedef struct { 
  uint16_t esc_idx;//0-63 
  int16_t ret;//0 success, -1 fail 
} ESC_UPD_END_RES; 

// 1.飞控端发送： 
ESC_UPD_END_REQ req; 
req.esc_idx = 5; 
CAN_app_send_msg(ESC_UPD_END_REQ_CAN_MSG_ID,&req, sizeof(req)); 
// 2.电调端回复： 
ESC_UPD_END_RES res; 
res.esc_idx = req.esc_idx; 
//中间操作省略 
res.ret = 0; 
CAN_app_send_msg(ESC_UPD_END_RES_CAN_MSG_ID,&res, sizeof(res)); 
```
**总结**
1.  对于电调回复，需要判断res.esc\_idx与飞控发送请求的esc\_idx是否一致，如果不一致， 则终止升级流程。 
2.  对于电调回复，需要判断res.ret是否等于0，如果不等于0，表示电调端报错，终止升 级流程。 
### 3 状态上报

#### 3.1 收发逻辑

1.  电调上电默认不上报状态
2.  当电调收到【2.5 开关状态上报】中打开电调的上报功能时，按照默认10HZ（或设置好的频率）上报以下5种状态
3.  当电调收到【2.5 开关状态上报】中关闭电调的上报功能时，停止上报状态

#### 3.2 消息定义

共5种状态，消息ID分别是 1150/1151/1152/1153/1154。采用单帧传输，CAN帧负载字节长度是8，有效字节长度是7，最后 1个字节是DRONECAN单帧协议的尾部字节。

飞控端对应 DSDL：`dsdl/antwork/esc/` 目录下的 1150.Stat1 ～ 1154.Stat5.uavcan。

| 指令描述 | Message-type-ID | 结构体 |
| --- | --- | --- |
| 状态一上报 | 1150 | S\_CAN\_MSG\_ESC\_STAT1 |
| 状态二上报 | 1151 | S\_CAN\_MSG\_ESC\_STAT2 |
| 状态三上报 | 1152 | S\_CAN\_MSG\_ESC\_STAT3 |
| 状态四上报 | 1153 | S\_CAN\_MSG\_ESC\_STAT4 |
| 状态五上报 | 1154 | S\_CAN\_MSG\_ESC\_STAT5 |

```cpp
// 每种状态结构体的最后两字节：param 为保留位，tail 为 DroneCAN 单帧传输的尾部字节

//order: bit0 -> bit15  
struct  CAN_MSG_ESC_MODE_bitS {
    uint16_t esc_mode: 8;       //low 8 bit 
    uint16_t pwm_thr_online: 1; //0->lost, 1->online 
    uint16_t CAN_thr_online: 1; //0->lost, 1->online 
    uint16_t thr_pri: 1;        //0->pwm thr first, 1->CAN thr first 
    uint16_t resv: 5; 
}; 

union CAN_MSG_ESC_MODE_UN { 
    uint16_t              all; 
    struct CAN_MSG_ESC_MODE_bitS  bit; 
}; 

typedef struct { 
    union CAN_MSG_ESC_MODE_UN esc_mode; //控制模式 
    int16_t esc_cmd;                    //油门指令 
    int16_t spd_rpm;                    //电机转速 
    uint8_t param;                      // 保留位，暂时无用，后续如有新的状态需求可在此填充
    uint8_t tail;                       // 尾字节：DroneCAN 单帧传输的尾部字节
} S_CAN_MSG_ESC_STAT1;  
typedef struct { 
    int16_t   vdc_100mv;
    int16_t   irms_100ma;
    int16_t   idq0_100ma;
    uint8_t param;                      // 保留位，暂时无用，后续如有新的状态需求可在此填充
    uint8_t tail;                       // 尾字节：DroneCAN 单帧传输的尾部字节
} S_CAN_MSG_ESC_STAT2; 
typedef struct { 
    int16_t alg_err;
    int16_t alg_warn;
    int16_t vdq0_duty;
    uint8_t param;                      // 保留位，暂时无用，后续如有新的状态需求可在此填充
    uint8_t tail;                       // 尾字节：DroneCAN 单帧传输的尾部字节
} S_CAN_MSG_ESC_STAT3; 
typedef struct { 
    int16_t param1;                     // 保留位，暂时无用，后续如有新的状态需求，在此填充
    int16_t idq1_100ma;
    int16_t vdq1_duty;
    int8_t  param2;                     // 保留位，暂时无用，后续如有新的状态需求可在此填充
    uint8_t tail;                       // 尾字节：DroneCAN 单帧传输的尾部字节
} S_CAN_MSG_ESC_STAT4; 

typedef struct { 
    int16_t temp_mos;   // 电调MOS温度
    int16_t temp_board; // 电调主板（芯片）温度 
    int16_t temp_motor; // 电机温度 
    int8_t  param;                      // 保留位，暂时无用，后续如有新的状态需求可在此填充
    uint8_t tail;                       // 尾字节：DroneCAN 单帧传输的尾部字节
} S_CAN_MSG_ESC_STAT5; 
```

#### 3.3 状态信息描述

##### 3.3.1 Stat1（1150.Stat1.uavcan）

| 命名        | 含义   | 单位                              | 备注                     |
| --------- | ---- | ------------------------------- | ---------------------- |
| esc\_mode | 指令模式 | 【2】油门模式（默认）；【4】发声模式；【其他】保留      | 默认为传统油门模式，可通过配置调整为速度模式 |
| esc\_cmd  | 指令大小 | 油门模式下，1000表示100%油门；范围-1000～1000 |                        |
| spd\_rpm  | 电机转速 | rpm                             |                        |
| param     | 保留位  | 暂时无用，后续如有新的状态需求可在此填充（8 位无符号）    |                        |
| tail      | 尾字节  | DroneCAN 单帧传输的尾部字节，非状态数据        |                        |

##### 3.3.2 Stat2（1151.Stat2.uavcan）

| 命名 | 含义 | 单位 |
| --- | --- | --- |
| vdc\_100mv | 母线电压 | 0.1V |
| irms\_100ma | 相电流有效值 | 0.1A |
| idq0\_100ma | d 轴电流 id（沿转子磁场方向的电流分量） | 0.1A |
| param | 保留位 | 暂时无用，后续如有新的状态需求可在此填充（8 位无符号） |
| tail | 尾字节 | DroneCAN 单帧传输的尾部字节，非状态数据 |

##### 3.3.3 Stat3（1152.Stat3.uavcan）

| 命名         | 含义                                | 单位                           | 备注                                                  |
| ---------- | --------------------------------- | ---------------------------- | --------------------------------------------------- |
| alg\_err   | 报错                                | 16-bits，每bit代表一种错误           | 运行错误，主动停机：开机自检错误不启动（参数、硬件错误等）；运行异常主动停机，恢复后自动运行（如堵转） |
| alg\_warn  | 警告                                | 16-bits，每bit代表一种警告           | 运行警告，不主动停机：运行时只警告不关机；停机时只警告不启动                      |
| vdq0\_duty | d-q 轴电压指令的标幺值（调制比），d 轴分量（沿转子磁场方向） | 量纲为【-1000～1000】，单位0.001      |                                                     |
| param      | 保留位                               | 暂时无用，后续如有新的状态需求可在此填充（8 位无符号） |                                                     |
| tail       | 尾字节                               | DroneCAN 单帧传输的尾部字节，非状态数据     |                                                     |

**关于电调主动保护逻辑的特别说明：**

如在本协议之外，迅蚁另有明确要求，则以要求为准。比如如果迅蚁明确要求不做任何主动保护，只上报错误/告警，则以要求为准。

###### 3.3.3.1 alg_err 报错的bit含义

报错分两种时机，在不同的时机触发错误，电调的处理不同。

1.  上电自检时
    1.  电调处理：上电错误，电调不启动
2.  运行时
    1.  电调处理：运行期间发生的错误，电调主动停机，恢复后自动运行

| 阶段       | 位                  | 数值         | BITS    | 含义     | 备注                                        |
| -------- | ------------------ | ---------- | ------- | ------ | ----------------------------------------- |
| 上电自检 | ...                |            |         |        | 保留                                        |
|          | **sts\_err.bit1**  | val = 2    | 1 << 1  | 参数表单异常 |                                           |
|          | **sts\_err.bit2**  | val = 4    | 1 << 2  | 功率模块异常 | mos损坏，驱动异常等                               |
|          | **sts\_err.bit3**  | val = 8    | 1 << 3  | 电调相间异常 | 缺相                                        |
|          | **sts\_err.bit4**  | val = 16   | 1 << 4  | 电流采样异常 |                                           |
|          | **sts\_err.bit5**  | val = 32   | 1 << 5  | 电压采样异常 |                                           |
|          | **sts\_err.bit6**  | val = 64   | 1 << 6  | 温度采样异常 |                                           |
|          | ...                |            |         |        | 保留                                        |
| 运行错误 | **sts\_err.bit12** | val = 4096 | 1 << 12 | 电机持续堵转 | 持续3s停机，3s后自动恢复重新启动 |
|          | ...                |            |         |        | 保留                                        |

###### 3.3.3.2 alg_warn 警告的bit含义

在不同的时机触发警告，电调的处理不同。

1.  运行时触发
    1.  电调处理：不停机，继续运行
2.  停机时触发
    1.  电调处理：不启动

| 阶段     | 位                  | 数值          | BITS    | 含义      | 备注          |
| ------ | ------------------ | ----------- | ------- | ------- | ----------- |
| 电调运行警告 | **sts\_war.bit0**  | val = 1     | 1 << 0  | 母线电压过高  | 过压警告        |
|        | **sts\_war.bit1**  | val = 2     | 1 << 1  | 母线电压过低  | 欠压警告        |
|        | **...**            |             |         |         | 保留          |
|        | **sts\_war.bit4**  | val = 16    | 1 << 4  | 电调一级过温  |             |
|        | **sts\_war.bit5**  | val = 32    | 1 << 5  | 电调二级过温  |             |
|        | **sts\_war.bit6**  | val = 64    | 1 << 6  | 电调三级过温  |             |
|        | **sts\_war.bit7**  | val = 128   | 1 << 7  | 电容过温    | 部分硬件不存在电容测温 |
|        | **sts\_war.bit8**  | val = 256   | 1 << 8  | 电机过温    | 部分硬件不存在电机测温 |
|        | **sts\_war.bit9**  | val = 512   | 1 << 9  | 低温告警    |             |
|        | **...**            |             |         |         |             |
|        | **sts\_war.bit14** | val = 16384 | 1 << 14 | 三相电流不平衡 |             |
|        | **...**            |             |         |         | 保留          |

##### 3.3.4 Stat4（1153.Stat4.uavcan）

| 命名          | 含义                                         | 单位                           |
| ----------- | ------------------------------------------ | ---------------------------- |
| param1      | 保留位，暂时无用，后续如有新的状态需求，在此填充                   | 16 位有符号                      |
| idq1\_100ma | q 轴电流 iq，与转子磁场垂直的电流分量                      | 0.1A                         |
| vdq1\_duty  | d-q 轴电压指令的标幺值（调制比），q 轴分量（与转子磁场垂直，主要用来产生转矩） | 量纲为【-1000～1000】，单位0.001      |
| param2      | 保留位                                        | 暂时无用，后续如有新的状态需求可在此填充（8 位有符号） |
| tail        | 尾字节                                        | DroneCAN 单帧传输的尾部字节，非状态数据     |

##### 3.3.5 Stat5（1154.Stat5.uavcan） 

Stat5支持上报以下三种电调温度，后续如有新的状态上报，可修改协议，继续在Stat5中增加。

1.  电调mos温度
2.  电机温度
3.  电调主板（芯片）温度

| 命名          | 含义       | 单位                         |
| ----------- | -------- | -------------------------- |
| temp\_mos   | 电调mos温度  | 0.1 ℃                      |
| temp\_board | 主板(芯片)温度 | 0.1 ℃                      |
| temp\_motor | 电机温度     | 0.1 ℃                      |
| param | 保留位 | 暂时无用，后续如有新的状态需求可在此填充（8 位有符号） |
| tail | 尾字节 | DroneCAN 单帧传输的尾部字节，非状态数据 |

### 4 油门控制

指令【Message-type-ID：1160，传输方向：飞控→电调】，为满足同时控制多个电调的需求，采用多帧传输。

**每个电调的控制占2字节，定义如下：**

| bit15         | 生效开关：0不生效；1生效。                                  |
| ------------- | ----------------------------------------------- |
| bit14 - bit11 | CAN NODE ID：目标电调的节点ID，取值范围 0-14（迅蚁目前机型电调节点ID为 1～6）                           |
| bit10 - bit0  | 油门指令字段为 11 位无符号值，[0～1000] 为有效范围，1001～2047 保留不用。 |

需要控制几个电调，就组装几个电调的数据，最后按照多帧传输的组包方式下发。

以同时控制6个电调为例（迅蚁目前多为6个电调），消息结构体为：

```cpp
struct throttle_bitS {
   uint16_t throttle :11; // 10:0 油门指令：取值范围0-1000
   uint16_t node_id:4;    // 14:11 node_id, range 0~14
   uint16_t enable:1;     // 15：生效开关
}; 

typedef struct  {
  throttle_bitS esc[N]; // N 为本次控制的电调数量，N ≤ 8
} S_ESC_THR_CMD;

```

#### 4.1 飞控端uavcan消息文件

油门控制指令对应的 DSDL 消息文件为 `dsdl/antwork/esc/` 目录下的 **1160.Throttle.uavcan** 与 **Thr.uavcan**（单个电调的控制字，位定义见上文 throttle\_bitS），字段定义以仓库内文件为准。

`esc` 为动态数组，个数 = 本次控制的电调数量（≤ 8），线上不携带长度字段；迅蚁目前机型为6个电调，当前飞控固定发送 6 槽，按多帧组包方式下发。

### 5 数字签名

#### 5.1 签名值说明

单帧传输不使用数字签名；多帧传输（999 / 1000 / 1160）的传输CRC以数据类型签名为初值，各消息签名字段值如下表。

| 指令描述   | 传输方向    | Message-type-ID | 数字签名                              |
| ------ | ------- | --------------- | --------------------------------- |
| 状态一上报  | 电调 → 飞控 | 1150            | 单帧传输，无需数字签名                       |
| 状态二上报  | 电调 → 飞控 | 1151            | 单帧传输，无需数字签名                       |
| 状态三上报  | 电调 → 飞控 | 1152            | 单帧传输，无需数字签名                       |
| 状态四上报  | 电调 → 飞控 | 1153            | 单帧传输，无需数字签名                       |
| 状态五上报  | 电调 → 飞控 | 1154            | 单帧传输，无需数字签名                       |
| 通用指令   | 电调 → 飞控 | 999             | 0x49B3A570F59C631F（999.Reply）     |
|        | 飞控 → 电调 | 1000            | 0x090BB88185235591（1000.Command）  |
| 油门控制指令 | 飞控 → 电调 | 1160            | 0x6CD59FB0D39D511F（1160.Throttle） |

以上签名值由飞控端 DSDL 消息文件（`dsdl/antwork/esc/`）当前定义生成，可使用 DroneCAN 开源工具或迅蚁提供的 dsdl_signature_tool.py 校验。收发双方必须使用同一份 DSDL 定义，任一方修改消息定义后签名随之变化，需双方同步更新。

#### 5.2 CRC校验方式

##### 5.2.1 需要CRC校验的多帧消息

CRC覆盖【内部协议头 + 内部消息结构体】全部字节。
1.  通用指令均超过 7 字节，属于多帧传输，都需要CRC校验：
    *   航灯控制：6+12=18 字节；
    *   设置状态上报频率、使能状态上报、读取电调固件版本号：6+4=10 字节。
    *   电调固件升级：同为通用指令，均需CRC校验，如升级写扇区请求 6+260=266 字节；999 上的各升级应答同理。

2.  油门控制指令（1160）同为多帧传输，同样需要CRC校验。

##### 5.2.2 CRC算法

传输CRC采用 **CRC-16/CCITT-FALSE**（初始值 0xFFFF，多项式 0x1021，MSB-first，无最终异或、无反转），计算范围依次为：

1.  数据类型签名（8字节，低字节在前）——即上表中的签名值作为CRC初值参与运算；
2.  全部负载字节（内部协议头 + 内部消息结构体）。

计算得到的CRC（2字节，低字节在前）填入多帧传输首帧的前两个字节。主流 DroneCAN 开源协议栈（libcanard、pydronecan 等）已内置该CRC，可直接使用；迅蚁提供的 dsdl_signature_tool.py 内含相同算法实现，可对照验证。

自检示例——以读取电调固件版本号（内部消息0x1248）为例，负载10字节为 CD AB 48 12 04 00 00 00 00 00，签名取 1000.Command 的 0x090BB88185235591：

*   最终传输CRC（填入首帧前两字节，低字节在前）：0x2C0A

以上数值按本节算法计算得到，可用于自行实现的校验。
### 6 飞控发送的报文实例

以下为飞控实测抓包报文。表中 `DLC` 为 CAN 数据区字节数；数据帧中的字节按线上顺序排列。1000 和 1160 均为多帧传输，首帧前两个字节为传输 CRC，CRC 低字节在前；最后一个字节为 DroneCAN 尾部字节。

| 序号 | 消息/功能 | Message-type-ID | CAN ID | DLC | 数据帧（hex） | 解析帧格式 |
| --- | --- | ---: | --- | ---: | --- | --- |
| 1-1 | 设置状态上报频率为 1 Hz（内部消息 `0x123B`） | 1000 | `0x0803E864` | 8 | `C7 22 CD AB 3B 12 04 89` | `C7 22` = CRC `0x22C7`（低字节在前）；`CD AB` = magic `0xABCD`；`3B 12` = msg_id `0x123B`；`04` = len 低字节；`89` = 尾部字节（SOT=1，EOT=0，Toggle=0，TID=9） |
| 1-2 | 设置状态上报频率为 1 Hz | 1000 | `0x0803E864` | 6 | `00 01 00 00 00 69` | `00` = len 高字节；`01 00 00 00` = `freq=1`（uint32 小端）；`69` = 尾部字节（SOT=0，EOT=1，Toggle=1，TID=9） |
| 2-1 | 使能状态上报（`enable=1`，内部消息 `0x123E`） | 1000 | `0x0803E864` | 8 | `79 6A CD AB 3E 12 04 81` | `79 6A` = CRC `0x6A79`（低字节在前）；`CD AB` = magic `0xABCD`；`3E 12` = msg_id `0x123E`；`04` = len 低字节；`81` = 尾部字节（SOT=1，EOT=0，Toggle=0，TID=1） |
| 2-2 | 使能状态上报（`enable=1`） | 1000 | `0x0803E864` | 6 | `00 01 00 00 00 61` | `00` = len 高字节；`01 00 00 00` = `enable=1`（uint32 小端）；`61` = 尾部字节（SOT=0，EOT=1，Toggle=1，TID=1） |
| 3-1 | 控制 6 个电调航灯全灭（内部消息 `0x123D`） | 1000 | `0x0803E864` | 8 | `29 91 CD AB 3D 12 0C 84` | `29 91` = CRC `0x9129`（低字节在前）；`CD AB` = magic `0xABCD`；`3D 12` = msg_id `0x123D`；`0C` = len 低字节（len=12）；`84` = 尾部字节（SOT=1，EOT=0，Toggle=0，TID=4） |
| 3-2 | 控制 6 个电调航灯全灭 | 1000 | `0x0803E864` | 8 | `00 00 04 00 08 00 0C 24` | `00` = len 高字节；航灯槽 0～2 为 `00 04`、`00 08`、`00 0C`（小端字分别为 `0x0400`、`0x0800`、`0x0C00`）；`24` = 尾部字节（SOT=0，EOT=0，Toggle=1，TID=4） |
| 3-3 | 控制 6 个电调航灯全灭 | 1000 | `0x0803E864` | 7 | `00 10 00 14 00 18 44` | 航灯槽 3～5 为 `00 10`、`00 14`、`00 18`（小端字分别为 `0x1000`、`0x1400`、`0x1800`）；`44` = 尾部字节（SOT=0，EOT=1，Toggle=0，TID=4） |
| 4-1 | 读取电调固件版本号请求（内部消息 `0x1248`） | 1000 | `0x0803E864` | 8 | `0A 2C CD AB 48 12 04 82` | `0A 2C` = CRC `0x2C0A`（低字节在前）；`CD AB` = magic `0xABCD`；`48 12` = msg_id `0x1248`；`04` = len 低字节；`82` = 尾部字节（SOT=1，EOT=0，Toggle=0，TID=2） |
| 4-2 | 读取电调固件版本号请求 | 1000 | `0x0803E864` | 6 | `00 00 00 00 00 62` | `00` = len 高字节；`00 00 00 00` = 请求结构体中的 uint32 保留字段；`62` = 尾部字节（SOT=0，EOT=1，Toggle=1，TID=2） |
| 5-1 | 油门控制：6 个电调油门字段为 0 | 1160 | `0x08048864` | 8 | `12 F8 00 88 00 90 00 80` | `12 F8` = CRC `0xF812`（低字节在前）；随后为槽 0、槽 1 和槽 2 的低字节；`80` = 尾部字节（SOT=1，EOT=0，Toggle=0，TID=0） |
| 5-2 | 油门控制：6 个电调油门字段为 0 | 1160 | `0x08048864` | 8 | `98 00 A0 00 A8 00 B0 60` | `98` = 槽 2 高字节；随后为槽 3～5：`00 A0`、`00 A8`、`00 B0`；6 个槽字为 `0x8800`、`0x9000`、`0x9800`、`0xA000`、`0xA800`、`0xB000`，对应节点 1～6、enable=1、throttle=0；`60` = 尾部字节（SOT=0，EOT=1，Toggle=1，TID=0） |

说明：
- CAN ID `0x0803E864` 表示优先级 8、Message-type-ID 1000、源节点 ID 100；
- CAN ID `0x08048864` 表示优先级 8、Message-type-ID 1160、源节点 ID 100。