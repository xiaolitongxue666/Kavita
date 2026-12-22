<!-- generated-from: .agent/rules/architecture.md -->

# 架构规则

- 本 fork 的 VPS overlay 在 `deploy/vps/`。只听 `127.0.0.1:5000`，由 vps_nginx 反代 `/kavita/`。
- Admin Base URL 必须 `/kavita/`。Nginx **不剥**前缀。
- 镜像钉 `jvmilazz0/kavita:0.9.1`。目录名大小写锁定为 `Kavita`。
- 生产路径 `/home/ubuntu/Code/VPS/Kavita`。
- 书库 `deploy/vps/books/<Series>/`。EPUB 优先。不要把 Paperless `originals/` 当 library 根。
- 不改上游应用核心。细节见 [`deploy/vps/README.md`](../../deploy/vps/README.md)。

