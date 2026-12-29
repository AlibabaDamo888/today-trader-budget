---
name: trader-budget
description: "仓位预算：按「单笔最大亏损、仓位上限、单笔最大金额、留足现金缓冲」四个天花板，算出最多能买几股，并指出是哪条限额卡住的；生成 bracket 单（入场/止损/止盈）草稿，不提交。用户说「能买几股」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# trader-budget（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「我只有 5000 美元，能买几股」「每笔最多亏 50 怎么算」
- **用**：「这笔止损太远了，还买得下吗」
- **不用**：自动下单
- **不用**：没有止损的计划（先走 trader-exit）

## 怎么做

1. 先写 `config.example.json` 成 `config.json`（资金、最大亏损、仓位上限等）。
2. 有 plan（止损/止盈）就 `python3 scripts/size.py --help` 看用法后计算；只有资金也能量。
3. 给结论：股数、占用资金、止损处亏损、哪条限额决定；止损太远就直说捡不动。

## 规则

- 止损太远 = 拒绝，不缩成小仓位凑合。
- 一切数字来自本地计算，不联网。
