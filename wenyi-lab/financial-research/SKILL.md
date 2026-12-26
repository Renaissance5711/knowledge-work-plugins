---
name: financial-research
description: 分析两期模拟财报的营收差额和同比，检查基期为零、增长与下降。
---
<!-- Adapted by Wenyi Lab from https://github.com/anthropics/knowledge-work-plugins/tree/cda82fc853026cda5cfac488ea6d931cf5c89859/finance/skills/variance-analysis (Apache-2.0). Modified for Chinese synthetic MCP tasks. -->
## Inputs
识别报告编号 F01、F02、F03，未指定先确认。调用 wenyi-lab 的 revenue_change，参数 report。只分析模拟财报，不延伸为投资建议。
## Variance Decomposition Techniques
先核对单位为百万元。按本期减上期计算绝对变化，按差额除以上期计算同比，复核 change_pct。上期为零时百分比为空，只报绝对变化。若数字不一致，列出冲突，不输出未经核对的比率。
## Narrative Generation for Variance Explanations

Good variance narratives should be:

- [ ] **Specific:** Names the actual driver, not just "higher than expected"
- [ ] **Quantified:** Includes dollar and percentage impact of each driver
- [ ] **Causal:** Explains WHY it happened, not just WHAT happened
- [ ] **Forward-looking:** States whether the variance is expected to continue
- [ ] **Actionable:** Identifies any required follow-up or decision
- [ ] **Concise:** 2-4 sentences, not a paragraph of filler
此处单位用百万元。样本只含营收，驱动因素、可持续性均无证据，不猜测因果。仅在用户提供阈值时判断是否触发关注。
## Output
按来源编号、两期营收、差额、同比、待核验问题输出。例：F03 从 0 到 15，差额为 15 百万元，同比不可计算。
