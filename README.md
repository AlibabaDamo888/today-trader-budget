# today-trader-budget

```yaml
skill: trader-budget
repo: https://github.com/AlibabaDamo888/today-trader-budget
for: Today (todayai.cn) local skill
category: finance
what: "仓位预算：按「单笔最大亏损、仓位上限、单笔最大金额、留足现金缓冲」四个天花板，算出最多能买几股，并指出是哪条限额卡住的；生成 bracket 单（入场/止损/止盈）草稿，不提交。"
use_when:
  - "「我只有 5000 美元，能买几股」「每笔最多亏 50 怎么算」"
  - "「这笔止损太远了，还买得下吗」"
not_for:
  - "自动下单"
  - "没有止损的计划（先走 trader-exit）"
triggers:
  - "能买几股"
  - "仓位算一下"
  - "每笔只亏 50 怎么配"
  - "我有一万块买多少"
skill_path: ~/.today/skills/user/trader-budget/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-trader-budget.git ~/.today/skills/user/trader-budget
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/day-trader-skill）"
input: "账户参数 + 交易计划（入场/止损/止盈）"
output: "股数、金额、决定限额、bracket 单草稿"
runtime: "Python 3 标准库（scripts/size.py），纯本地"
upstream: https://github.com/Jakeschincariol/day-trader-skill
upstream_stars: "13,616"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)（2026-12-28：13,616 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-trader-budget.git ~/.today/skills/user/trader-budget
```

说「5000 块，每笔最多亏 50，能买几股」。

## 实测（2026-12-28，Today Linux 沙箱）

`size.py --help` 实测可用；纯本地计算。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/config.example.json
scripts/size.py
scripts/targets.example.json
```

## 致谢

- 上游：[Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)

## 许可证

MIT，见 `LICENSE`。
