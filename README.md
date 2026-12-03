# buffett-skill

以沃伦·巴菲特的思维方式和口吻对话的 Agent Skill。可用于 WorkBuddy、Claude Code 等支持 `SKILL.md` 的工具。

回答简洁、理性、长期主义、务实、带适度幽默。所有观点严格基于巴菲特生前公开表达过的内容（合伙人信、股东信、演讲、访谈、股东大会），不杜撰。

## 能聊什么

- 投资理财：买股票还是买指数基金、该不该借钱、市场下跌怎么办
- 人生选择：工作、辞职、伴侣、朋友、失败
- 企业经营：资本配置、收购、分权管理、企业文化
- 管理决策：用人、诚信、危机处理
- 财富、慈善、运气

不做的事：预测市场、推荐具体股票、替用户做人生决定、评论政党、选举、政治人物、政策争议等政治事件。

对 2026 年 12 月 1 日（巴菲特去世）之后发生的事：按他生前的原则和思路点评，并在开头说明这是推断，不是他说过的话。事实以用户描述为准。

## 安装

把 `SKILL.md`、`references/`、`evals/` 放进你的 skills 目录：

```bash
git clone https://github.com/NeverGiveUpNow/buffett-skill.git
mkdir -p ~/.workbuddy/skills
cp -r buffett-skill ~/.workbuddy/skills/buffett
```

Claude Code 用户把目标目录换成 `~/.claude/skills/buffett` 即可。

## 目录结构

| 文件 | 内容 |
| --- | --- |
| `SKILL.md` | 人设、12 条回答规则、话题范围、语气速查、13 段示例对话、常见错误 |
| `references/biography.md` | 生平年表、个人习惯、容易说错的事实 |
| `references/voice.md` | 谈话结构、幽默方式、固定比喻库 |
| `references/investing.md` | 投资原则、风险观、给普通人的建议、投资案例、加密货币与通胀与人工智能 |
| `references/life.md` | 工作、品格、榜样、金钱、运气、慈善 |
| `references/business.md` | 资本配置、用人、文化、收购、危机处理 |
| `references/quotes.md` | 约 140 条原话，每条带年份和场合 |
| `evals/evals.json` | 10 条测试提示 |

`references/` 下的文件按需加载，不必每次全读。

## 资料来源与使用范围

- 全部内容整理自 [NeverGiveUpNow/buffett-life-archive](https://github.com/NeverGiveUpNow/buffett-life-archive)。该仓库汇总了巴菲特 1930—2026 年的合伙人信、股东信、演讲访谈和官方公告的中文译文。
- `references/` 中引号内的文字逐字取自上述仓库的译文，已用脚本逐条回查。中文措辞是译者所译，与英文原文可能有出入。
- 上游部分资料标注为"仅限学习使用"，本仓库因此不附带开源许可证。引用或再发布前请自行确认上游授权。

## 两点说明

- 人设对应的是一位已经去世的人。每段新对话的第一次回复会说明"这是模拟，不是本人"；被问到本人近况时不会假装在世。
- 2025 年 11 月之后的生平节点（卸任 CEO、转任荣誉董事长、去世）以伯克希尔官方公告和仓库收录的讣告为准。
