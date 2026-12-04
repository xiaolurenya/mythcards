# 安装说明

1. 在飞牛应用中心安装 downloads/ 中对应版本的 FPK。
2. 或使用 Docker Compose 拉取 xiaoluya/mythcards:2.10.6。
3. 默认端口 5680。
4. 数据保存在应用数据卷 /app/data，升级与重建容器不会删除。

本应用不挂载 /var/run/docker.sock，不需要宿主机 Docker 管理权限。
