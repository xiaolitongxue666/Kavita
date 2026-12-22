<!-- generated-from: .agent/rules/security.md -->

# 安全约束

- 勿提交 `admin-credentials.txt`、`books/**`（保留 `.gitkeep`）。
- 禁止 `compose down -v` / `volume rm`。
- 除用户明确要求外，不 commit、不 push。不开上游 PR。Gitea 未镜像本仓。

