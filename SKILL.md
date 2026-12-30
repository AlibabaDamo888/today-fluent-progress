---
name: fluent-progress
description: "Fluent 学习进度看板：读本地数据给统计——词汇掌握度、连续学习天数、练习次数、最强/最弱项目标、下个里程碑。只读，不改数据。用户说「看看我的学习进度」时用。"
metadata:
  version: "today.1"
  today:
    category: learning
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# fluent-progress（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「我学得怎么样」「学了多久、多少词」
- **不用**：自动改数据
- **不用**：评估考试成绩

## 怎么做

1. `python3 scripts/read-db.py` 读数据（只读）。
2. 出看板：连续天数 / 已学与已掌握词数 / 各技能练习时长 / 薄弱项。
3. 给一句「接下来 7 天最该练什么」。

## 规则

- 只读，绝不写库。没有数据就说还没开始，不编。
- 数字直接来自 JSON，不加工来源不明的统计。
