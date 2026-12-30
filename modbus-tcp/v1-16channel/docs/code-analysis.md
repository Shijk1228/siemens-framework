# 代码解析与S7-1500验证
- 架构: FB_MbScheduler(调度) -> 16x FB_MbChannel(通道) -> MB_CLIENT; UDT_MbStation统一站配置/数据/诊断, 高内聚低耦合。
- 为什么16通道: S7-1500连接资源有限, 130个常连接不现实; 16通道并行、通道内8~9站串行。
- 写优先: WritePending置位后该站先写后读; 非幂等写超时后不要盲目重试, 先读回确认。
- 可靠性: 单站ERROR重试3次->标记Offline->10s退避跳过, 不堵其他站; LastStatus/ErrorCount留诊断。
- 仿真: Python离散仿真单站40~80ms, 16通道一轮约0.60s(见sim/)。仿真只验调度逻辑, 不等于实机。
- S7-1500验证步骤: 1)TIA外部源导入SCL生成块 2)核对MB_CLIENT版本参数名 3)建DB_MbStations填IP/寄存器表 4)PLCSIM先验状态机/数组边界 5)实机先接1站再扩到16通道 6)断网/拔线验退避与恢复。
- 未验证项: 未编译、未实机; CPU型号/TIA版本/MB_CLIENT版本/寄存器表待定, UnitId以设备手册为准。
