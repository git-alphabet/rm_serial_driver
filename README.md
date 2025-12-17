rm_serial_driver — 串口驱动节点说明

简要说明：本节点负责与底盘/电控与自瞄控制板通过串口双向通信。它把来自 ROS2 的导航命令（/cmd_vel）或装甲目标信息打包并发送到电控，同时可接收板卡上报的状态包并发布为 ROS 话题。

补充说明（针对“只测导航但缺自瞄消息包”的情况）：
- 本包支持“可选编译”自瞄/决策相关功能；默认情况下不要求你安装自瞄自定义消息包也能编译通过。
- `package.xml` 中的条件依赖使用的是 catkin_pkg 的条件语法（你这套环境不支持 `$ENV{VAR}` 这种写法，必须用 `$VAR`）。

主要功能
- 订阅导航命令并封装为 `SendPacketNav` 发送到电控（支持 CRC16 校验）
- 订阅目标/时间同步话题并封装为 `SendPacketArmor` 发送（用于自瞄/装甲信息）
- 接收板卡上报 `ReceivePacket` 并发布若干 ROS 话题（任务、状态、TF、时间戳等）

配置与参数（可在 `config/serial_driver.yaml` 或 launch 中设置）
- `device_name`：串口设备路径（如 `/dev/ttyACM0`）
- `baud_rate`：波特率（默认示例 `115200`）
- `flow_control` / `parity` / `stop_bits`：串口控制参数
- `cmd_vel_topic`：要订阅的速度话题（默认 `cmd_vel`，相对名，支持 namespace）
- `enable_nav`：是否启用导航发送（默认 `true`）
- `enable_receive`：是否启用接收线程（代码默认 `true`；但示例 YAML 可改为 `false` 便于只测导航）
- `enable_aim`：是否启用自瞄控制信息发送（代码默认 `true`；但示例 YAML 可改为 `false` 便于只测导航）
- `timestamp_offset`：用于将板卡时间戳转换为 ROS 时间的偏移（秒）

编译开关（可选依赖）
- 默认行为：不启用自瞄/决策的“强依赖”，即使你没装自瞄自定义消息包也能 `colcon build`。
- 如果你确实要编译/使用自瞄或决策相关接口，请在构建前设置环境变量，让 `package.xml` 把依赖显式打开：
  - 仅启用自瞄依赖：
    - `export RM_SERIAL_DRIVER_WITH_AIM=1`
  - 仅启用决策依赖：
    - `export RM_SERIAL_DRIVER_WITH_DECISION=1`
  - 两个都启用：
    - `export RM_SERIAL_DRIVER_WITH_AIM=1 RM_SERIAL_DRIVER_WITH_DECISION=1`
- 关闭（恢复默认）：
  - `unset RM_SERIAL_DRIVER_WITH_AIM RM_SERIAL_DRIVER_WITH_DECISION`

常用构建命令
- 只编译本包：
  - `colcon build --packages-select rm_serial_driver --event-handlers console_direct+`
- 如果你刚改过依赖/环境变量，建议先清理一次缓存（可选）：
  - `rm -rf build install log`

话题接口
- 订阅（默认/可参数化）：
  - `cmd_vel_topic` (`geometry_msgs/msg/Twist`)：导航速度命令；节点会把该消息封装成 `SendPacketNav` 并通过串口发送。
  - `/tracker/target` (when `enable_aim`)：目标信息（封装为 `SendPacketArmor`）
  - `/time_info/aim` (when `enable_aim`)：时间同步信息
- 发布：
  - `/task_mode` (`std_msgs/String`)：来自控制板的任务模式
  - `/latency` (`std_msgs/Float64`)：发送延迟统计
  - `/aiming_point` (`visualization_msgs/Marker`)：用于可视化的点
  - `/time_info/aim` (`auto_aim_interfaces/TimeInfo`)：转发板卡时间信息
  - `/record_controller` (`std_msgs/String`)、`/game_status`、`/robot_status` 等

串口包协议（代码中实现）
- 接收包 `ReceivePacket`：包头 `0x5A`，包含颜色、血量、姿态（roll/pitch/yaw）、时间戳等，末尾 2 字节为 CRC16（低字节先写入）。节点使用 `crc16::Verify_CRC16_Check_Sum` 校验。
- 发送包 `SendPacketArmor`：包头 `0xA5`，用于装甲/目标信息，末尾附加 CRC16。
- 发送包 `SendPacketNav`：包头 `0xB5`，字段包含 `mode`、线速度、角速度、以及末尾 CRC16。当前代码中 `mode` 被设为 `0`（推断为“标准速度控制”），如果需要不同模式请与固件协议对齐。
- CRC 实现：位于 `src/crc.cpp`，使用查表法，`Append_CRC16_Check_Sum` 会把 CRC 的低字节写到倒数第二个字节，高字节写到最后一个字节（小端写入）。

使用与测试建议
- 单机器人（带 namespace）下建议使用相对话题名 `cmd_vel`：节点会解析为节点所在 namespace 下的 `cmd_vel`（例如 `/red_standard_robot1/cmd_vel`）。
- 纯导航功能测试：在 `config/serial_driver.yaml` 中或 launch 时设置：
  - `enable_nav:=true`、`enable_receive:=false`、`enable_aim:=false`
  - 确保 `baud_rate` 与电控一致，串口设备正确
  - 运行节点后发布 `cmd_vel`（相应 namespace）即可观测串口发送字节（节点会在日志输出发送内容）
- 若需完整双向通信（接收板卡状态并影响 ROS），把 `enable_receive` 与 `enable_aim` 设回 `true`。

注意与风险说明
- 节点直接按内存布局把结构体拷贝为字节流并发送/接收，依赖双方使用相同的浮点格式、字节序与 `packed` 布局；若在不同架构上运行需注意兼容性。
- CRC8 在头文件中声明但未实现/使用；实际通信使用 CRC16。
- `mode` 字段的具体语义未在代码中定义，需与电控固件协议确认以避免误操作（预计改成姿态变换的接口）

故障排查小贴士
- 若收不到电控回复：检查串口设备权限、波特率、flow control、以及是否被其它程序占用。
- 若 CRC 校验失败：确认发送端/接收端字节顺序与包长度一致，检查是否漏发字节或包头错位。
