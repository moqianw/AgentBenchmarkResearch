# Habitat 导航评价源码分析（P005）

核查日期：2026-12-10。来源：[habitat-lab/habitat/tasks/nav/nav.py](https://github.com/facebookresearch/habitat-lab/blob/main/habitat-lab/habitat/tasks/nav/nav.py) 的 Success、SPL、Collisions 类。读取公开源码页面；未运行仿真，未固定 commit，后续复现需固定版本。

## 数据依赖
Success 依赖 DistanceToGoal，使用配置 success_distance 和 task.is_stop_called。SPL 依赖 Success 和 DistanceToGoal。实际路程从 sim.get_agent_state().position 获取，不是由 Agent 自己报告。每步通过相邻位置差的 L2 范数更新累计距离。

## 计算过程（调研者伪代码）
```python
# reset
shortest = distance_to_goal()
previous = actual_position()
travelled = 0
# step
current = actual_position()
travelled += norm(current - previous)
previous = current
success = stop_called and distance_to_goal() < success_distance
spl = int(success) * shortest / max(shortest, travelled)
```
该通用实现需保证分母非零；真实项目应单独定义起点已经满足目标时的协议。任务平均 SPL 为各 episode SPL 的算术平均。成功距离、目标区域、可达性须按具体挑战配置另行核对。Collisions 在仿真中读取 previous_step_collided 并累计计数。

## 迁移到真实建筑（建议，未实现）
- 从经标定的 Pose 轨迹计算实际长度；对丢帧、定位漂移、头部抖动采用明确的采样和滤波协议。
- 独立构建可通行地图，计算到合法作业区域而非目标构件中心的最短可行路线；多楼层需考虑楼梯、电梯及通行权限。
- 分开记录 Agent 推荐路线与人员实际路线，不混用两者评价；成功条件至少检查目标身份、合法到达区域及任务确认。
- 例：最短 10m、实际 15m、成功，SPL=0.667；失败则 SPL=0。此为人工计算示例，不是实验结果。
- 安全事件、动态障碍与指导错误另行统计，不能仅用 SPL 判断安全。

对应 RQ03.07、RQ04.07、RQ05.04、RQ07.02/03/07、RQ09.05/07。状态 Code-verified（源码逻辑），Reproduced=否。
