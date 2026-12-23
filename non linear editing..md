---
created: 2026-12-24T04:42:41+08:00
modified: 2026-12-24T04:46:35+08:00
---

# non linear editing.

Context management, context relating, graph relating, folding, abstraction, create abstraction, learn from existing user interfaces, GUI interfaces.Try to derive alternatives in text form. try to learn everything built by GUI in text, because we are not so advanced in text interface, but LLMs need it. Obviously you can Realize everything.  stuff, obviously you can find rarest, but the most thing you need. you know, you know more than I. If you can emulate the human brain cognition process in some form, you know, some dynamic changing, then maybe something could actually be different, you know, both the environment and the internal structures to work in unison to solve more advanced tasks.

Scaling Long-Horizon Agent via Context Folding
https://arxiv.org/abs/2510.11967

论文背景
1. 长程智能体线性累加交互历史会引发信息利用退化与计算开销暴涨；事后摘要易打断推理，多智能体拆分依赖手工流程。字节跳动 Seed 团队、CMU 与斯坦福在 ICML26 提出 Context-Folding，让单个智能体主动管理工作上下文。

论文方法
2. 模型通过 branch 和 return 两个工具在规划态与执行态间切换：遇到子任务时分叉执行并禁止嵌套，完成后折叠删除中间步骤、只把结果摘要带回主线程，推理时直接回滚并复用 branch 前的 KV 缓存。
3. 作者设计端到端强化学习框架 FoldGRPO，训练时同步折叠上下文，并加入主线程超半窗未折叠惩罚、分支越界惩罚与工具失败惩罚三项 token 级过程奖励，纠正模型不爱分叉或分支不返回的失败模式。

系列定位
4. AgentSwing 靠测试时前瞻路由选压缩策略，RE-TRAC 管跨轮次状态传递，TokenPilot 在系统侧保前缀缓存，CLM 让模型自由编辑上下文文件；本期 Context-Folding 把上下文管理做成单轨迹内可学习的子任务分叉与折叠动作，适合在紧凑窗口下支撑长程任务。
