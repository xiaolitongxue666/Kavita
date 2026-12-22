# Project Memory (Compact)

1) **路径** — 目录名 `Kavita`。本机 `Code/VPS/Kavita`。生产 `/home/ubuntu/Code/VPS/Kavita`。分支 `develop`。
2) **部署** — `cd deploy/vps && COMPOSE_IGNORE_ORPHANS=true docker compose up -d --no-build`。镜像 `jvmilazz0/kavita:0.9.1`。环回 `:5000`。
3) **前缀** — Base URL=`/kavita/`。Nginx 不剥前缀。
4) **书库** — `deploy/vps/books/<Series>/`。EPUB 优先。`books/**` 忽略。本地书不自动同步 VPS。
5) **zlib** — 本机 MCP `zlib-kavita`，代理 `127.0.0.1:7890`。不 `git add` 书。
6) **上游** — 不改 Kavita 应用核心。Gitea 无此仓。
