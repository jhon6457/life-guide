# life-guide 7.0.0 重构记录

## 变更目的

6.x 的结构规则在复杂问题上容易被执行成固定报告。本版把对话状态、调查深度和用户可见模块合并到 `references/conversation-engine.md`，让技能根据用户意图和风险选择最小有用的答复。

## 本版修改

- `SKILL.md`：重写入口路由、缺口识别、调查深度和轮次回流。
- `references/conversation-engine.md`：新增自适应对话引擎。
- `references/output-contract.md`：固定四段式改为可选模块合同。
- `references/needs-clarification.md`：从固定四段首轮改为按价值提问。
- `references/quick-mode.md`、`progressive-delivery.md`：减少流程性输出，先交付首个有效判断。
- `references/examples.md`、`degradation.md`、`supervision-protocol.md`、`gap-map.md`、`search-playbook.md`：移除旧结构冲突并改为引用自适应路由。
- README、适配说明和版本记录同步到 7.0.0。

## 诚实边界

本轮验证结构、引用和版本一致性。自动触发、跨宿主、跨模型、长对话稳定性和真实用户效果仍需在对应环境观察，不能由文本重构直接推出。
