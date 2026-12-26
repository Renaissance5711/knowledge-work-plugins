---
name: industry-research
description: 按行业和城市查询模拟企业，整理产业布局、投资动作和证据。
---
<!-- Adapted by Wenyi Lab from https://github.com/anthropics/knowledge-work-plugins/tree/cda82fc853026cda5cfac488ea6d931cf5c89859/sales/skills/account-research (Apache-2.0). Modified for Chinese synthetic MCP tasks. -->
## Step 1 - Ground
先确认研究行业为机器人或动力电池，城市可选。不要自行把其他行业映射为这两种。无法确定时先问行业，无法覆盖时明确说明。
## Step 2 - Check the local records first
调用 wenyi-lab 的 company_search，传 sector，必要时传 city。没有结果时报告筛选条件与样本覆盖，不能据此声称当地没有相关产业。
## Step 3 - Research
- **Company basics:** what they do, HQ, size, funding stage, leadership
- **Recent signals (last 6 months):** funding, exec hires, launches,
  layoffs, earnings, expansion
- **Tech / operating context:** anything public about their stack or
  initiatives relevant to the product category
- **Likely priorities:** inferred from the signals (just raised ->
  hiring + scaling; new CRO -> pipeline overhaul) - labeled as
  inference
以上为原始企业调研维度，只使用样本支持的部分。该数据无日期，不写成近期动向。将公司、城市、动作和 source 编号逐行对应。研发团队与量产线分开记录，不合并为投资规模。
## Step 4 - Evidence
按城市归纳并区分事实与推测。不得补全缺少的营收、融资额或总部地址。
## Step 5 - Output
先说明是模拟企业，再输出城市、公司、excerpt 原文和编号，最后给出一个进一步核验的问题。例：机器人在上海的布局？应返回 C02，不能带入苏州的 C03。
