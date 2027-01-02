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
