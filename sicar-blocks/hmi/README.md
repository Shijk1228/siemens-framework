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
