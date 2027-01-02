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
