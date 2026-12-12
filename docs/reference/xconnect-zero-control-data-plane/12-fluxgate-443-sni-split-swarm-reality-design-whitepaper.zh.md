---
title: FluxGate 扩展设计白皮书：443 端口 SNI 分流与蜂群模式下的 REALITY 调度
description: 设计白皮书。面向 AI 加速场景，在只扩展 FluxGate、Xray-core 与客户端保持原版 v26.11.9 的前提下，让主力 VLESS + RAW + REALITY + Vision 与现有 HTTPS/XHTTP 备选线路共用每个蜂群节点的 443，并按蜂群原则（本机优先、最多 1 跳溢出）调度 REALITY 连接。附 2026-12-12 后续进展。
slug: fluxgate-443-sni-split-swarm-reality-design-whitepaper
lang: zh
date: 2026-12-12
status: proposed-design-draft
category: reference
tags:
  - fluxgate
  - xconnect
  - reality
  - xhttp
  - sni-split
  - swarm
  - ai-acceleration
  - whitepaper
  - design
---

# FluxGate 扩展设计：443 端口 SNI 分流与蜂群模式下的 REALITY 调度

> [!NOTE]
> **归档说明（设计白皮书，2026-12-12 归档）**：本文归档此前的 FluxGate 扩展设计规划，记录为**设计白皮书**。原文状态为**设计草案（Proposed）**，下文原样保留该说明与全部正文。PDF 版本：[12-fluxgate-443-sni-split-swarm-reality-design-whitepaper.zh.pdf](12-fluxgate-443-sni-split-swarm-reality-design-whitepaper.zh.pdf)，为 2026-12-11 生成的原始设计稿，不含本归档说明和文末的「后续进展」。
>
> **背景整理**：
> - 前面几轮评估确定了两套面向 AI 加速的 Xray 组合：**主力 VLESS + RAW + REALITY + Vision**（直连，不开 VLESS Encryption，保留 Vision Splice）；**备选 VLESS Encryption + XHTTP + TLS + Vision**（经 CDN）。
> - 约束：**只扩展 FluxGate**，Xray 节点和客户端都保持原版 v26.11.9，只允许调整配置。
> - 目标：在每个蜂群节点上**统一 443**，让现有 HTTPS 站点与 XHTTP 备选线路和 REALITY 主力线路共用 443，并在不改变 REALITY 字节流的前提下按蜂群原则调度 REALITY 连接（本机优先，过载或故障时溢出到同组节点，最多 1 跳）。
> - 设计撰写时的基准：FluxGate `origin/main` @ `d26765c`（0.2.1），Xray-core v26.11.9。设计之后的实现进展见文末「[后续进展（2026-12-12）](#后续进展2026-12-12)」。

> **文档状态**：设计草案（Proposed）。文中所有 FluxGate 新模块、配置语法、端口和指标均为**提议**，截至撰写时尚未实现，也没有做过代码验证或性能实测。
> **FluxGate 基准**：`ai-workspace-xstream/fluxgate` `origin/main` @ `d26765c`（2026-12-06 22:38，UTC+8）。`Cargo.toml` 版本为 `0.2.1`；Helm Chart 版本 `0.3.1`，`appVersion` 为 `0.3.0`。蜂群分组模式目前只是 `docs/roadmap-v0.3.0.md` 中的规划，`src/` 中还没有实现。
> **Xray-core 基准**：上游正式版 `v26.11.9`（`676eaf6`），**保持原版，不做任何修改**。
> **聚焦组合**：主力 **VLESS + RAW + REALITY + Vision**（不开 VLESS Encryption）；备选 **VLESS Encryption + XHTTP + TLS + Vision**（经 CDN）。
> **主要场景**：AI 加速。
> **约束**：只扩展 FluxGate。Xray 节点和客户端都保持原版 v26.11.9，只允许调整它们的配置。

---

## 目录

1. [背景、目标与范围](#1-背景目标与范围)
2. [集群拓扑](#2-集群拓扑)
3. [443 端口 SNI 分流设计](#3-443-端口-sni-分流设计)
4. [蜂群模式下的 REALITY 调度](#4-蜂群模式下的-reality-调度)
5. [备选组合的处理](#5-备选组合的处理vless-encryption--xhttp--tls--vision)
6. [模块划分](#6-模块划分)
7. [配置语法（提议）](#7-配置语法提议)
8. [实现顺序](#8-实现顺序)
9. [风险、待决问题与未验证事项](#9-风险待决问题与未验证事项)
10. [参考资料](#10-参考资料)

---

## 1. 背景、目标与范围

### 1.1 背景

- 前面几轮评估确定了两套面向 AI 加速的组合：
  - **主力：VLESS + RAW + REALITY + Vision**。直连，Vision 可以使用 Splice 零拷贝转发。叠加 VLESS Encryption 会在外层有 REALITY/TLS 时关闭 Splice（v26.11.9 `proxy/vless/inbound/inbound.go` 第 564 行附近），所以主力不开 ENC。
  - **备选：VLESS Encryption + XHTTP + TLS + Vision**。作者推荐的过 CDN 方案。在 XHTTP 上使用 Vision 必须配合 VLESS Encryption，否则客户端会报 `XTLS only supports TLS and REALITY directly for now.`。
- FluxGate 目前是基于 Pingora 0.9.1 的 HTTP/HTTPS 反向代理。HTTPS 在本机终止 TLS，再按 Host 路由；现有节点通过 `/split` 路径把 XHTTP 转发到本机 Xray 的 Unix socket（`examples/conf.d/jp-xconnect.conf`）。
- 负载均衡方面，FluxGate 目前只有 `hybrid_proxy` 的 `weighted_failover`（可按 `sticky_key` 粘滞，失败时回切一跳）。它没有主动健康检查，也没有四层转发能力。
- v0.3.0 规划的**蜂群分组模式**主张：不设独立的前置中心 LB；每个节点都是公网入口；水位正常时本机优先；过载或故障时把新会话溢出到同组负载较低的节点，最多 1 跳；配合 DNS GTM 在源头分配流量。

### 1.2 目标

1. 在**每个蜂群节点的 443 端口**上，让现有 HTTPS 服务（站点、XHTTP 备选线路）与 REALITY 主力线路**共用 443**。
2. 在不改变 REALITY 字节流的前提下，按蜂群原则调度 REALITY 连接：**本机优先，过载或故障时溢出到同组节点，最多 1 跳**。
3. 让备选的 CDN + XHTTP 线路与主力线路在同一套节点上共存，并说明客户端或 DNS 如何切换到备选线路。
4. 给出模块划分、配置语法草案、实现顺序和验收标准，便于后续在 FluxGate 中实现。

### 1.3 非目标

- 不修改 Xray-core 的任何代码。
- 不在 FluxGate 中解密或解析 REALITY、VLESS 内容。
- 不把 REALITY 连接转换成 XHTTP，反之亦然（四层透传做不到协议转换，见第 5 节）。
- 不新增独立的前置中心 LB 节点。此前讨论过的“中心 L4 入口”方案与蜂群原则冲突，本文不再采用。
- 不涉及 Kubernetes 中 `traefik-ingress` 后面的 Helm 部署形态。本文面向直接持有公网 443 的边缘节点（路线图中的东京 Plus 节点池）。

### 1.4 AI 加速流量特点与设计取向

| 流量特点 | 对设计的影响 |
| :--- | :--- |
| 对话、流式输出（如 SSE）连接时间长，单次数据量小 | 已建立的 REALITY TCP 连接**绑定在一个节点上**，调度只针对**新连接**；不能为了均衡而中断存量流。 |
| 首字延迟敏感 | 默认走**本机** Xray，不多绕一跳；只有本机过载或故障时才跨节点转发。 |
| 上传文件、图片或批量请求，需要吞吐 | 主力组合保留 Vision Splice；FluxGate 只做字节级双向转发，不缓冲、不改写。 |
| 连接中断会打断正在进行的回答 | 节点故障无法迁移已有连接，只能让客户端尽快重连；FluxGate 负责尽快发现故障并关闭失效连接。 |

---

## 2. 集群拓扑

### 2.1 总体拓扑

```mermaid
flowchart TB
    subgraph SRC["源头调度（DNS 平面）"]
        GTM["DNS GTM 统一入口<br/>jp-xconnect-plus.svc.plus<br/>多 A 记录，仅 DNS 解析，不经 CDN 代理"]
        CDN["CDN 备用入口<br/>CDN_DOMAIN<br/>VLESS Encryption + XHTTP + TLS + Vision"]
    end

    C1["客户端 A<br/>原版 Xray v26.11.9<br/>主力出站：REALITY，SNI=TARGET_DOMAIN"]
    C2["客户端 B<br/>原版 Xray v26.11.9<br/>备选出站：XHTTP + TLS"]

    C1 -->|"解析统一入口"| GTM
    C2 -->|"备用线路"| CDN

    subgraph SWARM["蜂群分组 jp-plus（每个节点都是公网入口）"]
        direction LR
        subgraph N1["jp-xconnect-plus-01"]
            F1["FluxGate :443<br/>SNI 分流（提议）"]
            R1["Xray REALITY 入站<br/>127.0.0.1:8443（提议）"]
            X1["Xray XHTTP 入站<br/>/dev/shm/xray.sock"]
            P1["内部 REALITY 接收端口<br/>PEER_INTERNAL_IP:9443（提议）"]
            F1 -->|"SNI ∈ REALITY serverNames"| R1
            F1 -->|"其他 SNI：终止 TLS"| X1
            P1 -->|"只落本机"| R1
        end
        subgraph N2["jp-xconnect-plus-02"]
            F2["FluxGate :443<br/>SNI 分流（提议）"]
            R2["Xray REALITY 入站<br/>127.0.0.1:8443"]
            X2["Xray XHTTP 入站<br/>/dev/shm/xray.sock"]
            P2["内部 REALITY 接收端口<br/>PEER_INTERNAL_IP:9443"]
            F2 -->|"SNI ∈ REALITY serverNames"| R2
            F2 -->|"其他 SNI：终止 TLS"| X2
            P2 -->|"只落本机"| R2
        end
        subgraph N3["jp-xconnect-plus-03 ... N"]
            F3["FluxGate :443"]
            R3["Xray REALITY 入站"]
            F3 --> R3
        end
        F1 -.->|"本机过载或故障：<br/>新 REALITY 连接转发 1 跳"| P2
        F1 <-.->|"Gossip 心跳<br/>/_fluxgate/swarm/heartbeat"| F2
        F2 <-.-> F3
    end

    GTM -->|"TCP 443"| F1
    GTM -->|"TCP 443"| F2
    GTM -->|"TCP 443"| F3
    CDN -->|"回源 HTTPS 或 HTTP<br/>Host = 节点站点域名"| F2
```

说明：
- **主力路径**：客户端连接统一入口域名解析出的某个节点 IP，TLS ClientHello 中的 SNI 是 REALITY 的 `serverNames`（`TARGET_DOMAIN`），**不是**入口域名本身。
- **备选路径**：客户端连接 `CDN_DOMAIN`，由 CDN 终止 TLS 后回源到某个节点的 443（或 CDN 指定的源站）。回源连接的 SNI/Host 是节点的 HTTPS 站点域名，因此走现有 HTTPS 终止和 `/split` XHTTP 路由。
- 统一入口域名必须是**仅 DNS 解析**（例如 Cloudflare 的 DNS only）。如果经过 CDN 代理，REALITY 握手会被 CDN 终止而失败。

### 2.2 单节点内部结构

```mermaid
flowchart LR
    IN["公网 TCP :443"] --> ACC["L4 接入循环<br/>预读 ClientHello（只读不改）"]
    ACC -->|"SNI ∈ REALITY serverNames"| SCH["REALITY 调度器<br/>本机优先 / 溢出决策"]
    ACC -->|"SNI 属于 HTTPS 站点"| TLS["HTTPS 终止<br/>复用 DynamicTlsAccept"]
    ACC -->|"无 SNI / 未知 SNI / 非 TLS"| DEF["default 策略"]
    DEF -.-> TLS
    DEF -.-> SCH

    SCH -->|"本机健康且未过载"| LX["本机 Xray REALITY<br/>127.0.0.1:8443"]
    SCH -->|"本机过载或故障"| PEER["同组节点内部端口<br/>PEER:9443"]

    PIN["内部接收端口<br/>PEER_INTERNAL_IP:9443<br/>来源 IP 白名单"] -->|"强制本机，不再转发"| LX

    TLS --> RT["现有站点路由<br/>CompiledRouter"]
    RT -->|"/split, /split/*"| XU["Xray XHTTP<br/>unix:/dev/shm/xray.sock"]
    RT --> OTHER["其他站点响应"]

    HC["健康检查<br/>TCP 探测 + 原版 xray 探测进程"] -.-> SCH
    SW["蜂群负载分 / PeerTable<br/>（路线图规划）"] -.-> SCH
```

### 2.3 正常路径（本机优先）

```mermaid
sequenceDiagram
    participant C as 客户端（原版 Xray）
    participant D as DNS GTM
    participant F as 节点 01 FluxGate :443
    participant X as 节点 01 Xray REALITY 127.0.0.1:8443
    C->>D: 解析 jp-xconnect-plus.svc.plus
    D-->>C: 节点 01 / 02 / ... 的 IP
    C->>F: TCP 连接，ClientHello（SNI=TARGET_DOMAIN）
    F->>F: 预读 SNI，判定为 REALITY
    F->>F: 本机负载分 ≤ low_watermark 且本机 REALITY 健康
    F->>X: 建立本机连接，原样转发已读字节和后续字节
    X-->>C: REALITY 握手与 VLESS 数据（经 FluxGate 双向透传）
```

### 2.4 过载溢出路径（1 跳）

```mermaid
sequenceDiagram
    participant C as 客户端
    participant F1 as 节点 01 FluxGate（过载）
    participant P2 as 节点 02 内部端口 :9443
    participant X2 as 节点 02 Xray REALITY
    C->>F1: 新 TCP 连接，SNI=TARGET_DOMAIN
    F1->>F1: 本机负载分进入黄色或红色区间，选出负载较低的节点 02
    F1->>P2: 新建 TCP 连接（节点间内网或 overlay）
    F1->>P2: 原样转发 ClientHello 及后续字节
    P2->>P2: 校验来源 IP，标记为“来自蜂群”，不再做溢出决策
    P2->>X2: 交给本机 Xray REALITY
    X2-->>C: 响应经 02 → 01 → 客户端 双向透传
```

### 2.5 故障路径

```mermaid
sequenceDiagram
    participant C as 客户端
    participant F1 as 节点 01 FluxGate
    participant X1 as 节点 01 Xray（故障）
    participant P2 as 节点 02 内部端口
    participant G as DNS GTM Coordinator
    Note over X1: 本机 Xray REALITY 探测失败
    X1--xF1: 探测失败，标记本机 REALITY 不健康
    F1->>F1: 关闭本机已落地到 X1 的 REALITY 连接
    C->>C: 连接断开，客户端重连
    C->>F1: 重连（若 DNS 仍指向 01）
    F1->>P2: 新连接转发到健康节点 02（1 跳）
    G->>G: 根据 Gossip 状态把 01 从统一入口摘除（受 TTL 影响）
```

### 2.6 备选 CDN 路径

```mermaid
sequenceDiagram
    participant C as 客户端（备选出站）
    participant CDN as CDN
    participant F as 节点 FluxGate :443
    participant X as 节点 Xray XHTTP（/dev/shm/xray.sock）
    C->>CDN: TLS（SNI=CDN_DOMAIN），XHTTP 请求 /split/...
    CDN->>F: 回源 HTTPS 或 HTTP，SNI/Host = 节点站点域名
    F->>F: SNI 不属于 REALITY serverNames，交给 HTTPS 终止
    F->>X: 现有 /split 路由，h2c 转发
    X-->>C: 响应经 FluxGate → CDN → 客户端
```

### 2.7 端口与监听规划（提议）

| 监听 | 位置 | 用途 | 现状 |
| :--- | :--- | :--- | :--- |
| `0.0.0.0:443` / `[::]:443` | 每个蜂群节点 | 由 FluxGate L4 接入循环接管，按 SNI 分流 | 目前由 Pingora HTTPS 服务直接监听 |
| `0.0.0.0:80` | 每个节点 | HTTP，保持现状（HTTPS 启用时 308 跳转到 HTTPS） | 已有 |
| `127.0.0.1:8443` | 每个节点 | 本机 Xray REALITY 入站，只接受本机连接 | 需要调整 Xray **配置**（不改代码） |
| `/dev/shm/xray.sock` | 每个节点 | 本机 Xray XHTTP 入站 | 已有用法 |
| `PEER_INTERNAL_IP:9443` | 每个节点 | 接收同组节点转发来的 REALITY 连接，只落本机 | 提议新增 |
| `127.0.0.1:10999` | 每个节点 | 原版 xray 探测进程的 socks 端口 | 提议新增（可选） |

---

## 3. 443 端口 SNI 分流设计

### 3.1 基本思路

FluxGate 自己监听 443，接受 TCP 连接后**只读取、不消费也不改写**开头的字节（使用 `MSG_PEEK` 语义），解析出 TLS ClientHello 中的 SNI，然后决定去向：

1. SNI 属于某个 REALITY 分流规则的 `server_names`：把连接（包括已经读到的全部字节）交给 REALITY 调度器。
2. SNI 属于现有 HTTPS 站点：交给现有 HTTPS 终止流程。
3. 其他情况：按 `default` 策略处理。

整个过程不解密、不修改 ClientHello，因此 REALITY 的认证数据和客户端指纹保持原样。

### 3.2 ClientHello 读取与解析

**读取循环**
- 使用 peek 方式读取，循环直到满足以下任一条件：ClientHello 完整、超过 `max_client_hello`、超过 `hello_timeout`、对端关闭。
- 解析单位是 TLS 记录层：每条记录有 5 字节头（类型、版本、长度）。一条 TLS 记录最长 2^14 字节。

**需要处理的情况**
- **TCP 分段**：ClientHello 可能分多次到达，需要持续 peek 直到收齐。
- **握手消息跨记录**：ClientHello 握手消息可能被拆到多条 TLS 记录中，需要按握手层长度拼接。
- **记录交错**：理论上允许在握手消息之间插入其他记录类型，解析时应按握手消息重组，遇到异常则判为解析失败。
- **兼容性记录版本**：记录层版本字段通常是 `0x0301` 或 `0x0303`，不能据此拒绝。

**解析步骤**
1. 检查首字节是否为 `0x16`（handshake）。不是则判为非 TLS。
2. 读取握手头，确认类型为 `0x01`（ClientHello）。
3. 跳过版本（2）、随机数（32）、会话 ID（1 字节长度）、密码套件（2 字节长度）、压缩方法（1 字节长度）。
4. 读取扩展区，遍历扩展，找到类型 `0x0000`（server_name）。
5. 在 server_name 列表中取 `name_type = 0`（host_name）的名称。
6. 规范化：转为小写、去掉末尾的点；拒绝包含非法字符的名称。

**限制与超时（提议默认值，需实测调整）**
- `max_client_hello`：建议 16 KiB。超过则停止等待，按“无法判定”处理。
- `hello_timeout`：建议 3s。超时仍未收齐时按“无法判定”处理。
- 解析过程中所有长度字段都要做边界检查，防止越界读取。

**SNI 加密的情况**
- 如果客户端使用 ECH，外层 SNI 是公开名，真实名称被加密。REALITY 客户端的 SNI 是 `serverNames` 中的明文，不依赖 ECH。启用了 ECH 的普通 HTTPS 客户端会以外层公开名出现，应落到 HTTPS 终止，由 TLS 层处理。这一点需要在集成测试中确认。

### 3.3 分流表

| 条件 | 去向 | 说明 |
| :--- | :--- | :--- |
| SNI 精确匹配某条 `sni_passthrough` 的 `server_names` | 对应的 REALITY 调度器 | 最高优先级 |
| SNI 匹配现有 HTTPS 站点（精确或单级通配，沿用 `DynamicCertStore::lookup_sni` 的匹配规则） | HTTPS 终止 | 保持现有证书选择逻辑 |
| 没有 SNI | `default` | 见 3.5 |
| SNI 不匹配任何规则 | `default` | 见 3.5 |
| 非 TLS 或解析失败 | `non_tls` | 见 3.5 |

**配置校验要求（提议）**
- REALITY `server_names` 与任何 HTTPS 站点域名（包括通配符覆盖范围）**不得重叠**，否则拒绝加载配置。
- 同一个 SNI 不得出现在两条 `sni_passthrough` 规则中。

### 3.4 交给 HTTPS 终止的方式

之前讨论过 Pingora 0.9.1 提供的接口。本次再次核对了 `/tmp/pg` 下的源码：

- `pingora-proxy` 的 `http_proxy()` 文档写明，它用于自定义接入循环，“for example when implementing SNI-based routing that decides between TLS passthrough and TLS termination on a single port”。
- `pingora_core::protocols::tls::server::handshake_with_callback` 是公开函数，`DynamicTlsAccept` 实现了公开的 `TlsAccept` trait。
- 但 `TlsSettings::build()` 和 `Acceptor` 是 `pub(crate)`，FluxGate **无法直接从 `TlsSettings` 取出 `Acceptor`** 来对一个已接受的连接做握手。
- `Acceptor::tls_handshake` 是公开方法，但它所属的 `Acceptor` 类型本身是 `pub(crate)`。

因此有两种实现方式：

| 方式 | 做法 | 优点 | 缺点 / 未验证点 |
| :--- | :--- | :--- | :--- |
| **A. 进程内终止（目标方案）** | L4 循环对需要终止 TLS 的连接，用 FluxGate 自己基于 openssl 构造的 `SslAcceptor` 调用公开的 `handshake_with_callback`，传入 `DynamicTlsAccept`；握手后按 ALPN 构造 HTTP/1.1 或 HTTP/2 会话，调用 `HttpServerApp::process_new_http()`。 | 不增加本机拷贝；保留真实客户端地址。 | 需要在 FluxGate 中重建 Pingora 原本的 ALPN 选择、HTTP/2 连接管理和优雅停机逻辑；握手后 `ssl_digest` 是否完整设置、HTTP/2 会话能否在不改 Pingora 的情况下接入，**尚未验证**。 |
| **B. 本机回环转发（备选方案）** | Pingora HTTPS 服务改为只监听 `127.0.0.1` 上的内部端口；L4 循环把 HTTPS 连接原样转发过去。 | 完全复用现有 HTTPS、证书和 HTTP/2 行为，改动小。 | HTTPS/XHTTP 多一次本机转发；上游看到的客户端地址变成回环地址，`X-Forwarded-For` 会失真，除非内部连接附加 PROXY 协议头并由内部监听解析。 |

**建议**：先用方式 B 打通端到端流程并完成兼容性回归，再评估方式 A。两种方式都**不需要修改 Pingora 或 Xray**。

**ssl_digest 的重要性**：`src/proxy/service.rs` 通过 `session.digest()` 中是否有 `ssl_digest` 判断请求是否为 TLS。如果启用了 HTTPS 且请求不是 TLS，会对带 Host 的请求返回 308 跳转。因此方式 A 必须保证握手后的流带有 `ssl_digest`，否则 HTTPS 请求会被错误地跳转。

### 3.5 默认行为与异常处理

| 情况 | 提议默认行为 | 可选行为 |
| :--- | :--- | :--- |
| 没有 SNI，或 SNI 未知 | `default https`：交给 HTTPS 终止，与当前行为一致 | `default reality <规则名>`：交给 REALITY，由 Xray 按 REALITY 自身逻辑处理未认证连接（转给 `target` 网站） |
| 非 TLS（首字节不是 `0x16`） | `non_tls close`：直接关闭 | `non_tls https`：交给 HTTPS 终止，由其按现有方式失败 |
| ClientHello 超时或超长 | 按“无法判定”处理，走 `default` | 关闭 |
| 对端在发送数据前关闭 | 直接释放连接 | — |

**与 REALITY 回落行为的关系**
- 当 REALITY 节点直接监听 443 时，任何未通过认证的连接（包括探测）都会被转给 `target` 网站，探测者看到的是 `target` 的响应。
- 加入 SNI 分流后，**SNI 为 `TARGET_DOMAIN` 的连接**仍然进入 Xray，回落行为不变。
- **SNI 为其他值或没有 SNI 的探测**会进入 FluxGate 的 HTTPS 终止，看到的是 FluxGate 站点的证书和响应。这与“443 上只有 REALITY”时的表现不同。
- 如果希望未知 SNI 的探测也看到 `target` 网站，可以设置 `default reality`。但这会改变现有 HTTPS 站点对未知 SNI 的行为。两者如何取舍需要结合实际部署决定（见第 9 节）。
- 本文不对哪种默认值更难被识别下结论，这需要在真实网络环境中观察。

### 3.6 热重载与监听生命周期

- 现有热重载（SIGHUP 或 5 秒文件哈希检测 + `ArcSwap`）只替换 `CompiledRouter` 和证书。监听端口在启动时绑定。
- 提议：分流表（SNI 到规则的映射）放入可由 `ArcSwap` 替换的结构，reload 时更新；**监听地址、内部端口等需要重新绑定的项目，变更时要求重启**，并在 reload 日志中提示。
- 启用 L4 分流后，443 的监听从 Pingora 服务转移到 L4 接入循环。这个切换只能在进程启动时完成。

---

## 4. 蜂群模式下的 REALITY 调度

### 4.1 原则对齐

沿用路线图中的蜂群原则，并针对 REALITY 的 TCP 字节流做调整：

| 蜂群原则（路线图） | REALITY 调度中的对应做法 |
| :--- | :--- |
| 不设独立前置中心 LB，每个节点都是公网入口 | 每个节点的 443 都做 SNI 分流，REALITY 默认落本机 |
| 水位正常时 100% 本机处理 | 本机 REALITY 健康且负载分 ≤ `low_watermark` 时，新连接全部落本机 |
| 过载或故障时溢出，最多 1 跳 | 新 REALITY 连接转发到同组节点的**内部接收端口**；内部端口收到的连接只落本机 |
| 通过 `X-Fluxgate-Swarm-Hop` 请求头防环 | REALITY 字节流中**不能插入任何头部**，因此改用“独立内部端口 = 已转发一次”的方式保证 1 跳 |
| L7 按 `/split/<session_id>` 做会话粘滞 | REALITY 是单条 TCP 连接，连接本身天然固定在一个节点上，不需要会话粘滞表 |
| 断网或孤岛时 100% 自治 | 所有同组节点都不可达时，新连接仍落本机（如果本机 REALITY 健康） |
| 1 GiB 边缘节点内存红线 | 每条 L4 连接只维护两个方向的转发缓冲和计数，不保存业务数据 |

### 4.2 本机 REALITY 健康检查

普通 TLS 探测无法判断 REALITY 是否可用：未认证的连接也会拿到 `target` 网站的正常响应。因此分两层：

1. **TCP 探测（基础）**：定期连接 `127.0.0.1:8443`，记录是否成功和连接耗时。只能发现端口未监听或进程退出。
2. **原版 xray 客户端探测（推荐）**：在节点上运行一个独立的原版 `xray` 进程作为探测客户端，连接本机 `127.0.0.1:8443`，使用专用探测用户，通过它的 socks 端口（如 `127.0.0.1:10999`）定期请求一个探测地址。这会走完整的 REALITY 和 VLESS 认证，能发现密钥不匹配、Xray 配置错误等情况。FluxGate 只需要通过 socks5 发起请求，不需要实现 REALITY。
   - 探测配置见 7.4 节，已通过 `xray run -test` 校验，但**没有实际运行探测**。
   - 探测用户建议单独配置，便于在日志中区分。

**被动指标（补充）**
- 连接本机 Xray 失败的次数。
- 连接建立后很快被关闭、且几乎没有服务端数据返回的比例。这个指标只能作为辅助信号，因为正常客户端的短连接也会出现类似现象，阈值需要实测确定。

**同组节点的 REALITY 健康**
- 路线图中的心跳载荷包含 `local_uds_healthy`，用于表示本机 XHTTP 后端是否健康。
- 提议在心跳指标中**新增** `local_reality_healthy` 字段，让其他节点知道对方的 REALITY 是否可用。这属于对规划中协议的扩展，需要在实现蜂群心跳时一并考虑。

### 4.3 负载评分复用与 REALITY 连接数

- 复用路线图规划的负载分 $S \in [0, 100]$，包括加权基础分、内存保护硬顶和本机后端健康度。
- 路线图中的活跃流数（`active_streams`）面向 HTTP/XHTTP。提议把**本机 REALITY 活跃 TCP 连接数**也计入活跃负载，具体权重在实现时确定。
- 水位参数（`low_watermark 70`、`high_watermark 85`、`hysteresis 15`）沿用 `swarm {}` 块中的配置。

### 4.4 溢出决策

只对新到达的 REALITY 连接做决策，已建立的连接不迁移。

| 本机状态 | 决策 |
| :--- | :--- |
| 本机 REALITY 健康，且 $S \le$ `low_watermark` | 落本机 |
| 本机 REALITY 健康，`low_watermark` < $S$ < `high_watermark` | 对满足 $S_{\text{peer}} + \Delta \le S_{\text{local}}$ 的健康同组节点，按概率渐进溢出；否则落本机 |
| $S \ge$ `high_watermark`，或本机 REALITY 不健康 | 新连接溢出到 $S_{\text{peer}} <$ `high_watermark` 且 REALITY 健康的同组节点 |
| 没有合适的同组节点 | 如果本机 REALITY 健康，落本机；如果本机 REALITY 不健康，关闭连接，让客户端重连 |
| 本节点处于 `Draining` | 新连接溢出到健康同组节点；存量连接等待自然结束或超过排空时限 |

- 候选节点选择沿用路线图的 P2C 思路，代价中计入到对方节点的 RTT 和当前正在转发的连接数，避免所有溢出都压到同一个节点。
- 连接到同组节点内部端口失败时，可以改选另一个候选节点；但这次重选仍属于同一个“第一跳”，接收方不会再转发。重试次数建议限制为 1 次。

### 4.5 通过内部端口保证 1 跳

- 每个节点开放一个**内部接收端口**（提议 `PEER_INTERNAL_IP:9443`），只绑定在节点间内网或 overlay 地址上，并通过防火墙或安全组限制来源为同组节点。
- 内部端口收到的连接：
  - 校验来源 IP 是否在 `allow_peers` 中；
  - **直接转发到本机 Xray REALITY**，不做 SNI 判断，也不做溢出决策；
  - 因此不可能出现第二次跨节点转发。
- 可选增强：节点间转发使用 TLS 或 overlay 网络加密。REALITY 本身已加密，这里主要是为了防止内部端口被非同组来源滥用。是否需要，取决于节点间网络是否可信。
- 可选：在内部端口上附加 PROXY 协议头，把真实客户端地址传给接收节点。但这要求接收节点的 Xray 为 FluxGate 单独开一个启用 `acceptProxyProtocol` 的入站。v26.11.9 中该选项使用 `proxyproto.REQUIRE` 策略（`transport/internet/system_listener.go`），即强制要求 PROXY 头，直连流量不能共用这个入站。默认**关闭**。

### 4.6 转发行为要求

- 双向按字节转发，保持字节顺序和内容不变。
- 正确处理半关闭：一个方向读到 EOF 时，只关闭另一个方向的写端，继续转发另一个方向，直到双方都结束或超时。AI 流式响应可能在客户端发送完毕后仍持续返回数据。
- 空闲超时要足够长，避免误断长时间保持但暂时没有数据的 AI 流式连接。具体值需要结合客户端和应用的心跳行为确定。
- 可以使用 Linux `splice` 在两个 TCP 连接之间做内核态转发以降低开销。是否启用以及收益多少，需要实测。
- 节点看到的客户端源地址会变成 FluxGate 所在机器的地址（本机转发时为 `127.0.0.1`，跨节点转发时为转发节点的内部地址）。这会影响 Xray 日志和基于来源 IP 的限制。

### 4.7 排空与下线

- 节点进入 `Draining` 后：
  - 通过 Gossip 通知其他节点不要再向它转发新连接；
  - 本机 443 上新到达的 REALITY 连接溢出到健康同组节点；
  - 已经建立的 REALITY 连接继续转发，直到自然结束；
  - 超过排空时限后关闭剩余连接。路线图中的 `grace_period` 默认 15s，对长时间的 AI 流式连接可能偏短，建议为 REALITY 单独设置排空时限。
- DNS GTM 同时把该节点从统一入口中摘除，减少新客户端解析到它的机会。

### 4.8 与 DNS GTM 的关系

- **DNS GTM** 负责源头分配：把统一入口域名解析到健康、未过载的节点。它的生效受 DNS TTL 和客户端缓存影响。
- **L4 溢出** 负责实时兜底：在 DNS 尚未收敛或出现瞬时高峰时，把新连接转发到同组节点。
- 统一入口的健康判断应包含 REALITY 健康状态，否则可能把客户端导向 HTTPS 正常但 REALITY 不可用的节点。
- 统一入口域名必须仅做 DNS 解析，不能经 CDN 代理。
- 备选 CDN 线路使用独立域名，不参与统一入口的解析（见第 5 节）。

### 4.9 AI 长连接的行为

| 场景 | 行为 |
| :--- | :--- |
| 连接建立后本机负载升高 | 已建立的连接保持在原节点，不受影响 |
| 承载连接的节点上 Xray 重启或崩溃 | 该连接断开；FluxGate 在检测到本机 Xray 不可用后关闭相关连接，客户端重连后被分配到健康节点 |
| 转发节点与接收节点之间的内部连接中断 | 相关连接断开，客户端重连 |
| 客户端重连 | 由客户端自身的重连逻辑决定；FluxGate 无法在 L4 上恢复一条已断开的 REALITY 会话 |
| 流式输出期间 | 不缓冲、不合并数据，尽量保持低延迟转发（具体延迟影响未实测） |

### 4.10 指标（提议）

在 `src/metrics.rs` 中新增，命名沿用现有 `fluxgate_*` 风格：

- `fluxgate_l4_connections_total{result="reality|https|default|closed|error"}`
- `fluxgate_l4_client_hello_errors_total{reason="timeout|too_large|malformed|non_tls"}`
- `fluxgate_l4_reality_active_connections{rule="...",target="local|<peer>|inbound_peer"}`
- `fluxgate_l4_reality_decisions_total{rule="...",decision="local|spillover|failover|forced_local_internal|reject"}`
- `fluxgate_l4_reality_bytes_total{rule="...",direction="up|down"}`
- `fluxgate_l4_reality_connect_failures_total{rule="...",target="local|<peer>"}`
- `fluxgate_l4_reality_health{rule="...",check="tcp|xray_probe"}`
- `fluxgate_l4_reality_probe_duration_seconds{rule="..."}`

---

## 5. 备选组合的处理：VLESS Encryption + XHTTP + TLS + Vision

### 5.1 在节点上的位置

- 备选组合的客户端连接 CDN，SNI 是 `CDN_DOMAIN`。CDN 终止 TLS 后回源到节点。
- 回源连接到达节点 443 时，SNI 或 Host 是节点的 HTTPS 站点域名，**不属于** REALITY `serverNames`，因此被分流到现有 HTTPS 终止流程。
- 之后沿用现有路由：`/split` 与 `/split/*` 转发到 `unix:/dev/shm/xray.sock`，由 Xray 的 XHTTP 入站处理。该入站配置 VLESS Encryption 的 `decryption`，客户端配置对应的 `encryption`，并启用 `flow: xtls-rprx-vision`。
- 如果 CDN 回源使用 HTTP 明文，则需要确认 CDN 回源端口。如果回源到 80 端口，FluxGate 在启用 HTTPS 时会对带 Host 的明文请求返回 308 跳转（`src/proxy/service.rs`），需要按 CDN 的回源方式调整。这一点需要结合实际 CDN 配置确认。

### 5.2 蜂群 L7 溢出

- 路线图规划的 L7 `swarm_spillover` 和按 `/split/<session_id>` 的粘滞，适用于经 HTTPS 进入的 XHTTP 流量。
- 这部分依赖蜂群 L7 功能先实现。REALITY 的 L4 调度与它共用负载分和成员表，但转发机制不同。

### 5.3 四层不能做协议转换

- REALITY 连接是 TCP 字节流，XHTTP 是 HTTP 请求。FluxGate 在 L4 只能转发字节，**无法把一条 REALITY 连接转换成 XHTTP 请求**，也无法在节点侧把客户端从主力线路切换到备选线路。
- 因此，主力与备选之间的切换只能发生在**客户端**，或者通过**客户端所使用的域名和配置**来实现。

### 5.4 切换方式

| 方式 | 做法 | 说明 |
| :--- | :--- | :--- |
| 客户端多出站 + 负载均衡 | 客户端配置主力出站（统一入口，REALITY）和备选出站（`CDN_DOMAIN`，XHTTP），用原版 Xray 的 `burstObservatory` 与 balancer 自动选择，并可设置 `fallbackTag` 指向备选 | 需要客户端支持多出站配置。示例见 7.5 节，已通过 `xray run -test` 校验，未做连通测试。 |
| 订阅或配置下发 | 由订阅服务向客户端下发两条线路，用户或客户端手动选择 | 不依赖 FluxGate |
| DNS | 主力入口和备选入口使用**不同域名**。不建议让同一个域名在节点 IP 和 CDN 之间切换，因为 REALITY 客户端连到 CDN 会握手失败，XHTTP 客户端连到节点 REALITY 也无法工作 | DNS 不能替代客户端对不同协议的选择 |

---

## 6. 模块划分

### 6.1 现有文件（已在 `origin/main` @ `d26765c` 中核实存在）

| 文件 | 现状 | 本设计中的改动（提议） |
| :--- | :--- | :--- |
| `src/main.rs` | 创建 Pingora 服务；HTTP 监听 80；配置了 TLS 时 HTTPS 监听 `https_port`（默认 443）；注册重载、指标、Vault、ACME 后台服务 | 当配置了 L4 分流时，不再让 Pingora 服务直接监听 443，改为启动 L4 接入循环；方式 B 下让 Pingora HTTPS 监听本机内部端口 |
| `src/lib.rs` | 声明 `acme`、`cli`、`config`、`error`、`hybrid`、`metrics`、`proxy`、`telemetry`、`tls`、`vault` 模块 | 新增 `pub mod l4;`，以及蜂群实现后的 `pub mod swarm;` |
| `src/tls.rs` | `DynamicCertStore`、`DynamicTlsAccept`、`build_dynamic_tls_settings` | 方式 A 下复用 `DynamicTlsAccept` 和 `DynamicCertStore::lookup_sni`；可能需要暴露构造握手所需的接口 |
| `src/proxy/service.rs` | `FluxgateProxy`；根据 `ssl_digest` 判断 TLS，明文请求 308 跳转；写入 `X-Forwarded-For` | 原则上不改；方式 A 需要保证交给它的会话带有正确的 TLS 摘要和客户端地址 |
| `src/proxy/route.rs` | `CompiledRouter` | 不改；分流表可以参考其编译方式 |
| `src/config/ast.rs` | `GlobalConfig`（含 `http_port`、`https_port`）、`Directive` 等 | `GlobalConfig` 新增 `l4: Option<L4Config>`；新增 L4 相关结构 |
| `src/config/parser.rs` | 全局块指令：`grace_period`、`http_port`、`https_port`、`log`、`metrics`、`vault`；未知指令报 `Unrecognized global directive` | 全局块新增 `l4_split { ... }` 解析；支持 `import` 进来的 drop-in 文件 |
| `src/config/validate.rs` | 配置校验，含 `--strict-gitops` | 新增 L4 校验：SNI 冲突、端口冲突、地址格式、超时范围 |
| `src/metrics.rs` | `MetricsRegistry`，现有 `fluxgate_*` 指标 | 新增 4.10 节所列指标 |
| `src/cli.rs` | `version`、`validate`、`run`、`reload`、`doctor` | `validate` 和 `doctor` 输出 L4 配置摘要；后续可加 L4 状态查看 |
| `tests/` | `config_and_routing_test.rs`、`hybrid_proxy_test.rs` 等 | 新增 `l4_sni_split_test.rs`、`l4_reality_swarm_test.rs` |

### 6.2 新增模块（提议）

| 模块 | 职责 |
| :--- | :--- |
| `src/l4/mod.rs` | L4 子系统入口，组装监听、分流表、调度器和健康检查 |
| `src/l4/listener.rs` | 443 接入循环；内部接收端口监听；连接并发上限 |
| `src/l4/client_hello.rs` | ClientHello 预读与 SNI 解析，处理分段、跨记录、超时和长度限制 |
| `src/l4/router.rs` | 分流表：SNI 到 REALITY 规则、HTTPS 或默认策略的映射；支持 `ArcSwap` 热更新 |
| `src/l4/https_handoff.rs` | 把连接交给 HTTPS 终止：方式 A（进程内握手）或方式 B（本机回环转发） |
| `src/l4/pipe.rs` | 双向字节转发、半关闭处理、空闲超时、字节计数；可选 `splice` |
| `src/l4/reality.rs` | REALITY 调度器：本机优先、溢出决策、内部端口接收后强制本机 |
| `src/l4/health.rs` | 本机 REALITY 的 TCP 探测和原版 xray 探测（通过 socks5） |

### 6.3 复用路线图中规划的蜂群模块（目前尚未实现）

| 路线图模块 | 复用方式 |
| :--- | :--- |
| `src/swarm/mod.rs`（`SwarmManager`） | 提供本机负载分、成员表和候选节点选择 |
| `src/swarm/score.rs` | 负载分计算；提议计入 REALITY 活跃连接数 |
| `src/swarm/gossip.rs` | 成员发现与状态同步；提议新增 `local_reality_healthy` |
| `src/swarm/gtm.rs` | 统一入口 DNS 调度；健康判断纳入 REALITY 状态 |
| `src/swarm/auth.rs` | 心跳鉴权；内部端口如需额外认证可参考 |

如果蜂群模块尚未实现，L4 分流仍可以先以**单节点模式**工作：REALITY 连接全部落本机。

### 6.4 依赖

- 当前 `Cargo.toml` 中没有直接依赖 tokio 以外的 L4 转发库。双向转发可以使用 `tokio::io::copy_bidirectional`，但它对半关闭的处理是否满足 4.6 节要求，需要验证；必要时自行实现两个方向的复制。
- socks5 探测可以自行实现最小客户端，或引入轻量依赖。

---

## 7. 配置语法（提议）

> 本节中的 FluxGate 配置语法**全部是提议**，当前版本会把 `l4_split` 当作未知全局指令拒绝。Xray 配置片段使用原版 v26.11.9 语法。

### 7.1 主配置 `/etc/fluxgate/Fluxgatefile`

```caddy
{
    grace_period 15s
    metrics 127.0.0.1:9102
}

import /etc/fluxgate/conf.d/*.conf
```

### 7.2 提议的 drop-in：`/etc/fluxgate/conf.d/L4-SNI-Split-REALITY.conf`

```caddy
# 提议语法，尚未实现
{
    l4_split {
        listen              :443
        hello_timeout       3s          # 等待完整 ClientHello 的上限
        max_client_hello    16KiB       # 预读上限
        https_handoff       loopback    # loopback（方式 B）| in_process（方式 A）
        https_loopback      127.0.0.1:8444
        default             https       # https | reality <规则名> | close
        non_tls             close       # close | https
        max_connections     20000       # 提议的保护上限，需按机器规格调整

        sni_passthrough reality_main {
            server_names    TARGET_DOMAIN

            local           127.0.0.1:8443
            connect_timeout 2s
            idle_timeout    1h          # 需结合 AI 流式连接的心跳行为确定

            health {
                tcp             interval 10s timeout 3s
                xray_probe      socks5 127.0.0.1:10999 url https://PROBE_HOST/generate_204 interval 30s timeout 5s
                fail_threshold  3
            }

            # 接收同组节点转发来的 REALITY 连接，只落本机
            swarm_ingress {
                listen          PEER_INTERNAL_IP:9443
                allow_peers     PEER_02_INTERNAL_IP PEER_03_INTERNAL_IP
                proxy_protocol  off
            }

            # 本机过载或故障时，把新连接转发到同组节点的内部端口
            swarm_spillover {
                enabled         true
                peer_port       9443
                retry_other_peer 1
            }
        }
    }
}
```

说明：
- `swarm_spillover` 依赖蜂群配置 `swarm { ... }`（路线图规划）提供成员表和负载分。未配置 `swarm` 时，REALITY 连接全部落本机。
- 节点间地址建议使用内网或 overlay 地址（例如 XConnect overlay 中的地址），不要暴露在公网。

### 7.3 蜂群配置

沿用路线图中的 `/etc/fluxgate/conf.d/Swarm-Grouping-Mode.conf`，本文不改变其语法。REALITY 调度复用其中的 `low_watermark`、`high_watermark`、`hysteresis` 等参数。

### 7.4 节点上的原版 Xray v26.11.9 配置

**节点 Xray 服务端**（`design-configs/node-xray-server.json`，`xray run -test` 结果：`Configuration OK.`，同时输出警告 `REALITY: Listening on non-443 ports will increase the likelihood of your server's IP being blocked by the GFW`）

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    {
      "tag": "reality-vision-local",
      "listen": "127.0.0.1",
      "port": 8443,
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "00000000-0000-4000-8000-000000000001", "flow": "xtls-rprx-vision" },
          { "id": "00000000-0000-4000-8000-0000000000f0", "flow": "xtls-rprx-vision", "email": "fluxgate-probe" }
        ],
        "decryption": "none"
      },
      "streamSettings": {
        "network": "raw",
        "security": "reality",
        "realitySettings": {
          "target": "TARGET_DOMAIN:443",
          "serverNames": ["TARGET_DOMAIN"],
          "privateKey": "SERVER_REALITY_PRIVATE_KEY",
          "shortIds": ["0123456789abcdef"]
        }
      }
    },
    {
      "tag": "xhttp-enc-vision-uds",
      "listen": "/dev/shm/xray.sock,0666",
      "protocol": "vless",
      "settings": {
        "clients": [
          { "id": "00000000-0000-4000-8000-000000000001", "flow": "xtls-rprx-vision" }
        ],
        "decryption": "mlkem768x25519plus.native.600s.SERVER_DECRYPTION_KEY"
      },
      "streamSettings": {
        "network": "xhttp",
        "xhttpSettings": { "path": "/split", "mode": "auto" },
        "security": "none"
      }
    }
  ],
  "outbounds": [{ "protocol": "freedom" }]
}
```

说明：
- 测试时使用的是演示密钥；正式部署时用 `xray x25519` 和 `xray vlessenc` 重新生成。
- REALITY 入站也可以监听 Unix socket（例如 `/dev/shm/xray-reality.sock,0660`），配置校验同样通过，并输出同一条非 443 端口警告。
- 上面的警告是 Xray 针对自身监听端口发出的。公网 443 由 FluxGate 监听，这条警告在本架构下是否仍有实际意义，**没有验证**。
- XHTTP 入站的 `path` 与 FluxGate 站点配置中的 `/split` 路由对应。

**原版 xray 探测客户端**（`design-configs/probe-xray-client.json`，`xray run -test`：`Configuration OK.`）

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [{ "listen": "127.0.0.1", "port": 10999, "protocol": "socks" }],
  "outbounds": [
    {
      "protocol": "vless",
      "settings": {
        "address": "127.0.0.1",
        "port": 8443,
        "id": "00000000-0000-4000-8000-0000000000f0",
        "encryption": "none",
        "flow": "xtls-rprx-vision"
      },
      "streamSettings": {
        "network": "raw",
        "security": "reality",
        "realitySettings": {
          "serverName": "TARGET_DOMAIN",
          "fingerprint": "chrome",
          "password": "CLIENT_REALITY_PUBLIC_KEY",
          "shortId": "0123456789abcdef"
        }
      }
    }
  ]
}
```

### 7.5 客户端配置（原版 Xray v26.11.9）

**主力客户端，连接蜂群统一入口**（`design-configs/client-primary-swarm-entry.json`，`xray run -test`：`Configuration OK.`）

```json
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    { "listen": "127.0.0.1", "port": 10808, "protocol": "socks", "settings": { "udp": true } }
  ],
  "outbounds": [
    {
      "protocol": "vless",
      "settings": {
        "address": "jp-xconnect-plus.svc.plus",
        "port": 443,
        "id": "USER_UUID",
        "encryption": "none",
        "flow": "xtls-rprx-vision"
      },
      "streamSettings": {
        "network": "raw",
        "security": "reality",
        "realitySettings": {
          "serverName": "TARGET_DOMAIN",
          "fingerprint": "chrome",
          "password": "CLIENT_REALITY_PUBLIC_KEY",
          "shortId": "0123456789abcdef"
        }
      }
    }
  ]
}
```

**主力 + 备选自动切换（可选）**（`design-configs/client-primary-plus-cdn-backup-balancer.json`，`xray run -test`：`Configuration OK.`）

结构如下，完整文件见同目录：
- 出站 `swarm-reality`：VLESS + RAW + REALITY + Vision，地址为统一入口 `jp-xconnect-plus.svc.plus`。
- 出站 `cdn-xhttp-backup`：VLESS Encryption + XHTTP + TLS + Vision，地址为 `CDN_DOMAIN`，`path` 为 `/split`。
- `burstObservatory` 探测这两个出站。
- balancer `ai-pool` 使用 `leastLoad`，`fallbackTag` 为 `cdn-xhttp-backup`。

### 7.6 DNS 记录（示例）

| 名称 | 类型 | 值 | 说明 |
| :--- | :--- | :--- | :--- |
| `jp-xconnect-plus.svc.plus` | A / AAAA | 各健康节点公网 IP | 主力统一入口，仅 DNS 解析，不经 CDN 代理；由 GTM 按健康状态增删 |
| `jp-xconnect-plus-01.svc.plus` 等 | A / AAAA | 对应节点公网 IP | 单节点域名，保持不变 |
| `_fluxgate-swarm._tcp.jp-plus.svc.plus` | SRV 或 A | 节点地址 | 蜂群发现记录（路线图规划） |
| `CDN_DOMAIN` | CNAME 或 A | CDN | 备选线路入口，经 CDN 代理 |

---

## 8. 实现顺序

| 阶段 | 内容 | 验收标准 |
| :--- | :--- | :--- |
| **P0：准备** | 确认部署形态（边缘节点直接持有 443）；确定 HTTPS 交接方式（A 或 B）；确定 `default` 策略 | 形成决策记录 |
| **P1：ClientHello 解析** | `src/l4/client_hello.rs` | 单元测试覆盖：完整 ClientHello、TCP 分段、跨 TLS 记录、无 SNI、非 TLS、超长、截断、非法长度、大小写和末尾点；所有异常输入都不 panic |
| **P2：单节点 443 分流** | L4 接入循环、分流表、HTTPS 交接、转发 | 使用原版 Xray v26.11.9：主力客户端经 443 连接成功；现有 HTTPS 站点、HTTP/2、HTTP/1.1、`/split` XHTTP 行为与分流前一致；80 端口跳转不变；未知 SNI 和无 SNI 按 `default` 处理；reload 更新分流表不影响已有连接 |
| **P3：本机 REALITY 健康检查** | TCP 探测、原版 xray 探测进程 | 停止本机 Xray 后，在设定周期内标记为不健康；修改探测用户或密钥后，xray 探测能发现失败，而 TCP 探测仍成功；恢复后自动恢复健康 |
| **P4：内部端口与 1 跳转发** | `swarm_ingress`、来源白名单、强制本机 | 两个节点之间：从节点 01 转发到节点 02 的连接只落在节点 02 本机；非白名单来源被拒绝；不存在二次转发 |
| **P5：蜂群调度** | 接入蜂群负载分和成员表，实现溢出决策、排空 | 依赖蜂群模块实现。模拟本机过载或 REALITY 不健康时，新连接溢出到健康节点；已建立的连接不迁移；所有节点都不可用时行为符合 4.4 节 |
| **P6：DNS GTM 协同与可观测性** | REALITY 健康纳入 GTM；新增指标；CLI 状态输出 | 节点 REALITY 不健康时从统一入口摘除；指标正确反映决策和连接数 |
| **P7：灰度与实测** | 在测试节点上灰度启用 | 在真实网络中对比启用前后的主力线路连通性、首字延迟、流式稳定性和吞吐；记录 CPU 和内存变化。**目前没有任何实测数据** |

**兼容性回归重点**
- 未配置 `l4_split` 时，行为与当前版本完全一致。
- ACME 证书续期和动态证书选择在交接后仍然有效。
- `hybrid_proxy` 等现有功能不受影响。

---

## 9. 风险、待决问题与未验证事项

### 9.1 风险

1. **HTTPS 交接实现难度**：Pingora 0.9.1 的 `TlsSettings::build()` 和 `Acceptor` 为 `pub(crate)`，进程内终止需要自行构造握手并接入 HTTP 会话；回环转发则会改变上游看到的客户端地址。
2. **单点与多一跳**：跨节点转发时，转发节点故障会断开它转发的连接；溢出连接比本机路径多经过一个节点。
3. **来源地址变化**：节点看到的客户端地址变为本机或转发节点地址。
4. **探测流量**：原版 xray 探测会使用真实 REALITY 认证，需要控制频率，避免占用过多资源。
5. **默认策略改变探测表现**：未知 SNI 的连接进入 HTTPS 还是 REALITY，会影响外部看到的 443 行为。
6. **Xray 非 443 端口警告**：REALITY 入站监听 8443 或 Unix socket 时，Xray 会输出端口警告，实际影响未验证。
7. **节点间网络**：内部端口如果暴露在公网或不可信网络，可能被滥用，需要限制来源。

### 9.2 需要用户决定的问题

1. HTTPS 交接先采用方式 B（回环转发）还是直接实现方式 A（进程内终止）？
2. 未知 SNI 或无 SNI 的连接，默认交给 HTTPS 还是 REALITY？
3. 节点间内部端口使用什么网络（内网、XConnect overlay 或其他），是否需要额外加密？
4. 是否需要通过 PROXY 协议向节点传递真实客户端地址？
5. REALITY 入站使用 `127.0.0.1:8443` 还是 Unix socket？
6. REALITY 调度是否要等蜂群模块实现后再做，还是先实现单节点 443 分流？
7. 备选线路的 CDN 回源方式（HTTPS 还是 HTTP，回源端口）是什么？

### 9.3 未验证事项

- 本文所有 FluxGate 扩展均未实现，没有编译或运行验证。
- Pingora 进程内 TLS 交接、HTTP/2 会话接入和 `ssl_digest` 设置未验证。
- 没有进行吞吐、延迟、CPU 或内存测试。
- 原版 xray 探测配置只通过了 `xray run -test`，没有实际运行。
- 客户端主力 + 备选 balancer 配置只通过了 `xray run -test`，没有连通测试。
- 蜂群模式本身尚未实现，本文对它的引用基于路线图文档。

---

## 10. 参考资料

**FluxGate 仓库（`origin/main` @ `d26765c`）**
- `docs/roadmap-v0.3.0.md`：蜂群分组模式规划，包括本机优先、1 跳溢出、Gossip、DNS GTM、负载分、`swarm {}` 配置和模块映射。
- `src/main.rs`：监听启动、重载服务。
- `src/tls.rs`：`DynamicCertStore`、`DynamicTlsAccept`。
- `src/proxy/service.rs`：TLS 判断与 308 跳转、`X-Forwarded-For`。
- `src/config/ast.rs`、`src/config/parser.rs`、`src/config/validate.rs`：配置结构与解析，未知指令报错。
- `src/metrics.rs`：现有指标。
- `examples/conf.d/jp-xconnect.conf`：`/split` XHTTP 转发到 `unix//dev/shm/xray.sock`。
- `charts/fluxgate/Chart.yaml`：Chart `0.3.1`，`appVersion` `0.3.0`。
- `CHANGELOG.md`：Chart 与应用版本独立维护的说明。

**Pingora 0.9.1 源码（`/tmp/pg`）**
- `pingora-proxy-0.9.1/src/lib.rs`：`http_proxy()` 关于自定义接入循环和 SNI 分流的说明。
- `pingora-core-0.9.1/src/protocols/tls/boringssl_openssl/server.rs`：`handshake_with_callback`。
- `pingora-core-0.9.1/src/listeners/tls/boringssl_openssl/mod.rs`：`TlsSettings`、`pub(crate)` 的 `build()` 与 `Acceptor`。

**Xray-core v26.11.9（`676eaf6`）**
- `proxy/vless/inbound/inbound.go`：Vision Splice 条件。
- `proxy/proxy.go`：`IsRAWTransportWithoutSecurity`。
- `infra/conf/vless.go`：`fallbacks` 与 `decryption` 不能同时使用。
- `transport/internet/system_listener.go`：`acceptProxyProtocol` 使用 `REQUIRE` 策略。

**本目录相关文件**
- `design-configs/`：本文中的 Xray 配置片段。
- `/workspace/xray-configs/`：此前整理的两套组合示例配置。
- `xray-client-balancer-optional.json`：此前整理的客户端负载均衡示例。

---

## 后续进展（2026-12-12）

> 本节为归档时补充，记录设计稿之后的实现与探测情况。未经验证的内容均已标明。

### 实现：单节点 443 SNI 分流（PR #19，未合并）

- 特性分支 PR：[ai-workspace-xstream/fluxgate#19](https://github.com/ai-workspace-xstream/fluxgate/pull/19)，分支 `feat/l4-sni-passthrough-443`，基于 `main` @ `d26765c`，目标版本 0.2.2（分支上 `Cargo.toml` 的 `version` 为 `0.2.2`）。
- **状态（2026-12-12 10:43（UTC+8）用 gh 核对）**：PR 处于 OPEN，未合并，无评审结论，`mergeable` 为 MERGEABLE。
- **CI（同一时间核对）**：`Build & Test (linux-amd64)` 通过，`Build & Test (linux-arm64)` 通过，`Helm Chart & Docker Image` 通过；`Publish Multi-Arch GitHub Release` 跳过（仅在发布时运行）。
- **范围**：实现了设计第 8 节的 P1（ClientHello 解析）和 P2（单节点 443 分流）。FluxGate 接管公网 443，读取 ClientHello 中的 SNI：属于 REALITY `serverNames` 的连接原样透传到本机 Xray；其他 SNI 交给现有 HTTPS 处理。未配置 `l4_split` 时行为与 `main` 一致。
- **HTTPS 交接**：采用**方式 B（本机回环转发）**，即设计 3.4 节的备选方案。因此上游看到的客户端地址为 `127.0.0.1`。方式 A（进程内终止 TLS）未实现，配置 `https_handoff in_process` 会被校验拒绝。
- **未实现**：蜂群调度（溢出决策、排空）、节点间内部接收端口、REALITY 健康检查、DNS GTM 协同。按 PR 说明，`health` 与 `swarm_*` 配置可以解析但尚未生效。
- **测试**：本地 `cargo clippy` 与 `cargo test` 通过。本机使用原版 Xray v26.11.9 做了端到端验证：普通 HTTPS 的 SNI 经分流后得到 HTTP/2 响应；REALITY 的 SNI 经透传后，通过 socks 成功访问外部地址。**`/split` 的 XHTTP 路径没有单独做端到端测试。**
- 以上实现与测试均在本地和 CI 中完成，**没有部署到真实节点验证**。

### 现网探测：jp-xconnect-05:443（外部探测）

| 探测 | 结果 |
| --- | --- |
| SNI `jp-xconnect-05.svc.plus` | TLS 1.3，Let's Encrypt 证书，ALPN h2；`/` 返回 200「XConnect Edge Agent」；`/split` 返回 400，响应带 `x-padding` 头 |
| SNI `www.microsoft.com`、`www.apple.com` 或不存在的域名 | 返回 TLS alert 40，没有返回证书 |

- **推断（未经主机内部确认）**：`jp-xconnect-05` 的公网 443 目前由 HTTPS 终止处理，外部探测中没有观察到 REALITY 透传。
- 服务器内部核查未能进行：SSH 连接在收到 SSH 横幅之前就被断开，未能登录主机查看监听进程与配置。

---

## JP05 三条线路对比测试（2026-12-12）

本节记录晚于上述 10:43 状态的测试快照。JP05 的 Fluxgate v0.2.2 与 Xray proxy 分别运行，三条线路共用公网 443。前述 PR 状态与外部探测属于当时的历史记录，不代表本次测试时的现状。

在 macOS Apple Silicon 上使用 Xray-core 26.11.9，绑定 Wi-Fi `en0`，向 `speed.cloudflare.com` 发起 HTTP/1.1 请求。每条线路依次测量三次 1 KiB 响应首字节、三次 5,000,000 字节下载和三次 1,000,000 字节上传。下表取三次中位数，吞吐量按整个请求耗时计算。

| 指标 | 标准 XHTTP + TLS | RAW + REALITY + Vision | 加密 XHTTP + TLS + Vision |
| --- | ---: | ---: | ---: |
| 首字节延迟 | 505 ms | 415 ms | 505 ms |
| 下载吞吐 | 14.85 Mbps | 18.20 Mbps | 25.99 Mbps |
| 上传吞吐 | 8.87 Mbps | 5.80 Mbps | 10.25 Mbps |
| 下载峰值 | 27.11 Mbps | 20.89 Mbps | 29.36 Mbps |
| 请求成功 | 9/9 | 9/9 | 9/9 |

此数据仅反映该工作站与当时网络条件下的少量短请求，不能证明长期性能排序。首字节时间包含连接建立、TLS 和服务端响应，不是 ICMP 往返时延或 AI 首 Token 时间。真实 AI 流式请求、长时间 SSE 断流情况尚未验证。

### 现有 VPN 下的失败现象

默认路由经现有 XConnect 的 `utun6` 时，标准 XHTTP 成功，REALITY 收到真实证书并校验失败，加密 XHTTP 的 `/split` 请求出现 EOF。固定 JP05 IP 后，使用加密 XHTTP SNI 的 TLS 握手在 `utun6` 失败，而绑定 `en0` 成功。REALITY 与加密 XHTTP 绑定 `en0` 后均可连接。

本机对 `jp-xconnect-05-encrypted.svc.plus` 的 DNS 查询当时无结果。隧道识别 SNI 后改写目标地址或中间链路干扰均为待验证假设，现有证据尚不足以确定请求最终到达位置或根因。

### APP 兼容性与验收边界

本地 XConnect APP 修复提交 `a647ed6` 调整 macOS PacketTunnel 对 Vision 的处理，并让本地 SOCKS/HTTP 入站使用 `routeOnly`。三份导入配置经处理后，由绑定 `en0` 的独立 Xray 进行追加测试，每条线路五次均成功。此前 REALITY 有一次超时。该结果不能替代新版 APP 安装后的系统 VPN 验收，嵌套 VPN 的实际转发行为仍需核对。

三种线路可分别用于兼容、低延迟和备用场景，实际选择应结合真实 AI 首 Token、吞吐和长时间流式稳定性测试。测试未包含凭据，报告不记录可导入的连接链接。
