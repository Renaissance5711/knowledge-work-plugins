---
name: insurance-compare
description: 比较模拟保单的保障、除外责任和免赔额，核对单条出处或批量生成对标表。
---
<!-- Adapted by Wenyi Lab from https://github.com/anthropics/knowledge-work-plugins/tree/cda82fc853026cda5cfac488ea6d931cf5c89859/legal/skills/review-contract (Apache-2.0). Modified for Chinese synthetic MCP tasks. -->
### Step 1: Accept the Contract
只覆盖模拟保单 A、B、C。用户询问真实保单时不代入示例，不出具承保或理赔结论。
### Step 2: Gather Context
单项查询需要 policy 和 field。缺失时询问。对比多项时优先调用 wenyi-lab 的 policy_matrix 一次，按需传 policies、fields 数组。只有查一个格子才调用 policy_field。字段为保障范围、除外责任、免赔额。
### Step 3: Load the Playbook

- **Standard positions**: The organization's preferred terms for each major clause type
- **Acceptable ranges**: Terms that can be agreed to without escalation
- **Escalation triggers**: Terms that require senior counsel review or outside counsel involvement
此处只对照用户指定的条件，不预设推荐保单、费率或接受标准。
### Step 4: Clause-by-Clause Analysis
交叉核对需求中的保单数与字段数，应返回二者乘积条记录。缺行时标为缺少记录。未披露时保留原文并列为待核验，不得视作无除外责任。按字段而非行号配对。
### Step 5: Flag Deviations
输出保单 × 字段矩阵，每格附 source，另列待核验字段。比如 C2 未披露，不能得出 C 比 A 保障更宽。
