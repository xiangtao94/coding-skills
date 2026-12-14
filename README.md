# Coding Skills

本仓库收录可跨项目复用的 Codex 技能。每个技能位于 `skills/<技能名>/`，项目自己的业务规则、兼容范围和测试约束留在项目的 `AGENTS.md` 中。

## architecture-audit · 架构评审与验收

[architecture-audit](skills/architecture-audit/SKILL.md) 用于全仓架构评审、指定业务域复评和重构后的最终验收。它回答两个问题：哪些风险有证据支持？当前能否结束改造？

日常 PR 评审可继续使用常规代码评审工具。此技能默认只读，可在隔离环境验证问题。修改代码、提交和发布需要相应授权。

### 安装

在本仓库根目录执行以下命令，将完整技能目录安装到当前用户的 Codex 技能目录。已有同名目录时会跳过，避免覆盖本地修改。

```sh
dest="${CODEX_HOME:-$HOME/.codex}/skills"
if [ -e "$dest/architecture-audit" ] || [ -L "$dest/architecture-audit" ]; then
  echo "已存在，跳过安装。请先比较仓库版本与本地版本。"
else
  mkdir -p "$dest" && cp -R skills/architecture-audit "$dest/"
fi
```

复制安装后，仓库更新不会自动同步。可在同一终端运行 `diff -ru "$dest/architecture-audit" skills/architecture-audit` 检查差异。

### 使用

在要评审的项目中打开 Codex 会话，按需选择一条提示词。

**全仓首评**

```text
使用 $architecture-audit 只读评审当前仓库，列出业务入口、覆盖矩阵和有证据的问题。将报告保存到 docs/audits/initial.md。
```

**定向复验**

```text
使用 $architecture-audit 对照 docs/audits/initial.md，只复验任务调度模块及受影响的调用方。重点检查取消、重试和租约接管，沿用原问题 ID。
```

**最终验收**

```text
使用 $architecture-audit 对照上次报告，对整个项目做最终验收。以改造前的提交为性能基线，给出可比实测结果和能否结束专项的结论。
```

复评时提供可读取的上次报告和基线提交。没有历史资料时，首次发现的问题会记录为来源待确认。默认在对话中输出报告，跨会话复用时建议指定新的报告路径，保留旧版。

### 如何判断能否结束改造

技能按[检查矩阵](skills/architecture-audit/references/checks.md)追踪业务入口、规则归属和副作用。报告会区分已验证、未验证和不适用的范围。例如，入口授权后，用户仍可能在等待数据库锁时被撤权。此时应保留锁内复核，并验证撤权后无法写入。

按[问题验证与复评规则](skills/architecture-audit/references/verification.md)，P0、P1 阻断验收，P2 结合收益和改造成本决定是否处理，P3 默认省略。允许零发现。

| 结论 | 含义 |
| --- | --- |
| 不通过 | 仍有阻断问题，或已证实违反明确验收要求。 |
| 证据不足 | 缺少关键链路验证、必要测试或要求的性能对比，暂时无法判断。 |
| 有条件通过 | 关键要求已满足，仍需补充非关键验证或决定如何处理 P2。 |
| 通过 | 检查范围和关键约束均有证据支持，剩余风险已有处理依据，可以结束专项。 |

[验收报告模板](skills/architecture-audit/assets/report.md) 包含版本基线、覆盖矩阵、验证证据、历史问题对账和应保留的设计。
