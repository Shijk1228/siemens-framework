---
type: project
status: draft
---
# SICAR四功能块-架构与代码

> CPU1511-PN+TIA V21。电机第一版不含变频走Modbus轮询。手动持续按压松手停。气缸干涉联锁方向分开位掩码配置。未TIA编译未实机。


## README.md

# SICAR 四功能块（自研框架 v0.1）

> 目标 CPU 1511-PN + TIA Portal V21。**未 TIA 编译、未实机验证**，不得称完成/可用。
> 接口为自研建议命名，非西门子官方 SICAR 原生接口；官方拼写 TechUnits，
> 官方库实际接口以 SICAR V5.2 随附资料为准（SIOS 109804254）。

## 四块与关系
| 块 | 文件 | 职责 |
|---|---|---|
| FB_Cylinder | cylinder/FB_Cylinder.scl | 气缸单/双电控、超时、传感器冲突 |
| FB_Motor | motor/FB_Motor.scl | 普通电机启停/正反转（第一版不含变频） |
| FB_MotorVfdBridge | motor/FB_MotorVfdBridge.scl | 变频电机走 Modbus TCP 轮询写状态 |
| FB_Alarm | alarm/FB_Alarm.scl | 报警汇总/确认/首出（优先 ProDiag 监督） |
| FB_Hmi | hmi/FB_Hmi.scl | 触摸屏请求握手/心跳/权限 |
| 公共 UDT | common/UDT_Common.scl | 先导入，再导入各 FB |

TecUnit 管工艺与联锁并写设备 Cmd；Device FB 管动作状态；Alarm/Hmi 横向服务；
IO Map 管物理地址。变频与普通电机上层接口统一，TecUnit 不感知底层。

## 统一接口
每块 `Cmd/Config/In` 输入（只读）+ `Status/Diag/Out` 输出（本块唯一写者），
不用巨大 VAR_IN_OUT 混合结构。Common 公共结构 + 专属字段。

- Mode：0 OFF / 10 MANUAL / 20 AUTO / 30 SETUP / 40 SERVICE
- Owner：0 NONE / 10 HMI / 20 AUTO / 30 LOCAL / 40 SERVICE / 50 SYSTEM
- State：0 INIT/10 DISABLED/20 NOT_READY/30 READY/40 STARTING/50 EXECUTING/
  60 ACTIVE/70 STOPPING/90 FAULT/100 RESETTING
- Result：0 NONE/10 ACCEPTED/20 COMPLETED/30 REJECTED/40 ABORTED/50 FAILED
- 命令握手：ReqId 变化=新命令（0 保留）；ControlEpoch 切换废旧命令不继承；
  Done 保持型；首出 ErrorCode 锁存，Reset 且原因消失才清。
- 故障码段：1000 公共 / 2000 气缸 / 3000 电机 / 4000 报警 / 5000 HMI /
  8101-8109 变频桥接 / 9000 Modbus 底层。

## 一变量一写者
区域 Mode=OpModeArea 写；设备 Cmd=TecUnit 写；Status/Diag/Out=设备 FB 写；
Config=配置层写；HMI 原始请求=面板写、转发与应答=FB_Hmi 写；
报警记录=FB_Alarm 写、Sources=FC_AlarmSourceMap 写；
物理 %Q=IO 层写。禁止 HMI 直写 Cmd/Status、报警块清设备故障、
自动流程直写 %Q、双 FB 写同输出、多 OB 调同一有状态实例。

## OB1 12 阶段调度
00 SystemTime → 10 InputMap → 20 HmiRxSnapshot → 30 FB_Hmi →
40 RequestRoute → 50 OpModeArea → 60 TecUnit（60.1 FB_Motor /
60.2 FB_MotorVfdBridge / 气缸）→ 65 VfdMbSubmit → 66 Modbus 轮询调度 →
70 AreaAggregate → 80 AlarmSourceMap → 90 FB_Alarm →
100 HmiPublish → 110 OutputMap。
禁止为消延迟重复调用实例；OB100 启动 Mode=OFF、清命令会话、禁止自动恢复。

## 变频桥接规矩
命令入写队列（STOP 优先）→ 快照 Seq → Modbus 轮询执行 → 状态读回。
写成功≠已执行，须写后新反馈确认才 Done。离线 Running/Stopped 全 FALSE，
禁止解释为已停止；重连不恢复旧启动。桥禁止直操 MB_CLIENT，
只经轮询写提交接口。急停靠安全系统/STO，Modbus STOP 仅普通联动。
寄存器地址由 ProfileId 映射层填充，待寄存器表确认，不硬编码。

## P0 红线
急停后请求输出全清；断线/传感器矛盾进安全态；掉电无意外动作；
HMI 断连命令安全；报警去抖、确认正确、高等级真联锁；
safetyOk 丢失同周期撤销输出；正反向不同时为真；不自动重启。

## 导入与验收
TIA V21 外部源导入顺序：common/UDT_Common.scl → 各 FB。
编译后记录 1511 工作存储/扫描周期（Program Info），含 Modbus 130 站轮询。
验收见 docs/验收清单.md。触摸屏变量上限按具体型号核定
（Unified Comfort V20 项目变量 8000，Basic 1000，8000 非通用值）。

## 已拍板决策（2027-01-01）
- 电机第一版不含变频；变频电机走 Modbus TCP 轮询写入状态。
- 手动方式：持续按压、松手就停（电平命令，松手/切画面/断连清零）。
- 气缸干涉联锁：方向分开不用总许可，只禁进入冲突区方向、退出不禁防死锁；
  Config Mask 配干涉源（Bit0 对方气缸/Bit1 电机），In PermitMask 放行，
  动作中许可丢失锁存 2007/2008 不自动恢复，手动不旁路；
  两缸+电机共区用 FB_InterlockArbiter 仲裁（先到先得/占用优先/退出优先）。



## common/UDT_Common.scl

```scl
// ============================================================
// SICAR 四功能块 - 公共 UDT 与常量（自研建议命名，非西门子官方接口）
// 目标: CPU 1511-PN + TIA Portal V21，未 TIA 编译、未实机验证
// 导入顺序: 本文件 -> 各 FB。枚举用 USInt + 常量（SCL 外部源兼容写法）
// Mode: 0 OFF / 10 MANUAL / 20 AUTO / 30 SETUP / 40 SERVICE
// Owner:0 NONE/ 10 HMI / 20 AUTO / 30 LOCAL / 40 SERVICE / 50 SYSTEM
// State:0 INIT/10 DISABLED/20 NOT_READY/30 READY/40 STARTING/50 EXECUTING
//       60 ACTIVE/70 STOPPING/90 FAULT/100 RESETTING
// Result:0 NONE/10 ACCEPTED/20 COMPLETED/30 REJECTED/40 ABORTED/50 FAILED
// ============================================================
TYPE "UDT_CommonCmd"
STRUCT
    Enable : Bool;        // 使能（TecUnit 仲裁器写）
    Mode : USInt;         // 模式，见上
    Owner : USInt;        // 命令来源，见上
    Permit : Bool;        // 区域许可
    Stop : Bool := TRUE;  // 停止请求，默认 TRUE 安全
    ResetReqId : UDInt;   // 复位请求号，变化=新请求，0 保留
    ReqId : UDInt;        // 动作请求号，变化=新命令，0 保留
    ControlEpoch : UDInt; // 模式/Owner 切换递增，旧命令作废
END_STRUCT;
END_TYPE

TYPE "UDT_CommonStatus"
STRUCT
    ActualMode : USInt;
    ActualOwner : USInt;
    State : USInt;
    Ready : Bool;
    Busy : Bool;
    Done : Bool;          // 保持型，下一命令清除
    Fault : Bool;
    Warning : Bool;
    Inhibited : Bool;
    AckReqId : UDInt;     // 已接受的 ReqId
    DoneReqId : UDInt;    // 已完成的 ReqId
    AckResetReqId : UDInt;
    AckControlEpoch : UDInt;
    Result : USInt;
END_STRUCT;
END_TYPE

TYPE "UDT_CommonDiag"
STRUCT
    Valid : Bool;
    ErrorCode : UInt;     // 首出故障码锁存，Reset 且原因消失才清
    WarningCode : UInt;
    FaultBits : DWord;    // Bit0-3 公共，Bit8 起专属
    WarningBits : DWord;
    InhibitBits : DWord;  // 禁止原因位
    LastErrorCode : UInt;
    ErrorCount : UDInt;
    RejectCode : UInt;    // 命令拒绝原因
    RejectCount : UDInt;
END_STRUCT;
END_TYPE

TYPE "UDT_CommonConfig"
STRUCT
    Configured : Bool;    // FALSE 禁止动作（默认不投运）
    DeviceId : UInt;
    AreaId : UInt;
    UnitId : UInt;
    Installed : Bool;
    InterfaceVersion : Word := 16#0100;
    ConfigRevision : UInt;
END_STRUCT;
END_TYPE

TYPE "UDT_DeviceIn"
STRUCT
    IoValid : Bool;       // IO 快照有效
    SafetyPermit : Bool;  // 安全系统许可信号（非安全功能替代，急停在 F 程序/硬件）
    InterlockOk : Bool;   // 工艺联锁
    ExternalFault : Bool; // 气缸块:TRUE进故障锁存2006,原因消失+Reset才清
END_STRUCT;
END_TYPE

// ---------- 气缸 ----------
TYPE "UDT_CylinderCmd"
STRUCT
    Common : "UDT_CommonCmd";
    Action : USInt;       // 0 NONE / 10 EXTEND / 20 RETRACT / 30 STOP
END_STRUCT;
END_TYPE
TYPE "UDT_CylinderStatus"
STRUCT
    Common : "UDT_CommonStatus";
    Extended : Bool; Retracted : Bool;
    Extending : Bool; Retracting : Bool;
    Position : USInt;     // 0 未知/10 缩回/20 中间/30 伸出/90 矛盾
    TargetPosition : USInt;
    CycleCount : UDInt;
    // ---- 干涉联锁（末尾追加，旧字段不变）----
    ExtendInterlockOk : Bool;  // 伸出方向干涉许可已满足（含OnDelay）
    RetractInterlockOk : Bool; // 缩回方向干涉许可已满足
    InterlockTrip : Bool;      // 动作中许可丢失已锁存，Reset才清
    SafeRetracted : Bool;      // 缩回到位且不忙，供电机启动许可（须传感器到位）
END_STRUCT;
END_TYPE
TYPE "UDT_CylinderDiag"
STRUCT
    Common : "UDT_CommonDiag";
    ExtendTimeout : Bool; RetractTimeout : Bool;
    SensorConflict : Bool; PositionLost : Bool;
    AirPressureLow : Bool; ConfigInvalid : Bool;
    // ---- 干涉联锁诊断 ----
    ExtendBlockedMask : DWord;  // 正在阻挡伸出的干涉源位图，HMI点名用
    RetractBlockedMask : DWord; // 正在阻挡缩回的干涉源位图
    TripSourceMask : DWord;     // 动作中许可丢失时的阻挡源快照
    TripDirection : USInt;      // 0无/10伸出中丢失/20缩回中丢失
END_STRUCT;
END_TYPE
TYPE "UDT_CylinderConfig"
STRUCT
    Common : "UDT_CommonConfig";
    ValveType : USInt;    // 0 未配置/10 单电控弹簧复位/20 双电控/30 三位中封
    ExtendTimeout : Time := T#5s;
    RetractTimeout : Time := T#5s;
    SensorFilterTime : Time := T#50ms;
    SwitchDelay : Time := T#100ms; // MonitorPosition=FALSE时无传感器动作完成延时,须>最慢动作时间
    MonitorPosition : Bool := TRUE; // TRUE传感器判到位+超时;FALSE开环延时SwitchDelay视为到位
    MonitorAirPressure : Bool;
    StopPolicy : USInt;   // 0 未配置禁止投运/10 全断电/20 保持输出
    // ---- 干涉联锁配置（末尾追加）----
    // 位=干涉源启用：Bit0 对方气缸 / Bit1 电机 / Bit2..31 扩展（门/机器人/治具等）
    // Mask=0 表示该方向无干涉，旧行为兼容。方向分开：只禁进入冲突区方向，
    // 退出方向不禁防死锁；缩回是否真是退出方向须按机械布局确认后再这样配。
    ExtendInterlockMask : DWord;
    RetractInterlockMask : DWord;
    InterlockOnDelay : Time := T#50ms; // 许可接通延时防抖，丢失立即生效
END_STRUCT;
END_TYPE
TYPE "UDT_CylinderIn"
STRUCT
    Common : "UDT_DeviceIn";
    SensorExtended : Bool; SensorRetracted : Bool; AirPressureOk : Bool;
    // ---- 干涉联锁许可（末尾追加，TecUnit/仲裁器写）----
    // 位=该干涉源已放行：Bit0 对方气缸安全 / Bit1 电机已停稳 / 其余扩展
    // 电机放行须实际Stopped反馈（NOT Running且反馈有效），禁止命令回显。
    ExtendPermitMask : DWord;
    RetractPermitMask : DWord;
    InterlockConfigValid : Bool; // TecUnit确认联锁接线/配置有效；Mask<>0而此为FALSE报2009
END_STRUCT;
END_TYPE
TYPE "UDT_CylinderOut"
STRUCT
    ValveExtend : Bool; ValveRetract : Bool; // 双输出不得同 TRUE
END_STRUCT;
END_TYPE

// ---------- 电机（普通接触器，第一版不含变频） ----------
TYPE "UDT_MotorCmd"
STRUCT
    Common : "UDT_CommonCmd";
    Action : USInt;       // 0 NONE/10 FORWARD/20 REVERSE/30 STOP
END_STRUCT;
END_TYPE
TYPE "UDT_MotorStatus"
STRUCT
    Common : "UDT_CommonStatus";
    Running : Bool;       // 必须来自反馈，禁止命令回显
    Forward : Bool; Reverse : Bool; Stopped : Bool;
    Direction : Int;      // 1 正/-1 反/0 停/未知
    StartCount : UDInt; RunTimeSec : UDInt;
END_STRUCT;
END_TYPE
TYPE "UDT_MotorDiag"
STRUCT
    Common : "UDT_CommonDiag";
    StartTimeout : Bool; StopTimeout : Bool; Overload : Bool;
    FeedbackConflict : Bool; UnexpectedRun : Bool; FeedbackLost : Bool;
    ConfigInvalid : Bool;
END_STRUCT;
END_TYPE
TYPE "UDT_MotorConfig"
STRUCT
    Common : "UDT_CommonConfig";
    MotorType : USInt;    // 10 单向/20 双向
    StartTimeout : Time := T#3s;
    StopTimeout : Time := T#3s;
    ReverseDelay : Time := T#1s;   // 换向死区，先停确认再延时
    FeedbackFilterTime : Time := T#50ms;
    MinStopTime : Time := T#500ms;
    MonitorOverload : Bool := TRUE;
END_STRUCT;
END_TYPE
TYPE "UDT_MotorIn"
STRUCT
    Common : "UDT_DeviceIn";
    FeedbackForward : Bool; FeedbackReverse : Bool;
    OverloadTrip : Bool;  // 热继，常闭触点调用前取反
END_STRUCT;
END_TYPE
TYPE "UDT_MotorOut"
STRUCT
    ContactorForward : Bool; ContactorReverse : Bool; // 软件互锁+硬件互锁
END_STRUCT;
END_TYPE

// ---------- 变频桥接（走 Modbus TCP 轮询，禁止直操 MB_CLIENT） ----------
TYPE "UDT_VfdMbRequest"
STRUCT
    Valid : Bool; StationId : UInt;
    ReqId : UDInt; ControlEpoch : UDInt; WriteSeq : UDInt;
    Priority : USInt;     // STOP30 > 复位20 > 启动/调速10
    Action : USInt;       // 10正转/20反转/30停止，映射层译寄存器
    FunctionCode : USInt; Address : UDInt; Quantity : UInt;
    Payload : Array[1..32] of Word;
    Idempotent : Bool;
END_STRUCT;
END_TYPE
TYPE "UDT_VfdMbFeedback"
STRUCT
    Accepted : Bool; Rejected : Bool; RejectReason : UInt;
    AckSeq : UDInt; WriteSuccess : Bool; ExecutionUnknown : Bool;
    Online : Bool; ReadValid : Bool; ReadAge : Time;
    ReadAfterWriteSeq : UDInt; // 写后新反馈因果标记
    StatusWord : Word; FaultCode : Word; MbStatus : Word;
    SpeedActualHz : Real; Running : Bool; Direction : Int;
END_STRUCT;
END_TYPE

// ---------- 报警 ----------
TYPE "UDT_AlarmSource"
STRUCT
    Id : UInt;            // 报警号，发布后不复用
    Severity : USInt;     // 10 INFO/20 WARNING/30 FAULT/40 CRITICAL
    Active : Bool;        // 触发条件（调用方去抖后）
    RequireAck : Bool;
END_STRUCT;
END_TYPE
TYPE "UDT_AlarmRecord"
STRUCT
    Id : UInt; Severity : USInt;
    Active : Bool; Acked : Bool;
    OccurrenceCount : UDInt;
END_STRUCT;
END_TYPE

// ---------- 触摸屏 ----------
TYPE "UDT_HmiRequest"
STRUCT
    ProtocolVersion : Word; PanelId : UInt; SessionId : UDInt;
    RequestId : UDInt;    // 先写内容，最后提交 RequestId
    AreaId : UInt; UnitId : UInt; DeviceId : UInt;
    RequestType : USInt;  // 10 手动/20 模式/30 停止/40 复位/50 单确认/60 全确认
    Action : USInt; RequestedMode : USInt; TargetAlarmId : UInt;
END_STRUCT;
END_TYPE
TYPE "UDT_HmiResponse"
STRUCT
    SessionId : UDInt; AckRequestId : UDInt;
    Result : USInt; RejectCode : UInt;
END_STRUCT;
END_TYPE

```


## cylinder/README.md

# FB_Cylinder 气缸功能块

> 自研建议命名，未 TIA 编译、未实机验证。CPU 1511-PN + TIA V21。

## 引脚表
| 名称 | 方向 | 类型 | 说明 |
|---|---|---|---|
| Cmd | Input | UDT_CylinderCmd | Action 0无/10伸出/20缩回/30停止，含 Common 握手 |
| Config | Input | UDT_CylinderConfig | ValveType 10单电控/20双电控/30三位中封，超时，StopPolicy |
| In | Input | UDT_CylinderIn | 两端磁开、气压、SafetyPermit、联锁 |
| Status | Output | UDT_CylinderStatus | 位置/动作中/Done/周期计数 |
| Diag | Output | UDT_CylinderDiag | 超时/冲突/低压/首出码 |
| Out | Output | UDT_CylinderOut | ValveExtend/ValveRetract 不得同 TRUE |

## 状态机
READY(30) --伸出/缩回命令--> EXECUTING(50) --到位--> READY；超时/冲突/低压 --> FAULT(90) --Reset且原因消失--> READY。模式切换废旧命令。

## 代码讲解（REGION）
- S01 传感器滤波与位置判定：两端同 TRUE=矛盾(90)。
- S02 配置与许可：未配置/StopPolicy=0 禁止投运。
- S03 切换废旧命令、复位清首出。
- S04 故障首出锁存不覆盖。
- S05 命令接受与停止收尾：Stop/禁止时动作中回 READY(30)、Result=40 取消、不报超时（手动松手停靠此收尾，手动工位 StopPolicy 用 10）。StopPolicy 10 全断电/20 保持夹紧；故障/禁止无条件断电。单电控断电弹簧复位会动作，须评估夹伤/掉件。
- S06 输出与超时 TON，到位 Done。单电控伸出到位保持通电夹紧（不被弹簧推回），缩回/停止/故障/禁止才断电；双电控按 StopPolicy 到位断电或保持。MonitorPosition=FALSE 时无传感器开环：延时 SwitchDelay 视为到位，不做超时判定。
- S07 状态汇总唯一写者。

## 报警
2001 伸出超时 / 2002 缩回超时 / 2003 传感器冲突 / 2005 气压低 / 2006 外部故障 / 2007 伸出中干涉许可丢失 / 2008 缩回中干涉许可丢失 / 2009 干涉联锁配置无效。启动前干涉阻挡 RejectCode=4 不锁存故障。中文文本：工位+设备+现象+处理提示，如「夹紧气缸伸出超时，查气压与磁性开关」。

## HMI
设备弹窗绑定 Status/Diag 整包：伸缩状态、磁开、气压、超时、手动按钮、禁止原因。
## 测试
拔阀线圈、两端磁开同 1、阻挡超时、急停恢复不续跑、掉电重启安全态、单电控到位保持夹紧、手动松手停不报超时、ExternalFault 报 2006、无传感器 SwitchDelay 完成、干涉阻挡 RejectCode=4、动作中抽许可报 2007/2008 且不自动恢复、Mask<>0 未确认配置报 2009、两缸抢区先到先得、电机未停稳气缸不伸、气缸未 SafeRetracted 电机不启动。
## 干涉联锁（方向分开，不用总许可）
只禁进入冲突区方向、退出方向不禁防死锁（缩回是否退出须机械确认）。
- Config：`ExtendInterlockMask/RetractInterlockMask` DWORD，位=干涉源启用（Bit0 对方气缸、Bit1 电机、其余扩展），`InterlockOnDelay` 默认 50ms（接通延时、丢失立即）。Mask=0 无干涉旧行为兼容。
- In：`ExtendPermitMask/RetractPermitMask`（位=该源已放行，TecUnit/仲裁器写；电机放行须实际 Stopped 反馈禁命令回显）、`InterlockConfigValid`（Mask<>0 而 FALSE 报 2009）。
- Status：`ExtendInterlockOk/RetractInterlockOk/InterlockTrip/SafeRetracted`（缩回到位且不忙，供电机启动许可）。
- Diag：`ExtendBlockedMask/RetractBlockedMask/TripSourceMask/TripDirection`，HMI 按位点名阻挡设备。
- 逻辑：Blocked=ConfigMask AND NOT PermitMask；启动前阻挡 RejectCode=4 不锁存、阻断期不计超时；动作中许可丢失锁存 2007/2008、停输出按 StopPolicy、不自动恢复、Reset≠Start 须重新发命令。手动同联锁不旁路。
- 两缸+电机共区用 `FB_InterlockArbiter.scl`：先到先得、占用优先、退出优先，生成 PermitMask。



## cylinder/FB_Cylinder.scl

```scl
// FB_Cylinder 气缸功能块（自研，未 TIA 编译/未实机）
// 单/双电控一个块 ValveType 区分；超时/传感器冲突/互锁进 FAULT 首出锁存
FUNCTION_BLOCK "FB_Cylinder"
{ S7_Optimized_Access := 'TRUE' }
VERSION : 0.2
VAR_INPUT
    Cmd : "UDT_CylinderCmd";
    Config : "UDT_CylinderConfig";
    In : "UDT_CylinderIn";
END_VAR
VAR_OUTPUT
    Status : "UDT_CylinderStatus";
    Diag : "UDT_CylinderDiag";
    Out : "UDT_CylinderOut";
END_VAR
VAR
    statState : USInt;
    statLastReqId : UDInt;
    statLastResetReqId : UDInt;
    statEpoch : UDInt;
    statTarget : USInt;
    tonExtend : TON;
    tonRetract : TON;
    tonFilterExt : TON;
    tonFilterRet : TON;
    tonSwitch : TON; // 无位置传感器时动作完成延时
    tonInterlockExt : TON; // 伸出许可接通延时（丢失立即）
    tonInterlockRet : TON; // 缩回许可接通延时（丢失立即）
    statInterlockTrip : Bool;
END_VAR
BEGIN
REGION S01 传感器滤波与位置判定
    #tonFilterExt(IN := #In.SensorExtended, PT := #Config.SensorFilterTime);
    #tonFilterRet(IN := #In.SensorRetracted, PT := #Config.SensorFilterTime);
    #Status.Extended := #tonFilterExt.Q;
    #Status.Retracted := #tonFilterRet.Q;
    #Diag.SensorConflict := #Config.MonitorPosition AND #Status.Extended AND #Status.Retracted; // 无传感器不判冲突
    IF #Diag.SensorConflict THEN #Status.Position := 90;
    ELSIF #Status.Extended THEN #Status.Position := 30;
    ELSIF #Status.Retracted THEN #Status.Position := 10;
    ELSE #Status.Position := 20; END_IF;
END_REGION
REGION S02 配置与许可检查
    #Diag.ConfigInvalid := (NOT #Config.Common.Configured)
        OR (#Config.ValveType = 0) OR (#Config.StopPolicy = 0)
        OR (#Config.MonitorPosition AND ((#Config.ExtendTimeout <= T#0ms) OR (#Config.RetractTimeout <= T#0ms)))
        OR ((NOT #Config.MonitorPosition) AND (#Config.SwitchDelay <= T#0ms)); // 无传感器靠SwitchDelay判完成
    #Status.Common.Inhibited := #Diag.ConfigInvalid OR (NOT #In.Common.IoValid)
        OR (NOT #In.Common.SafetyPermit) OR (NOT #In.Common.InterlockOk)
        OR (NOT #Cmd.Common.Enable) OR (NOT #Cmd.Common.Permit)
        OR (#Cmd.Common.Mode = 0);
    #Diag.AirPressureLow := #Config.MonitorAirPressure AND (NOT #In.AirPressureOk);
    // 干涉联锁：Blocked=启用的干涉源 AND 未放行的源。方向分开不用总许可，
    // 只禁进入冲突区方向、退出方向不禁防死锁（缩回是否退出须机械确认）。
    // 手动同联锁不旁路。阻断期动作未启动，超时自然不计。
    #Diag.ExtendBlockedMask := #Config.ExtendInterlockMask AND (NOT #In.ExtendPermitMask);
    #Diag.RetractBlockedMask := #Config.RetractInterlockMask AND (NOT #In.RetractPermitMask);
    // 许可经OnDelay接通防抖，丢失立即（TON的IN变FALSE输出立刻FALSE）
    #tonInterlockExt(IN := (#Diag.ExtendBlockedMask = 16#00000000), PT := #Config.InterlockOnDelay);
    #tonInterlockRet(IN := (#Diag.RetractBlockedMask = 16#00000000), PT := #Config.InterlockOnDelay);
    #Status.ExtendInterlockOk := (#Config.ExtendInterlockMask = 16#00000000) OR #tonInterlockExt.Q;
    #Status.RetractInterlockOk := (#Config.RetractInterlockMask = 16#00000000) OR #tonInterlockRet.Q;
    // 配了干涉源却没确认接线有效=配置无效，防漏接PermitMask假放行/假阻挡
    IF ((#Config.ExtendInterlockMask <> 16#00000000) OR (#Config.RetractInterlockMask <> 16#00000000))
       AND (NOT #In.InterlockConfigValid) THEN
        #Status.ExtendInterlockOk := FALSE;
        #Status.RetractInterlockOk := FALSE;
    END_IF;
END_REGION
REGION S03 模式切换废旧命令与复位
    IF #Cmd.Common.ControlEpoch <> #statEpoch THEN
        #statEpoch := #Cmd.Common.ControlEpoch;
        #statLastReqId := #Cmd.Common.ReqId; // 旧命令不继承
        IF #statState <> 90 THEN #statState := 30; END_IF;
        #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE;
    END_IF;
    IF (#Cmd.Common.ResetReqId <> 0)
       AND (#Cmd.Common.ResetReqId <> #statLastResetReqId) THEN
        #statLastResetReqId := #Cmd.Common.ResetReqId;
        // 原因消失才清首出：无冲突、无低压、配置有效
        // 联锁跳闸复位还须阻挡源消失；Reset只清故障不启动（Reset≠Start），须重新发命令
        IF (NOT #Diag.SensorConflict) AND (NOT #Diag.AirPressureLow)
           AND (NOT #Diag.ConfigInvalid) AND (NOT #In.Common.ExternalFault)
           AND (#Diag.ExtendBlockedMask = 16#00000000)
           AND (#Diag.RetractBlockedMask = 16#00000000)
           AND (#In.InterlockConfigValid OR ((#Config.ExtendInterlockMask = 16#00000000)
                AND (#Config.RetractInterlockMask = 16#00000000))) THEN
            #Diag.Common.ErrorCode := 0; #Diag.Common.FaultBits := 0;
            #Diag.ExtendTimeout := FALSE; #Diag.RetractTimeout := FALSE;
            #statInterlockTrip := FALSE;
            #Diag.TripSourceMask := 16#00000000; #Diag.TripDirection := 0;
            #statState := 30;
            #Status.Common.AckResetReqId := #Cmd.Common.ResetReqId;
        END_IF;
    END_IF;
END_REGION
REGION S04 故障锁存（首出不覆盖）
    IF #Diag.SensorConflict AND (#Diag.Common.ErrorCode = 0) THEN
        #Diag.Common.ErrorCode := 2003; #statState := 90;
    END_IF;
    IF #Diag.AirPressureLow AND (#Diag.Common.ErrorCode = 0) THEN
        #Diag.Common.ErrorCode := 2005; #statState := 90;
    END_IF;
    IF #In.Common.ExternalFault AND (#Diag.Common.ErrorCode = 0) THEN
        #Diag.Common.ErrorCode := 2006; #statState := 90; // 外部故障首出锁存
    END_IF;
    IF (((#Config.ExtendInterlockMask <> 16#00000000) OR (#Config.RetractInterlockMask <> 16#00000000))
        AND (NOT #In.InterlockConfigValid)) AND (#Diag.Common.ErrorCode = 0) THEN
        #Diag.Common.ErrorCode := 2009; #statState := 90; // 干涉联锁配置无效
    END_IF;
    // 动作中许可丢失：锁存跳闸不自动恢复，停输出按StopPolicy
    // （StopPolicy=20保持输出，单电控不擅自掉电弹簧回弹；=10全断电）
    IF (#statState = 50) AND (#statTarget = 30) AND (NOT #Status.ExtendInterlockOk)
       AND (#Config.ExtendInterlockMask <> 16#00000000) THEN
        #statInterlockTrip := TRUE;
        #Diag.TripSourceMask := #Diag.ExtendBlockedMask; #Diag.TripDirection := 10;
        IF #Diag.Common.ErrorCode = 0 THEN #Diag.Common.ErrorCode := 2007; END_IF;
        #statState := 90;
        IF #Config.StopPolicy = 10 THEN #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE; END_IF;
    END_IF;
    IF (#statState = 50) AND (#statTarget = 10) AND (NOT #Status.RetractInterlockOk)
       AND (#Config.RetractInterlockMask <> 16#00000000) THEN
        #statInterlockTrip := TRUE;
        #Diag.TripSourceMask := #Diag.RetractBlockedMask; #Diag.TripDirection := 20;
        IF #Diag.Common.ErrorCode = 0 THEN #Diag.Common.ErrorCode := 2008; END_IF;
        #statState := 90;
        IF #Config.StopPolicy = 10 THEN #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE; END_IF;
    END_IF;
    IF (#statState = 90) AND ((NOT #statInterlockTrip) OR (#Config.StopPolicy = 10)) THEN
        #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE;
    END_IF;
END_REGION
REGION S05 新命令接受
    IF (#Cmd.Common.ReqId <> 0) AND (#Cmd.Common.ReqId <> #statLastReqId)
       AND (#statState <> 90) AND (NOT #Status.Common.Inhibited)
       AND (NOT #Cmd.Common.Stop) THEN
        #statLastReqId := #Cmd.Common.ReqId;
        #Status.Common.Done := FALSE;
        // 启动前干涉阻挡：RejectCode=4拒绝不锁存故障，HMI看BlockedMask点名阻挡源
        IF (#Cmd.Action = 10) AND (NOT #Status.ExtendInterlockOk) THEN
            #Diag.Common.RejectCode := 4; #Status.Common.Result := 30;
        ELSIF (#Cmd.Action = 20) AND (NOT #Status.RetractInterlockOk) THEN
            #Diag.Common.RejectCode := 4; #Status.Common.Result := 30;
        ELSIF #Cmd.Action = 10 THEN
            #Status.Common.AckReqId := #Cmd.Common.ReqId;
            #statTarget := 30; #statState := 50;
        ELSIF #Cmd.Action = 20 THEN
            #Status.Common.AckReqId := #Cmd.Common.ReqId;
            #statTarget := 10; #statState := 50;
        ELSIF #Cmd.Action = 30 THEN
            #Status.Common.AckReqId := #Cmd.Common.ReqId;
            #statState := 30; #Status.Common.Result := 40; // 停止命令=取消，退出方向永不禁
            IF #Config.StopPolicy = 10 THEN #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE; END_IF;
        ELSE #Diag.Common.RejectCode := 1; END_IF;
    END_IF;
    IF #Cmd.Common.Stop OR #Status.Common.Inhibited OR (#statState = 90) THEN
        // 喊停/禁止收尾:动作中回READY,Busy随状态清,Extending/Retracting在S06变FALSE,
        // 超时TON的IN随之FALSE自然复位,不报超时;Done不置,Result=40 ABORTED(取消)
        // 手动持续按压松手停:上层松手置Stop=TRUE,靠这里收尾
        IF (#statState = 50) AND (#statState <> 90) THEN
            #statState := 30;
            #Status.Common.Done := FALSE;
            #Status.Common.Result := 40;
        END_IF;
        // 停止策略:10 全断电;20 保持输出(保持夹紧);故障/禁止无条件断电
        // 单电控断电弹簧复位会动作,须评估夹伤/掉件
        IF (#Config.StopPolicy = 10) OR ((#statState = 90) AND (NOT #statInterlockTrip))
           OR #Status.Common.Inhibited THEN
            #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE;
        END_IF;
    END_IF;
END_REGION
REGION S06 动作输出与超时
    #Status.Extending := (#statState = 50) AND (#statTarget = 30);
    #Status.Retracting := (#statState = 50) AND (#statTarget = 10);
    IF #statState = 50 THEN
        IF #statTarget = 30 THEN
            #Out.ValveExtend := TRUE; #Out.ValveRetract := FALSE;
        ELSE
            #Out.ValveRetract := (#Config.ValveType <> 10);
            #Out.ValveExtend := FALSE;
        END_IF;
    END_IF;
    #tonExtend(IN := #Config.MonitorPosition AND #Status.Extending AND (NOT #Status.Extended),
               PT := #Config.ExtendTimeout);
    #tonRetract(IN := #Config.MonitorPosition AND #Status.Retracting AND (NOT #Status.Retracted),
                PT := #Config.RetractTimeout);
    IF #tonExtend.Q THEN
        #Diag.ExtendTimeout := TRUE; #statState := 90;
        IF #Diag.Common.ErrorCode = 0 THEN #Diag.Common.ErrorCode := 2001; END_IF;
        #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE;
    END_IF;
    IF #tonRetract.Q THEN
        #Diag.RetractTimeout := TRUE; #statState := 90;
        IF #Diag.Common.ErrorCode = 0 THEN #Diag.Common.ErrorCode := 2002; END_IF;
        #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE;
    END_IF;
    // 无位置传感器(MonitorPosition=FALSE):不做超时/传感器到位判定,
    // 输出后延时SwitchDelay视为到位(开环,SwitchDelay须按最慢动作时间留裕量)
    #tonSwitch(IN := (#statState = 50) AND (NOT #Config.MonitorPosition),
               PT := #Config.SwitchDelay);
    // 到位完成
    IF (#statState = 50) AND
       ((#Config.MonitorPosition AND (((#statTarget = 30) AND #Status.Extended)
        OR ((#statTarget = 10) AND #Status.Retracted)))
        OR ((NOT #Config.MonitorPosition) AND #tonSwitch.Q)) THEN
        #statState := 30; #Status.Common.Done := TRUE;
        #Status.Common.DoneReqId := #statLastReqId;
        #Status.Common.Result := 20;
        #Status.CycleCount := #Status.CycleCount + 1;
        // 单电控伸出到位保持通电夹紧,不再断电被弹簧推回;
        // 直到缩回命令/停止(StopPolicy=10)/故障/禁止才断电
        // 双电控/三位:StopPolicy=10到位断电靠阀芯记忆保持,=20保持输出
        IF (#Config.ValveType <> 10) AND (#Config.StopPolicy = 10) THEN
            #Out.ValveExtend := FALSE; #Out.ValveRetract := FALSE;
        END_IF;
        IF (#Config.ValveType = 10) AND (#statTarget = 10) THEN
            #Out.ValveExtend := FALSE; // 单电控缩回靠弹簧
        END_IF;
    END_IF;
END_REGION
REGION S07 状态汇总（本块唯一写者）
    #Status.Common.State := #statState;
    #Status.Common.Fault := (#statState = 90);
    #Status.Common.Busy := (#statState = 50);
    #Status.Common.Ready := (#statState = 30) AND (NOT #Status.Common.Inhibited);
    #Status.Common.ActualMode := #Cmd.Common.Mode;
    #Status.Common.ActualOwner := #Cmd.Common.Owner;
    #Status.Common.AckControlEpoch := #statEpoch;
    #Status.TargetPosition := #statTarget;
    #Status.InterlockTrip := #statInterlockTrip;
    // 安全缩回：缩回到位且不忙，供电机启动许可（电机侧再与自身条件相与）
    #Status.SafeRetracted := #Status.Retracted AND (#statState <> 50)
        AND (NOT #Status.Extending) AND (NOT #Status.Retracting);
    #Diag.Common.Valid := TRUE;
    #Diag.Common.LastErrorCode := #Diag.Common.ErrorCode;
END_REGION
END_FUNCTION_BLOCK

```


## cylinder/FB_InterlockArbiter.scl

```scl
// FB_InterlockArbiter 干涉区资源仲裁（简版示例，自研，未 TIA 编译/未实机）
// 场景：两气缸 A/B + 一电机共用一个干涉区（如同一工位空间）。
// 规则：先到先得、占用优先、退出优先（退出/缩回不申请资源）。
// 输出 PermitMask 直接接各气缸 In.ExtendPermitMask：
//   Bit0 = 对方气缸安全，Bit1 = 电机已停稳。
// 电机停稳须实际反馈：MotorStopped = FeedbackValid AND NOT Running
//   AND Stopped（变频再加 Online/ReadValid），禁止用命令回显冒充停稳。
// 扩展：更多设备加 Owner 编号与请求位；多干涉区每区一个实例；
//   申请须一次全申请（要进区就一次申请全部资源），防分步申请死锁。
FUNCTION_BLOCK "FB_InterlockArbiter"
{ S7_Optimized_Access := 'TRUE' }
VERSION : 0.1
VAR_INPUT
    ReqA : Bool;          // A 申请进入干涉区（伸出前置 TRUE，缩回安全后 FALSE）
    ReqB : Bool;          // B 申请进入干涉区
    ReqMotor : Bool;      // 电机申请运转（启动前 TRUE，停稳后 FALSE）
    SafeA : Bool;         // A 安全位（接 FB_Cylinder Status.SafeRetracted）
    SafeB : Bool;         // B 安全位
    MotorStopped : Bool;  // 电机实际停稳反馈，见上
END_VAR
VAR_OUTPUT
    PermitMaskA : DWord;  // 接 A 缸 In.ExtendPermitMask
    PermitMaskB : DWord;  // 接 B 缸 In.ExtendPermitMask
    MotorPermit : Bool;   // 电机启动许可（两缸都安全才放行）
    Owner : USInt;        // 0 无 / 1 A / 2 B / 3 电机，HMI 显示谁占着
    ConfigValid : Bool;   // 接气缸 In.InterlockConfigValid
END_VAR
VAR
    statOwner : USInt;
END_VAR
BEGIN
REGION S01 释放资源（退出优先，释放不看申请顺序）
    // 占用者撤申请且回到安全位/停稳，才释放；没回安全位不释放防抢占
    IF (#statOwner = 1) AND (NOT #ReqA) AND #SafeA THEN #statOwner := 0; END_IF;
    IF (#statOwner = 2) AND (NOT #ReqB) AND #SafeB THEN #statOwner := 0; END_IF;
    IF (#statOwner = 3) AND (NOT #ReqMotor) AND #MotorStopped THEN #statOwner := 0; END_IF;
END_REGION
REGION S02 先到先得申请（区空闲且其余设备安全才授予）
    IF #statOwner = 0 THEN
        IF #ReqA AND #SafeB AND #MotorStopped THEN
            #statOwner := 1;
        ELSIF #ReqB AND #SafeA AND #MotorStopped THEN
            #statOwner := 2;
        ELSIF #ReqMotor AND #SafeA AND #SafeB THEN
            #statOwner := 3;
        END_IF;
    END_IF;
    // 同周期同时申请按 A>B>电机固定优先级，结果确定不抖动；
    // 工艺上谁优先按节拍改这里，改完注释写明。
END_REGION
REGION S03 生成 PermitMask（占用优先：占用者全放行，其余被挡）
    #PermitMaskA := 16#00000000;
    #PermitMaskB := 16#00000000;
    // A 的 Bit0：B 安全且 B 没占区；Bit1：电机停稳且电机没占区
    IF #SafeB AND (#statOwner <> 2) THEN
        #PermitMaskA := #PermitMaskA OR 16#00000001;
    END_IF;
    IF #MotorStopped AND (#statOwner <> 3) THEN
        #PermitMaskA := #PermitMaskA OR 16#00000002;
    END_IF;
    // B 同理
    IF #SafeA AND (#statOwner <> 1) THEN
        #PermitMaskB := #PermitMaskB OR 16#00000001;
    END_IF;
    IF #MotorStopped AND (#statOwner <> 3) THEN
        #PermitMaskB := #PermitMaskB OR 16#00000002;
    END_IF;
    // 占用者本人不被自己挡：A 占区时 A 全放行（动作中许可不丢失）
    IF #statOwner = 1 THEN #PermitMaskA := 16#00000003; END_IF;
    IF #statOwner = 2 THEN #PermitMaskB := 16#00000003; END_IF;
    // 电机：两缸都安全且电机已拿到资源才许启动
    #MotorPermit := (#statOwner = 3) AND #SafeA AND #SafeB;
    #Owner := #statOwner;
    #ConfigValid := TRUE; // 本块在运行即接线有效；不用仲裁时由 TecUnit 置位
END_REGION
END_FUNCTION_BLOCK

```


## motor/README.md

# FB_Motor 电机功能块（不含变频）

> 自研建议命名，未 TIA 编译、未实机验证。CPU 1511-PN + TIA V21。

## 引脚表
| 名称 | 方向 | 类型 | 说明 |
|---|---|---|---|
| Cmd | Input | UDT_MotorCmd | Action 10正转/20反转/30停止 |
| Config | Input | UDT_MotorConfig | MotorType 10单向/20双向，超时，换向死区 |
| In | Input | UDT_MotorIn | 正反反馈、热继（常闭取反）、联锁 |
| Status | Output | UDT_MotorStatus | Running 来自反馈、方向、启动次数、运行时 |
| Diag | Output | UDT_MotorDiag | 启动/停止超时、过载、反馈冲突 |
| Out | Output | UDT_MotorOut | 接触器正/反，软件+硬件互锁 |

## 状态机
READY(30) --> STARTING(40) --反馈确认--> ACTIVE(60) --停止--> STOPPING(70) --反馈停--> READY；热继/冲突/超时 --> FAULT(90)。

## 代码讲解（REGION）
- S01 反馈与热继立即故障。
- S02 切换废旧命令、复位须已停止。
- S03 运行中禁止直接翻转，单向拒绝反转。
- S04 换向先停确认+死区，软件互锁兜底，启动/停止超时。
- S05 状态汇总。

## 报警
3001 启动超时 / 3002 停止超时 / 3003 过载热继 / 3004 反馈冲突 / 3006 正反同输出。
变频电机见 FB_MotorVfdBridge：走 Modbus 轮询，故障码 8101-8109。

## HMI
弹窗：运行/方向/故障、启停反转复位、电流频率（变频读回）、禁止原因。
## 测试
拔反馈、热继动作、换向、急停不续跑、掉电不意外启机。



## motor/FB_Motor.scl

```scl
// FB_Motor 普通电机功能块（第一版不含变频；变频走 FB_MotorVfdBridge+Modbus）
// 正反转先停确认+死区延时；热继立即故障；Running 来自反馈
FUNCTION_BLOCK "FB_Motor"
{ S7_Optimized_Access := 'TRUE' }
VERSION : 0.1
VAR_INPUT
    Cmd : "UDT_MotorCmd";
    Config : "UDT_MotorConfig";
    In : "UDT_MotorIn";
END_VAR
VAR_OUTPUT
    Status : "UDT_MotorStatus";
    Diag : "UDT_MotorDiag";
    Out : "UDT_MotorOut";
END_VAR
VAR
    statState : USInt; // 30 READY/40 STARTING/60 ACTIVE/70 STOPPING/90 FAULT
    statLastReqId : UDInt;
    statLastResetReqId : UDInt;
    statEpoch : UDInt;
    statTargetDir : Int;
    tonStart : TON; tonStop : TON; tonReverse : TON; tonRunTime : TON;
END_VAR
BEGIN
REGION S01 反馈与故障判定
    #Status.Forward := #In.FeedbackForward;
    #Status.Reverse := #In.FeedbackReverse;
    #Status.Running := #In.FeedbackForward OR #In.FeedbackReverse;
    #Status.Stopped := NOT #Status.Running;
    #Diag.FeedbackConflict := #In.FeedbackForward AND #In.FeedbackReverse;
    #Diag.Overload := #Config.MonitorOverload AND #In.OverloadTrip;
    IF #Status.Forward THEN #Status.Direction := 1;
    ELSIF #Status.Reverse THEN #Status.Direction := -1;
    ELSE #Status.Direction := 0; END_IF;
    #Diag.ConfigInvalid := (NOT #Config.Common.Configured)
        OR (#Config.MotorType = 0)
        OR (#Config.StartTimeout <= T#0ms);
    #Status.Common.Inhibited := #Diag.ConfigInvalid
        OR (NOT #In.Common.IoValid) OR (NOT #In.Common.SafetyPermit)
        OR (NOT #In.Common.InterlockOk) OR (NOT #Cmd.Common.Enable)
        OR (NOT #Cmd.Common.Permit) OR (#Cmd.Common.Mode = 0);
    IF (#Diag.Overload OR #Diag.FeedbackConflict)
       AND (#Diag.Common.ErrorCode = 0) THEN
        IF #Diag.Overload THEN #Diag.Common.ErrorCode := 3003;
        ELSE #Diag.Common.ErrorCode := 3004; END_IF;
        #statState := 90;
    END_IF;
END_REGION
REGION S02 切换废旧命令与复位
    IF #Cmd.Common.ControlEpoch <> #statEpoch THEN
        #statEpoch := #Cmd.Common.ControlEpoch;
        #statLastReqId := #Cmd.Common.ReqId;
        #Out.ContactorForward := FALSE; #Out.ContactorReverse := FALSE;
        IF #statState <> 90 THEN #statState := 30; END_IF;
    END_IF;
    IF (#Cmd.Common.ResetReqId <> 0)
       AND (#Cmd.Common.ResetReqId <> #statLastResetReqId) THEN
        #statLastResetReqId := #Cmd.Common.ResetReqId;
        IF (NOT #Diag.Overload) AND (NOT #Diag.FeedbackConflict)
           AND #Status.Stopped THEN
            #Diag.Common.ErrorCode := 0; #Diag.Common.FaultBits := 0;
            #Diag.StartTimeout := FALSE; #Diag.StopTimeout := FALSE;
            #statState := 30;
            #Status.Common.AckResetReqId := #Cmd.Common.ResetReqId;
        END_IF;
    END_IF;
END_REGION
REGION S03 命令接受（运行中禁止直接翻转）
    IF (#Cmd.Common.ReqId <> 0) AND (#Cmd.Common.ReqId <> #statLastReqId)
       AND (#statState <> 90) THEN
        #statLastReqId := #Cmd.Common.ReqId;
        #Status.Common.AckReqId := #Cmd.Common.ReqId;
        #Status.Common.Done := FALSE;
        IF #Cmd.Action = 30 THEN
            #statState := 70; #statTargetDir := 0;
        ELSIF (#Cmd.Action = 10) OR (#Cmd.Action = 20) THEN
            IF #Status.Common.Inhibited OR #Cmd.Common.Stop THEN
                #Diag.Common.RejectCode := 2;
            ELSIF (#Cmd.Action = 20) AND (#Config.MotorType <> 20) THEN
                #Diag.Common.RejectCode := 3; // 单向电机拒绝反转
            ELSE
                IF #Cmd.Action = 10 THEN #statTargetDir := 1;
                ELSE #statTargetDir := -1; END_IF;
                #statState := 40; // STARTING，含换向等待
            END_IF;
        END_IF;
    END_IF;
    IF #Cmd.Common.Stop OR #Status.Common.Inhibited OR (#statState = 90) THEN
        #Out.ContactorForward := FALSE; #Out.ContactorReverse := FALSE;
        IF (#statState = 40) OR (#statState = 60) THEN #statState := 70; END_IF;
    END_IF;
END_REGION
REGION S04 启动/运行/停止
    // 换向死区: 目标方向与当前反馈相反时，先全断电等待
    #tonReverse(IN := (#statState = 40) AND #Status.Running
        AND (#Status.Direction <> #statTargetDir), PT := #Config.ReverseDelay);
    IF #statState = 40 THEN
        IF #Status.Running AND (#Status.Direction <> #statTargetDir) THEN
            #Out.ContactorForward := FALSE; #Out.ContactorReverse := FALSE;
            IF #tonReverse.Q THEN
                // 已停确认的工程实现应以 Stopped 为准，此处超时后仍需 Stopped
                IF #Status.Stopped THEN
                    #Out.ContactorForward := (#statTargetDir = 1);
                    #Out.ContactorReverse := (#statTargetDir = -1);
                END_IF;
            END_IF;
        ELSE
            #Out.ContactorForward := (#statTargetDir = 1);
            #Out.ContactorReverse := (#statTargetDir = -1);
        END_IF;
    END_IF;
    IF #statState = 70 THEN
        #Out.ContactorForward := FALSE; #Out.ContactorReverse := FALSE;
    END_IF;
    // 软件互锁兜底
    IF #Out.ContactorForward AND #Out.ContactorReverse THEN
        #Out.ContactorForward := FALSE; #Out.ContactorReverse := FALSE;
        #statState := 90;
        IF #Diag.Common.ErrorCode = 0 THEN #Diag.Common.ErrorCode := 3006; END_IF;
    END_IF;
    #tonStart(IN := (#statState = 40) AND (NOT #Status.Running),
              PT := #Config.StartTimeout);
    #tonStop(IN := (#statState = 70) AND #Status.Running,
             PT := #Config.StopTimeout);
    IF #tonStart.Q THEN
        #Diag.StartTimeout := TRUE; #statState := 90;
        IF #Diag.Common.ErrorCode = 0 THEN #Diag.Common.ErrorCode := 3001; END_IF;
        #Out.ContactorForward := FALSE; #Out.ContactorReverse := FALSE;
    END_IF;
    IF #tonStop.Q THEN
        #Diag.StopTimeout := TRUE; #statState := 90;
        IF #Diag.Common.ErrorCode = 0 THEN #Diag.Common.ErrorCode := 3002; END_IF;
    END_IF;
    IF (#statState = 40) AND #Status.Running
       AND (#Status.Direction = #statTargetDir) THEN
        #statState := 60; #Status.Common.Done := TRUE;
        #Status.Common.DoneReqId := #statLastReqId;
        #Status.StartCount := #Status.StartCount + 1;
    END_IF;
    IF (#statState = 70) AND #Status.Stopped THEN
        #statState := 30; #Status.Common.Done := TRUE;
        #Status.Common.DoneReqId := #statLastReqId;
    END_IF;
    #tonRunTime(IN := #Status.Running, PT := T#1s);
    IF #tonRunTime.Q THEN
        #Status.RunTimeSec := #Status.RunTimeSec + 1;
        #tonRunTime(IN := FALSE, PT := T#1s);
    END_IF;
END_REGION
REGION S05 状态汇总
    #Status.Common.State := #statState;
    #Status.Common.Fault := (#statState = 90);
    #Status.Common.Busy := (#statState = 40) OR (#statState = 70);
    #Status.Common.Ready := (#statState = 30) AND (NOT #Status.Common.Inhibited);
    #Status.Common.ActualMode := #Cmd.Common.Mode;
    #Status.Common.ActualOwner := #Cmd.Common.Owner;
    #Status.Common.AckControlEpoch := #statEpoch;
    #Diag.Common.Valid := TRUE;
    #Diag.Common.LastErrorCode := #Diag.Common.ErrorCode;
END_REGION
END_FUNCTION_BLOCK

```


## motor/FB_MotorVfdBridge.scl

```scl
// FB_MotorVfdBridge 变频电机 Modbus 桥接（自研，未编译/未实机）
// 规矩: 禁止直操 MB_CLIENT/Worker；只产出 UDT_VfdMbRequest 给轮询写提交接口
// 写成功 != 已执行；须写后新反馈(ReadAfterWriteSeq)确认才 Done
// 离线 Running/Stopped 全 FALSE，禁止解释为已停止；重连不恢复旧启动
// 急停靠安全系统/STO，Modbus STOP 仅普通联动
FUNCTION_BLOCK "FB_MotorVfdBridge"
{ S7_Optimized_Access := 'TRUE' }
VERSION : 0.1
VAR_INPUT
    Cmd : "UDT_MotorCmd";
    SpeedSetHz : Real;
    StationId : UInt;          // 130 从站编号
    ProfileId : UInt;          // 品牌寄存器映射模板，禁止硬编码地址
    Feedback : "UDT_VfdMbFeedback"; // FC_VfdMbDispatch 唯一写者
    SafetyPermit : Bool;
    InterlockOk : Bool;
END_VAR
VAR_OUTPUT
    Status : "UDT_MotorStatus";
    Diag : "UDT_MotorDiag";
    MbRequest : "UDT_VfdMbRequest"; // 本块唯一写者
    Online : Bool;
    FeedbackValid : Bool;
    SpeedActualHz : Real;
END_VAR
VAR
    statState : USInt;
    statLastReqId : UDInt;
    statWriteSeq : UDInt;
    statPendingAction : USInt;
    statPendingSpeed : Real;
    tonWrite : TON;
END_VAR
BEGIN
REGION S01 在线与反馈有效性
    #Online := #Feedback.Online;
    #FeedbackValid := #Feedback.ReadValid AND #Feedback.Online;
    #SpeedActualHz := #Feedback.SpeedActualHz;
    IF #FeedbackValid THEN
        #Status.Running := #Feedback.Running;
        #Status.Direction := #Feedback.Direction;
        #Status.Stopped := NOT #Feedback.Running;
        #Status.Forward := #Feedback.Running AND (#Feedback.Direction = 1);
        #Status.Reverse := #Feedback.Running AND (#Feedback.Direction = -1);
    ELSE
        // 离线/反馈失效: 全部未知，禁止假装停止
        #Status.Running := FALSE; #Status.Stopped := FALSE;
        #Status.Forward := FALSE; #Status.Reverse := FALSE;
        #Status.Direction := 0;
    END_IF;
END_REGION
REGION S02 命令快照入队（写优先 STOP30>复位20>启动10）
    IF (#Cmd.Common.ReqId <> 0) AND (#Cmd.Common.ReqId <> #statLastReqId)
       AND #SafetyPermit AND #InterlockOk THEN
        #statLastReqId := #Cmd.Common.ReqId;
        #statPendingAction := #Cmd.Action;
        #statPendingSpeed := #SpeedSetHz; // 快照，中途改参不影响已入队
        #statWriteSeq := #statWriteSeq + 1;
        #MbRequest.Valid := TRUE;
        #MbRequest.StationId := #StationId;
        #MbRequest.ReqId := #Cmd.Common.ReqId;
        #MbRequest.ControlEpoch := #Cmd.Common.ControlEpoch;
        #MbRequest.WriteSeq := #statWriteSeq;
        #MbRequest.Action := #Cmd.Action;
        // 注: Address/Payload 由 ProfileId 映射层填充（待寄存器表确认）
        IF #Cmd.Action = 30 THEN #MbRequest.Priority := 30;
        ELSE #MbRequest.Priority := 10; END_IF;
        #Status.Common.AckReqId := #Cmd.Common.ReqId;
        #Status.Common.Done := FALSE;
        IF #Cmd.Action = 30 THEN #statState := 70; ELSE #statState := 40; END_IF;
    END_IF;
END_REGION
REGION S03 写后读回确认才 Done
    #tonWrite(IN := #MbRequest.Valid, PT := T#3s);
    IF #Feedback.Accepted AND (#Feedback.AckSeq = #statWriteSeq) THEN
        #MbRequest.Valid := FALSE; // 已入轮询队列，等待执行与反馈
    END_IF;
    IF #Feedback.WriteSuccess
       AND (#Feedback.ReadAfterWriteSeq = #statWriteSeq)
       AND #FeedbackValid THEN
        IF ((#statPendingAction = 10) OR (#statPendingAction = 20))
           AND #Status.Running THEN
            #statState := 60; #Status.Common.Done := TRUE;
            #Status.Common.DoneReqId := #statLastReqId;
        ELSIF (#statPendingAction = 30) AND #Status.Stopped THEN
            #statState := 30; #Status.Common.Done := TRUE;
            #Status.Common.DoneReqId := #statLastReqId;
        END_IF;
    END_IF;
    IF #tonWrite.Q OR #Feedback.ExecutionUnknown OR (NOT #Feedback.Online) THEN
        // 超时/结果未知/离线进故障，首出锁存 8101/8102/8104
        IF #Diag.Common.ErrorCode = 0 THEN
            IF NOT #Feedback.Online THEN #Diag.Common.ErrorCode := 8102;
            ELSIF #Feedback.ExecutionUnknown THEN #Diag.Common.ErrorCode := 8104;
            ELSE #Diag.Common.ErrorCode := 8101; END_IF;
        END_IF;
        IF #statState <> 30 THEN #statState := 90; END_IF;
        #MbRequest.Valid := FALSE;
    END_IF;
END_REGION
REGION S04 状态汇总
    #Status.Common.State := #statState;
    #Status.Common.Fault := (#statState = 90);
    #Status.Common.Busy := (#statState = 40) OR (#statState = 70);
    #Status.Common.Ready := (#statState = 30) AND #FeedbackValid;
    #Diag.Common.Valid := TRUE;
END_REGION
END_FUNCTION_BLOCK

```


## alarm/README.md

# FB_Alarm 报警功能块

> 自研建议命名，未 TIA 编译、未实机验证。CPU 1511-PN + TIA V21。

## 引脚表
| 名称 | 方向 | 类型 | 说明 |
|---|---|---|---|
| Sources[1..64] | Input | UDT_AlarmSource | Id/等级/Active/RequireAck，去抖后传入 |
| AckReqId/AckOneId | Input | UDInt/UInt | 确认全部/单条 |
| ResetReqId | Input | UDInt | 清除已恢复 |
| Records[1..64] | Output | UDT_AlarmRecord | 激活/已确认/次数 |
| FirstCode | Output | UInt | 首出锁存 |
| AnyFault/HornReq/LampReq | Output | Bool | 汇总与声光请求 |

## 状态机
触发 --> 激活未确认 --Ack--> 激活已确认 --条件恢复+Reset--> 清除。Ack≠Reset≠Start。

## 代码讲解（REGION）
- S01 触发/首出/计数，等级汇总。
- S02 确认只清未确认不清激活。
- S03 复位仅清已恢复且已确认。
- S04 声光与汇总。

## 报警
等级 10提示/20警告/30故障/40紧急。编号发布后不复用，文本=工位+设备+现象+处理，如 CYL-01-001。优先 ProDiag 监督挂设备 FB 接口/UDT，本块做汇总。

## HMI
当前/历史报警页：时间、等级、工位设备、中文文本、确认、处理建议；不能只显示代码。
## 测试
抖动去抖只报一次、确认不清未恢复、HMI 断连重连一致、报警洪泛不卡死。



## alarm/FB_Alarm.scl

```scl
// FB_Alarm 报警功能块（自研，未编译/未实机）
// Ack 与 Reset 分离；首出 FirstCode 锁存；触发源由 FC_AlarmSourceMap 写
// 报警优先 ProDiag 监督挂设备 FB 接口，本块做汇总/确认/历史计数
FUNCTION_BLOCK "FB_Alarm"
{ S7_Optimized_Access := 'TRUE' }
VERSION : 0.1
VAR_INPUT
    Sources : Array[1..64] of "UDT_AlarmSource";
    AckReqId : UDInt;      // 确认全部请求号，变化=新请求
    AckOneId : UInt;       // 单条确认报警号（配合 AckReqId）
    ResetReqId : UDInt;    // 清除已恢复请求号
END_VAR
VAR_OUTPUT
    Records : Array[1..64] of "UDT_AlarmRecord";
    AnyAlarm : Bool; AnyFault : Bool; AnyUnacked : Bool;
    ActiveCount : UInt; UnackedCount : UInt;
    HighestSeverity : USInt;
    FirstCode : UInt;      // 首出锁存
    HornReq : Bool; LampReq : Bool;
END_VAR
VAR
    statLastAckReqId : UDInt;
    statLastResetReqId : UDInt;
    i : Int;
END_VAR
BEGIN
REGION S01 触发/恢复/首出
    #ActiveCount := 0; #UnackedCount := 0; #HighestSeverity := 0;
    FOR #i := 1 TO 64 DO
        IF #Sources[#i].Id <> 0 THEN
            IF #Sources[#i].Active AND (NOT #Records[#i].Active) THEN
                #Records[#i].Id := #Sources[#i].Id;
                #Records[#i].Severity := #Sources[#i].Severity;
                #Records[#i].Active := TRUE;
                #Records[#i].Acked := NOT #Sources[#i].RequireAck;
                #Records[#i].OccurrenceCount :=
                    #Records[#i].OccurrenceCount + 1;
                IF #FirstCode = 0 THEN #FirstCode := #Sources[#i].Id; END_IF;
            END_IF;
            IF NOT #Sources[#i].Active THEN
                // 条件恢复只标记可清除，确认前不自动消失（LatchUntilAck）
                IF #Records[#i].Acked THEN #Records[#i].Active := FALSE; END_IF;
            END_IF;
            IF #Records[#i].Active THEN
                #ActiveCount := #ActiveCount + 1;
                IF NOT #Records[#i].Acked THEN
                    #UnackedCount := #UnackedCount + 1;
                END_IF;
                IF #Records[#i].Severity > #HighestSeverity THEN
                    #HighestSeverity := #Records[#i].Severity;
                END_IF;
            END_IF;
        END_IF;
    END_FOR;
END_REGION
REGION S02 确认（只清未确认，不清激活）
    IF (#AckReqId <> 0) AND (#AckReqId <> #statLastAckReqId) THEN
        #statLastAckReqId := #AckReqId;
        FOR #i := 1 TO 64 DO
            IF (#AckOneId = 0) OR (#Records[#i].Id = #AckOneId) THEN
                #Records[#i].Acked := TRUE;
            END_IF;
        END_FOR;
    END_IF;
END_REGION
REGION S03 复位（仅清已恢复，首出随之清）
    IF (#ResetReqId <> 0) AND (#ResetReqId <> #statLastResetReqId) THEN
        #statLastResetReqId := #ResetReqId;
        FOR #i := 1 TO 64 DO
            IF (NOT #Sources[#i].Active) AND #Records[#i].Acked THEN
                #Records[#i].Active := FALSE;
            END_IF;
        END_FOR;
        IF #ActiveCount = 0 THEN #FirstCode := 0; END_IF;
    END_IF;
END_REGION
REGION S04 汇总输出
    #AnyAlarm := #ActiveCount > 0;
    #AnyFault := #HighestSeverity >= 30;
    #AnyUnacked := #UnackedCount > 0;
    #HornReq := #AnyUnacked AND (#HighestSeverity >= 30);
    #LampReq := #AnyAlarm;
END_REGION
END_FUNCTION_BLOCK

```


## hmi/README.md

# FB_Hmi 触摸屏接口块

> 自研建议命名，未 TIA 编译、未实机验证。CPU 1511-PN + TIA V21。

## 引脚表
| 名称 | 方向 | 类型 | 说明 |
|---|---|---|---|
| Request | Input | UDT_HmiRequest | 面板写，先内容后 RequestId |
| Heartbeat | Input | Bool | 面板心跳翻转，3s 超时断连 |
| Authorized | Input | Bool | PLC 权限层写，HMI 不得自写 |
| RouteDone/RouteResult | Input | Bool/USInt | 路由层消费应答 |
| Response | Output | UDT_HmiResponse | AckRequestId/Result/拒绝码 |
| ForwardValid/ForwardRequest | Output | Bool/UDT | 转发给路由层，未应答不覆盖 |
| Connected/PlcHeartbeat | Output | Bool | 连接状态与 PLC 心跳 |

## 状态机
断连 --> 心跳恢复新会话 --> 请求转发 --> 路由应答 --> 可下一请求。断连撤销转发。

## 代码讲解（REGION）
- S01 心跳超时判断连，PLC 心跳 500ms。
- S02 新会话清旧请求号防重放，权限不足拒绝码 10。
- S03 路由应答回 AckRequestId。

## 报警
5001 心跳超时（规划）。变量上限按屏型号：Comfort V20 项目变量 8000，Basic 1000；UDT 整包绑定、状态字打包减变量。

## 画面组织
登录/权限→总览→区域→工位→设备弹窗；报警/手动/参数/诊断页。颜色绿正常/黄警告/红故障/灰停用/蓝手动。手动显示禁止原因。
## 测试
拔网线命令安全、重连不重放、松手/切画面清手动、权限拒绝。



## hmi/FB_Hmi.scl

```scl
// FB_Hmi 触摸屏接口块（自研，未编译/未实机）
// 握手: 先写内容最后提交 RequestId；同 Session+Request 不重复执行
// 未应答不覆盖；重连新会话；断连撤销手动权；Authorized 不由 HMI 自写
FUNCTION_BLOCK "FB_Hmi"
{ S7_Optimized_Access := 'TRUE' }
VERSION : 0.1
VAR_INPUT
    Request : "UDT_HmiRequest"; // 面板唯一写者
    Heartbeat : Bool;           // 面板心跳翻转
    Authorized : Bool;          // PLC 权限层写，禁止 HMI 自写 TRUE
    RouteDone : Bool;           // 路由层已消费转发请求
    RouteResult : USInt;
END_VAR
VAR_OUTPUT
    Response : "UDT_HmiResponse"; // 本块唯一写者
    ForwardValid : Bool;
    ForwardRequest : "UDT_HmiRequest";
    Connected : Bool;
    PlcHeartbeat : Bool;
END_VAR
VAR
    statSessionId : UDInt;
    statLastRequestId : UDInt;
    statLastHeartbeat : Bool;
    tonHeartbeat : TON;
    tonPlcBeat : TON;
    statBeat : Bool;
END_VAR
BEGIN
REGION S01 心跳与连接
    IF #Heartbeat <> #statLastHeartbeat THEN
        #statLastHeartbeat := #Heartbeat;
        #tonHeartbeat(IN := FALSE, PT := T#3s);
    END_IF;
    #tonHeartbeat(IN := TRUE, PT := T#3s);
    #Connected := NOT #tonHeartbeat.Q;
    #tonPlcBeat(IN := NOT #statBeat, PT := T#500ms);
    IF #tonPlcBeat.Q THEN #statBeat := NOT #statBeat; END_IF;
    #PlcHeartbeat := #statBeat;
    IF NOT #Connected THEN
        #ForwardValid := FALSE; // 断连撤销手动转发，防按钮卡住
        #statSessionId := 0;
    END_IF;
END_REGION
REGION S02 新会话与新请求（防重复执行）
    IF #Connected AND (#Request.SessionId <> #statSessionId) THEN
        #statSessionId := #Request.SessionId;
        #statLastRequestId := 0; // 重连新会话，旧请求不重放
    END_IF;
    IF #Connected AND (#Request.RequestId <> 0)
       AND (#Request.RequestId <> #statLastRequestId)
       AND (NOT #ForwardValid) THEN
        IF NOT #Authorized THEN
            #Response.SessionId := #statSessionId;
            #Response.AckRequestId := #Request.RequestId;
            #Response.Result := 30; // REJECTED
            #Response.RejectCode := 10; // 权限不足
            #statLastRequestId := #Request.RequestId;
        ELSE
            #ForwardRequest := #Request;
            #ForwardValid := TRUE;
            #statLastRequestId := #Request.RequestId;
        END_IF;
    END_IF;
END_REGION
REGION S03 路由应答
    IF #ForwardValid AND #RouteDone THEN
        #Response.SessionId := #statSessionId;
        #Response.AckRequestId := #ForwardRequest.RequestId;
        #Response.Result := #RouteResult;
        #Response.RejectCode := 0;
        #ForwardValid := FALSE;
    END_IF;
END_REGION
END_FUNCTION_BLOCK

```


## docs/验收清单.md

# SICAR 四功能块验收清单

> 未 TIA 编译/未实机前不得勾选通过。P0 全过才进 P1。

## P0（阻断）
- [ ] 急停后请求与输出彻底清除，释放+复位不自动续跑
- [ ] 断线/传感器矛盾检测并进入安全态（气缸两端同 1、电机反馈冲突）
- [ ] 掉电上电无意外动作，须重新给命令
- [ ] HMI 断连期间命令安全，重连新会话不重放旧请求
- [ ] 报警去抖、确认不清未恢复、高等级真联锁
- [ ] 正反向任何组合不同时为真（软件+硬件互锁）
- [ ] 变频离线不假装停止，重连不恢复旧启动
- [ ] safetyOk 丢失同扫描周期撤销输出

## P1
- [ ] 气缸/电机超时与复位边沿正确，首出锁存
- [ ] 手自动切换清强制残留
- [ ] 1511 资源基线：工作存储/扫描周期/连接数实测，定实例上限
- [ ] Modbus 130 站轮询下四块满负载运行
- [ ] 报警洪泛 HMI 可显示确认、历史可查

## P2
- [ ] 报警分层抑制、诊断文本完善、日志环形缓冲
- [ ] 中文报警表模板与 HMI 手动验收表落地

## 中文报警与 HMI 规范（豆包）
- 编号 CYL-01-001 / MTR-03-002，发布后不复用不改含义
- 文本=工位/设备+现象+可能原因/处理提示，禁止只写「气缸故障」
- 四级提示/警告/故障/紧急，明确停机/禁自动/复位方式
- 画面总览→区域→工位→设备弹窗，颜色绿黄红灰蓝统一
- 手动页显示禁止原因：安全门、急停、气压、联锁、权限
- 调试顺序：上电前→通信公共→单气缸→单电机→联动→整线→连续运行

## 审查阻断项（Claude）
接口与文档逐项一致；无全局 DB/M 区隐式依赖；每条状态转移至少一用例；
边界超时 0、命令同真、运动中撤销、上电中间位；两实例并行互不影响；
记录 PLCSIM/实机、版本、结果、执行人。

