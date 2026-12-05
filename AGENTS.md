# AGENTS.md

## AI 代码提交规则

> **强制人工审核与提交。** AI 编写或修改的代码须先由人工审核。审核通过后，必须由人工亲自执行 `git add`、`git commit` 和 `git push`。AI 代理不得执行这些操作，也不得通过脚本或自动化代办。

## Repository skills

- When changing `template/service`, the target grpc-kit/pkg version, `internal/projectmigrate` compatibility assets or diagnostics, or the `test-compatibility` gate, read `.agents/skills/maintain-project-migration/SKILL.md` completely and follow its referenced SOP.
- The migration skill governs CLI maintainer work. Do not copy it into generated service projects; service-level business skills have a different ownership and release lifecycle.

