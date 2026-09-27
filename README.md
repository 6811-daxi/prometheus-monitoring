# 服务器监控系统

## 项目简介
在 VirtualBox 虚拟机中搭建了一套企业级服务器监控系统，实现了服务器指标采集、存储、可视化、告警通知的完整链路。

## 技术栈
- Ubuntu 22.04 LTS
- Docker
- Prometheus（数据存储与告警）
- Grafana（数据可视化）
- node_exporter（指标采集）
- Alertmanager + webhook-dingtalk（告警通知）
- 钉钉机器人（接收告警）

## 系统架构
