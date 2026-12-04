# 墨影群英录 · 安装与下载

原创国风人物抽卡收藏游戏，支持 x86 与 ARM 飞牛 NAS。

![墨影群英录](logo.png)

## Docker Hub 镜像

镜像：xiaoluya/mythcards:2.10.6

多架构 manifest 支持 linux/amd64 与 linux/arm64。

## 飞牛 FPK

正式 FPK 与 SHA256 校验文件会放在 downloads/ 目录及 GitHub Release。

FPK 不包含 /var/run/docker.sock 挂载，不访问宿主机 Docker 管理接口；数据保存在应用数据卷内。

## 端口

默认 5680。

## 源码

源码保存在私有仓库，不随公开下载仓发布。

## 当前发布包

- FPK：`downloads/HuaxiaQunying-2.10.6-all-Feiniu-NoDockerSock.fpk`
- SHA256：`64c842def847d7d60c0c9011f49f5ec7312a65d2333d94afdeab5ad7ef249c0e`
- 镜像 digest：`xiaoluya/mythcards:2.10.6@sha256:d1b83c54f91250fc55b962e68f647d3516d8d61e9344fa724053f6290318a924`
- 支持 x86 与 ARM；平台标记 all；不挂载宿主机 Docker 管理接口；数据目录位于套件内。
