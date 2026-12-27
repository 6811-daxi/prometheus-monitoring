# 服务器监控告警系统

**Prometheus + Grafana + Alertmanager + 钉钉机器人｜在 VirtualBox 里从零搭出的监控告警闭环**

`Ubuntu 22.04 LTS`　`Docker`　`Prometheus`　`Grafana`　`node_exporter`　`Alertmanager`　`webhook-dingtalk`

实践时间：**2026-09-21 — 2026-09-27**　·　整理：2026-12-27

---

## 项目简介

在一台 Windows 电脑上用 VirtualBox 建了一台 Ubuntu 22.04 虚拟机，从零把一套服务器监控告警系统搭起来并跑通：

- **采集**：node_exporter 暴露主机指标（CPU、内存等）
- **存储与查询**：Prometheus 定时抓取、按时间序列存储，用 PromQL 查询
- **可视化**：Grafana 接入 Prometheus，做 CPU 使用率面板
- **告警**：Prometheus 按规则计算，触发后交给 Alertmanager，经 webhook-dingtalk 转发到钉钉群机器人（加签模式）

最终效果：CPU 使用率超过 80% 持续 1 分钟，钉钉群里的机器人自动发出 `[FIRING:1]` 告警。

## 系统架构

```mermaid
flowchart LR
    NE["node_exporter :9100"] -->|"抓取 /metrics"| P["Prometheus :9090"]
    P -->|PromQL| G["Grafana :3000"]
    P -->|"规则 alert.yml"| AM["Alertmanager"]
    AM -->|webhook| WD["webhook-dingtalk :8060"]
    WD -->|"加签 + 关键词"| DD["钉钉群机器人"]
```

所有组件都跑在同一台虚拟机的 Docker 容器里，统一在仅主机网段 `192.168.56.0/24`，宿主机可以直连查看。

## 环境与组件

| 组件 | 说明 |
| --- | --- |
| 宿主机 | Windows + VirtualBox（Guest Additions 7.2.8） |
| 虚拟机 | 名称 `22.04`，Ubuntu 22.04 LTS，内核 6.8.0-138-generic，2 GB 内存 |
| 网络 | 网卡 1 NAT（出网装依赖）+ 网卡 2 仅主机（宿主机互通），系统内固定 IP `192.168.56.103` |
| node_exporter | 端口 `9100`，采集主机指标 |
| Prometheus | 端口 `9090`，抓取、存储、按规则计算告警 |
| Grafana | 端口 `3000`，可视化面板 |
| Alertmanager | 接收 Prometheus 告警并按 route 分发 |
| webhook-dingtalk | 端口 `8060`，把 webhook 转成钉钉机器人消息 |
| 钉钉 | 自建群「监控告警测试」+ 自定义机器人「监控告警」，加签模式 |

## 实践过程

按时间顺序记录，每一步都留了截图，编号与下方[证据链](#证据链)一一对应。

### 阶段 0｜环境准备（9 月中旬）

装 VirtualBox、导入 Ubuntu 22.04，网卡配成 NAT + 仅主机双网卡，确认宿主机能 ping 通虚拟机；装 Docker 并配国内镜像加速。这段是纯系统层操作，没有单独截图，结果体现在后面所有截图里的 `192.168.56.x` 地址和 9090 / 3000 端口上。

### 阶段 1｜9-21 20:57 — 先把指标采上来

起 node_exporter 和 Prometheus 容器，写 `prometheus.yml` 抓 `192.168.56.102:9100`。打开 Prometheus 的 Query 页面，先确认服务本身能访问（图 01），再查 `node_cpu_seconds_total`，8 个 `mode` 的序列全部返回（图 02）。

**结果**：采集链路通了，Prometheus 里已经有数据。

![图 01](docs/images/01-prometheus-query.png)

*图 01｜2026-09-21 20:57 Prometheus 已在 192.168.56.102:9090 正常运行（Query 页面）。*

![图 02](docs/images/02-node-exporter-metrics.png)

*图 02｜2026-09-21 21:02 查询 node_cpu_seconds_total，8 个 mode 的序列全部返回，instance 为 192.168.56.102:9100、job 为 node —— 说明 node_exporter 已被成功抓取。*

### 阶段 2｜9-23 20:49 — 把 Grafana 接进来

登录 Grafana（图 03）、进入首页（图 04）；顺手查了 `node_memory_MemTotal_bytes`，确认内存指标也在（图 05）。

![图 03](docs/images/03-grafana-login.png)

*图 03｜2026-09-23 20:49 Grafana 跑在 192.168.56.103:3000，登录页正常打开。*

![图 04](docs/images/04-grafana-home.png)

*图 04｜2026-09-23 20:51 用 admin 登录后的 Grafana 首页。*

![图 05](docs/images/05-prometheus-memory-query.png)

*图 05｜2026-09-23 21:05 查询 node_memory_MemTotal_bytes，返回 192.168.56.103:9100 的 2064093184 字节（约 1.92 GiB，与虚拟机 2 GB 内存吻合）—— 不只是 CPU，内存指标同样采得到。*

### 阶段 3｜9-23 21:07 — 配数据源、做面板

在 Connections 里新增 Prometheus 数据源（图 06）。地址没有填 `localhost`，而是填虚拟机在仅主机网段的地址 `http://192.168.56.103:9090`（图 07）。

面板查询用的 PromQL：

```promql
100 - (avg by (mode) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

曲线就是 CPU 使用率，随负载起伏（图 14）。

![图 06](docs/images/06-grafana-add-datasource.png)

*图 06｜2026-09-23 21:07 Grafana → Connections 新增数据源，准备接入 Prometheus。*

![图 07](docs/images/07-grafana-datasource.png)

*图 07｜2026-09-23 21:11 Prometheus 数据源地址填的是仅主机网段的 http://192.168.56.103:9090，而不是 localhost。*

### 阶段 4｜9-23 晚 — 接上告警链路

Alertmanager 的 receiver 指向 webhook-dingtalk：

```yaml
route:
  receiver: webhook1
receivers:
  - name: webhook1
    webhook_configs:
      - url: http://192.168.56.103:8060/dingtalk/webhook1/send
```

告警规则写在 `/etc/prometheus/rules/alert.yml`，组名 `node_alerts`：

```yaml
groups:
  - name: node_alerts
    rules:
      - alert: HighCpuUsage
        expr: 100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "CPU使用率过高"
          description: "实例 {{ $labels.instance }} CPU使用率超过80%，当前值 {{ $value }}%"
```

### 阶段 5｜9-27 16:25 — 钉钉联调：从失败到成功

建群、加机器人。第一版只开了「自定义关键词：告警」，推出去群里是两条空白消息（图 10），服务端日志报 `respCode=3100` —— 钉钉侧的内容校验没过。

把机器人安全设置改成「自定义关键词 + 加签」（图 08），再推一次：16:28 群里收到 `[FIRING:1] Alerts Firing [WARNING] 这是一条测试消息`（图 11）。

![图 08](docs/images/08-dingtalk-robot-sign.png)

*图 08｜2026-09-27 16:25 钉钉群机器人安全设置：自定义关键词「告警」+ 加签（签名密钥已打码）。*

![图 09](docs/images/09-dingtalk-group.png)

*图 09｜2026-09-27 16:26 自建钉钉群「监控告警测试」，机器人「监控告警」已入群。*

![图 10](docs/images/10-dingtalk-empty.png)

*图 10｜2026-09-27 16:28 改造前的两条消息在群里是空白的 —— 内容被钉钉侧拦截。*

![图 11](docs/images/11-dingtalk-firing.png)

*图 11｜2026-09-27 16:29 改成加签后，群里收到 [FIRING:1] Alerts Firing [WARNING] 这是一条测试消息。*

### 阶段 6｜9-27 16:41 — 规则真的触发了

把 CPU 打高，Prometheus 的 `/alerts` 页面里 `HighCpuUsage` 变成 **FIRING**，`Active Since 2m`、`Value 100`（图 12）。

### 阶段 7｜9-27 17:16 — 归档

把项目说明整理成 README 推到 GitHub，首次提交 `fce0bb7`（图 13）。

![图 12](docs/images/12-prometheus-alert.png)

*图 12｜2026-09-27 16:41 Prometheus /alerts：规则文件 /etc/prometheus/rules/alert.yml，HighCpuUsage 处于 FIRING，表达式与 for: 1m 清晰可见。*

![图 13](docs/images/13-github-repo.png)

*图 13｜2026-09-27 17:16 GitHub 仓库 6811-daxi/prometheus-monitoring，README 标题「服务器监控系统」，技术栈与实现一一对应。*

![图 14](docs/images/14-grafana-cpu-panel.png)

*图 14｜2026-09-27 Grafana 面板：数据源 prometheus，查询 100-(avg by (mode)(rate(node_cpu_seconds_total{mode="idle"}[5m]))*100)，曲线即 CPU 使用率。*

## 三个坑与解决办法

| # | 现象 | 根因 | 处理 |
| --- | --- | --- | --- |
| 1 | 虚拟机重启后 IP 变了，抓取目标和数据源全指错 | 仅主机网卡的地址由 DHCP 分配，不固定 | 用 netplan 配静态 IP，固定成 `192.168.56.103` |
| 2 | 容器里的 Grafana 连不上 Prometheus | 容器内的 `localhost` 指容器自己，不是宿主机 | 数据源改填宿主机地址 `192.168.56.103:9090` |
| 3 | 钉钉群里是空白消息，接口返回 3100 | 只配关键词、消息没命中，被钉钉拦掉 | 改加签模式，`timestamp + sign` 一起发 |

### 坑 1｜IP 会漂

9-21 的截图里，Prometheus 抓的是 `192.168.56.102:9100`（图 02）；9-23 之后，数据源和告警实例都变成了 `192.168.56.103`（图 05、图 07、图 12）。地址确实变过，这就是当时下决心固定 IP 的原因。

处理：在 `/etc/netplan/*.yaml` 里给仅主机网卡写死地址，`netplan apply` 生效。之后所有组件地址不再变。

### 坑 2｜容器之间不通

Prometheus 和 Grafana 分容器运行。Grafana 数据源如果写 `http://localhost:9090`，请求会打到 Grafana 容器自己身上，必然连不上。

处理：换成虚拟机在仅主机网段的地址（图 07 的 `http://192.168.56.103:9090`），容器经 Docker 网关访问宿主机端口，一次就通。

### 坑 3｜钉钉 3100

第一版只勾了「自定义关键词」，以为消息里带「告警」两个字就行，结果群里两条空白（图 10），webhook-dingtalk 日志 `respCode=3100`。

处理：机器人安全设置改成「自定义关键词 + 加签」（图 08），webhook-dingtalk 侧填同一个签名密钥，由它计算 `timestamp` 和 `sign` 拼进请求。改完立刻收到消息（图 11）。

## 成果验证

- 钉钉群收到告警：`[FIRING:1] Alerts Firing [WARNING]`（图 11）
- Prometheus 规则页：`HighCpuUsage` 处于 FIRING，表达式与 `for: 1m` 都在（图 12）
- Grafana 面板：CPU 使用率曲线（图 14）
- 仓库：本仓库，首次提交 2026-09-27 17:16（图 13）

## 证据链

| 编号 | 时间 | 内容 | 文件 |
| --- | --- | --- | --- |
| 01 | 09-21 20:57 | Prometheus 已在 192.168.56.102:9090 运行 | `docs/images/01-prometheus-query.png` |
| 02 | 09-21 21:02 | node_cpu_seconds_total 返回 8 个 mode，采集打通 | `docs/images/02-node-exporter-metrics.png` |
| 03 | 09-23 20:49 | Grafana 登录页（192.168.56.103:3000） | `docs/images/03-grafana-login.png` |
| 04 | 09-23 20:51 | Grafana 首页，admin 已登录 | `docs/images/04-grafana-home.png` |
| 05 | 09-23 21:05 | node_memory_MemTotal_bytes ≈ 1.92 GiB | `docs/images/05-prometheus-memory-query.png` |
| 06 | 09-23 21:07 | 新增 Prometheus 数据源 | `docs/images/06-grafana-add-datasource.png` |
| 07 | 09-23 21:11 | 数据源地址 http://192.168.56.103:9090 | `docs/images/07-grafana-datasource.png` |
| 08 | 09-27 16:25 | 钉钉机器人：关键词「告警」+ 加签（密钥打码） | `docs/images/08-dingtalk-robot-sign.png` |
| 09 | 09-27 16:26 | 群「监控告警测试」与机器人入群 | `docs/images/09-dingtalk-group.png` |
| 10 | 09-27 16:28 | 改造前的空白消息 | `docs/images/10-dingtalk-empty.png` |
| 11 | 09-27 16:29 | 收到 [FIRING:1] 告警 | `docs/images/11-dingtalk-firing.png` |
| 12 | 09-27 16:41 | HighCpuUsage FIRING，for: 1m | `docs/images/12-prometheus-alert.png` |
| 13 | 09-27 17:16 | GitHub 仓库与首次提交 | `docs/images/13-github-repo.png` |
| 14 | 09-27 | CPU 使用率面板 | `docs/images/14-grafana-cpu-panel.png` |

## 复现参考

以下配置按当时环境还原，`access_token`、签名密钥等敏感值用占位符代替。

### netplan 静态 IP

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: false
      addresses: [192.168.56.103/24]
```

### 启动容器

```bash
docker run -d --name node-exporter -p 9100:9100 prom/node-exporter
docker run -d --name prometheus -p 9090:9090 \
  -v $PWD/prometheus.yml:/etc/prometheus/prometheus.yml \
  -v $PWD/rules:/etc/prometheus/rules prom/prometheus
docker run -d --name grafana -p 3000:3000 grafana/grafana
```

### prometheus.yml

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: node
    static_configs:
      - targets: ['192.168.56.103:9100']
```

### webhook-dingtalk

```yaml
targets:
  webhook1:
    url: https://oapi.dingtalk.com/robot/send?access_token=你的token
    secret: 你的加签密钥
```

## 目录结构

```
.
├── README.md
└── docs
    └── images   # 14 张过程截图
```

## 说明

- 截图全部来自本机，除图 08 的签名密钥打码外未做修改。
- 图 08 只保留了机器人安全设置对话框，终端中含 token 的部分没有公开。
- 这是虚拟机里的练习环境，端口没有对公网开放。
