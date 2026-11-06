# Codex Work Watch

**中文** | [English](README.en.md)

关注 Codex 和 ChatGPT Work 可用性、路由、额度、容量与重置进展的重要变化监测工作流。

## 用途

Codex Work Watch 监测产品状态的实际变化，不汇集日常资讯。

工作流关注：

- 使用限制与额度机制；
- 模型可用性与路由行为；
- Codex / ChatGPT Work 服务故障；
- 重置进展（预告 → 公告 → 逐步开放 → 完成）；
- 稳定版发布与已交付功能。

默认保持安静，只有证据达到预设门槛时才发出通知。

P0 人员信号源分工：**Tibo** 主要负责 Reset/额度官方信号；**Andrew Ambrosino** 补充 Codex/ChatGPT Desktop 与 Space 的产品执行、缺陷认领和正式交付。两人动态分别检查 Posts/Replies 和回复上下文；玩笑、反问及按钮暗示不等于 Reset。无实质新阶段时严格输出 `SKIP`。


## 设计原则

1. 来源优先级：官方来源 > 维护者 > Issue 证据 > 社区报告。
2. 第三方追踪站用于发现线索，不作为最终权威。
3. 同一报告者或同一机制的后续消息，不自动算作独立证据。
4. CLI 稳定版发布不代表 Desktop 或 Work 已可用。
5. 没有证据就不推进发布阶段判断。
6. 内部核验可以深入技术细节，用户通知先解释实际使用影响。

## 通知方式

工作流将**证据深度**和**通知复杂度**分开处理。

内部可以检查 GitHub Issue、日志、版本元数据、受控 A/B 证据、路由记录和底层运行机制。对外通知先说明：

1. 什么发生了变化；
2. 对实际使用意味着什么；
3. 用户应采取行动、等待、更新、回退，还是无需操作；
4. 结论是否有官方确认或独立证据支持。

涉及重置、额度或模型变化时，先说明是否确已重置、覆盖谁、何时生效、是否全部开放，以及可用额度有什么变化。

涉及回归或修复时，先说明问题是否解决、受影响的平台和版本，以及建议用户采取的动作。进程信号、RPC 错误、内部置信度标签等底层细节，放在简短技术说明中，或在用户要求后展开。

详见 [`policies/user-facing-output.md`](policies/user-facing-output.md)。

## 仓库结构

```text
prompts/       执行提示词
policies/      证据、通知与展示规则
state/         运行状态结构定义
automations/   调度配置参考
docs/          架构与使用说明
```

## 运行方式

本仓库存放工作流定义，不存放实时账号状态。

实际运行的自动化独立于 GitHub。未来版本可选择在执行前检查仓库版本。

## 快速开始

1. 阅读 [`AGENTS.md`](AGENTS.md)。
2. 阅读 [`manifest.yaml`](manifest.yaml)。
3. 使用 [`prompts/codex-work-watch.zh-CN.md`](prompts/codex-work-watch.zh-CN.md) 作为监测指令。
4. 展示任何通知前，应用 [`policies/user-facing-output.md`](policies/user-facing-output.md)。
5. 将运行游标与状态保存在仓库外。

许可证：MIT，见 [LICENSE](LICENSE)。
