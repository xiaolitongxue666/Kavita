<!-- generated-from: .agent/rules/testing.md -->

# 测试规范

- 单仓：`docker compose -f deploy/vps/docker-compose.yml config` + `curl --noproxy '*' http://127.0.0.1:5000/`
- 关联仓：生产 `/kavita/`（要 vps_nginx）

