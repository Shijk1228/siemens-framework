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
