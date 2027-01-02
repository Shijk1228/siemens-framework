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
