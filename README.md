# today-fluent-progress

```yaml
skill: fluent-progress
repo: https://github.com/AlibabaDamo888/today-fluent-progress
for: Today (todayai.cn) local skill
category: learning
what: "Fluent 学习进度看板：读本地数据给统计——词汇掌握度、连续学习天数、练习次数、最强/最弱项目标、下个里程碑。只读，不改数据。"
use_when:
  - "「我学得怎么样」「学了多久、多少词」"
not_for:
  - "自动改数据"
  - "评估考试成绩"
triggers:
  - "看看我的学习进度"
  - "我学得怎么样"
  - "连续打卡多少天"
skill_path: ~/.today/skills/user/fluent-progress/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-fluent-progress.git ~/.today/skills/user/fluent-progress
commands:
  - "读 references/upstream-skill.md 的完整流程（m98/fluent）"
input: "无"
output: "学习进度看板"
runtime: "Python 3（scripts/read-db.py），纯本地"
upstream: https://github.com/m98/fluent
upstream_stars: "536"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [m98/fluent](https://github.com/m98/fluent)（2026-12-28：536 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-fluent-progress.git ~/.today/skills/user/fluent-progress
```

说「看看我的学习进度」。

## 实测（2026-12-28，Today Linux 沙箱）

`scripts/read-db.py` 实测可跑（空库时返回空词库结构）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/fluent_paths.py
scripts/read-db.py
```

## 致谢

- 上游：[m98/fluent](https://github.com/m98/fluent)

## 许可证

MIT，见 `LICENSE`。
