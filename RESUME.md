## 2026-11-17 Codex · 停用旧Claude Docker入口（仅本机）

- 用户明确不允许从Docker启动Claude，要求去除相关自动启动入口。将docker-compose.claude.yml改名docker-compose.claude.yml.disabled，将Dockerfile.claude改名Dockerfile.claude.disabled；旧路径均已不存在，内容hash与备份一致。只停用文件入口，不删除镜像、容器或虚拟磁盘，不修改站点内容/部署配置。
- Docker Desktop开机自启配置AutoStart已是false，三个已知contexts当前不可达；没有为核验而启动Docker或Colima，避免触发历史容器。既有容器restart策略未能读取/修改，不能声称全已关闭。恢复文件入口或核验历史容器必须先重新确认用户意图。
- 私有备份：~/Library/Application Support/Claude Desktop Guard/backups/disable-autostart-20261117-212124/，含两源文件和changes.json，不入本仓库。验证原路径不存在、.disabled文件存在且hash一致；旧claude-docker函数此前已移除。本次仅本地提交，不推送、不触发网站部署。

