# Wenyi Ding · Research Skills

三个中文研究 Skill，配合 [Wenyi Research MCP](https://github.com/Renaissance5711/wenyi-research-mcp/tree/main/wenyi-lab) 使用。所有示例均为模拟数据。

| Skill | 试一试 | 核验重点 |
|---|---|---|
| [产业研究](industry-research/SKILL.md) | 哪家机器人企业在上海设立了研发团队？ | 保留 C02 及原文，区分研发与量产 |
| [保险条款](insurance-compare/SKILL.md) | 对比 A、C 的除外责任 | C2 未披露，不能推断为没有除外责任 |
| [金融投研](financial-research/SKILL.md) | F03 的营收同比如何？ | 增加 15 百万元，零基期不报增速 |

## 使用
按配套仓库说明配置 wenyi-lab 服务。将所需的 Skill 目录导入支持 SKILL.md 的客户端，保留文件夹名称。每个文件包含触发条件、工具参数、证据要求和边界情况。

## 改造来源
改编自 Anthropic 的 [account-research](../sales/skills/account-research)、[review-contract](../legal/skills/review-contract) 和 [variance-analysis](../finance/skills/variance-analysis)，沿用 [Apache 2.0](../LICENSE)。保留研究框架，加入中文业务规则、MCP 路由与模拟案例。已校验文件结构，尚未评测模型自动选择 Skill 的准确率。
