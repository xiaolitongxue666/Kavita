# Kavita

本 fork 的 VPS overlay 在 `deploy/vps/`。目录名大小写锁定。

项目布局真源是 [`.agent/`](.agent/)：规则 `.agent/rules/`，记忆 `.agent/memory/`，技能 `.agent/skills/`。会话开始读本文件、`.agent/rules/`、`.agent/memory/project.md`、`.agent/memory/decisions.md`。`progress.md` / `failures.md` / `discoveries.md` 按需读。根 [`PROJECT_MEMORY.md`](PROJECT_MEMORY.md) 只指向决策记忆。

## 入口

- 部署：[`deploy/vps/README.md`](deploy/vps/README.md)
- 生产：`cd deploy/vps && COMPOSE_IGNORE_ORPHANS=true docker compose up -d --no-build`
- 单仓测试：`docker compose -f deploy/vps/docker-compose.yml config`

## Agent 行为

1. 与用户交互使用中文。
2. Base URL=`/kavita/`。精读用 EPUB。
3. 决策只写 `.agent/memory/decisions.md`。
4. 投影文件不要手改。
