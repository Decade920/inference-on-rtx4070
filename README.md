# inference-on-rtx4070 · 单节点 GPU 推理平台与 GitOps 实践

<p>
  <img src="https://img.shields.io/badge/Kubernetes-v1.36-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/ArgoCD-v3.6-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="ArgoCD">
  <img src="https://img.shields.io/badge/Prometheus-v3-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-13-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/vLLM-v0.33-FF6F00?style=for-the-badge" alt="vLLM">
  <img src="https://img.shields.io/badge/RTX%204070-8GB-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="RTX 4070">
  <img src="https://img.shields.io/badge/release-v1.0-2496ED?style=for-the-badge" alt="Release">
</p>

> **👨‍💻 彭治皓** | 7 年运维经验 | 专注云原生与 AI Infra | **求职意向：AI Infra / 云原生平台工程师**
>
> 在一台 RTX 4070 Laptop（8 GB 显存）上从零搭建的 GPU 推理平台，完整覆盖 GPU 进调度池、模型分发、vLLM 服务化、GitOps 接管到全链路可观测。仓库包含 8 个自维护 Helm Chart、10 个 ArgoCD Application、6 个 SealedSecret，以及一份并发-成本的实测基线。
>
> 项目以"单节点能验证什么"为边界，重点在**机制可解释、变更可追溯、成本可量化**。

源码仓库：<https://github.com/Decade920/inference-on-rtx4070>

---

## 🌟 核心亮点

- **GPU 全链路打通与排障**：
  - 把 GPU 进池拆成**四层**：驱动 → device-plugin 上报 → 调度器分配 → 运行时注入 `/dev/nvidia*`。
  - 前三层失败会在 K8s 层报错（`Pending` / `Insufficient nvidia.com/gpu` / 创建被拒），**第四层失败时 Pod 全绿、`allocatable` 正常、容器里却找不到卡**。
  - 用"`NVIDIA_VISIBLE_DEVICES` 有值但 `/dev/nvidia*` 为空"的对照实验把四层彻底分开，问题定位到 `runtimeClassName` 缺失而非资源不足。
- **显存与并发的定量调优**：
  - 按模型参数反推每 token KV 大小（GQA 只有 2 个 KV 头 → 28 KiB/token），算出 8 GB 卡的真实并发上限。
  - 实测 `util` 边界：0.90 时启动失败（需 7373 MiB，只有 7035 可用），0.80 才是稳定工作点。
  - `max-num-seqs` 从 14 调到 105：**吞吐 933 → 约 4150 tok/s**，原来只用了 12% 的 KV 容量。
- **推理成本量化**：
  - 三轮并发扫描（1 → 114 路），功耗与 `num_requests_waiting` / `num_preemptions_total` 同步采样。
  - 单位成本从 **0.0109 降到 0.0031 元/百万 token**（108 并发），功耗仅从 68 W 涨到 85 W（TGP 115 W 的 74%）。
  - 推导出吞吐预测公式 `N×BW/(W + N×L×kv)`，六个实测点误差均 <5%，可直接用于换卡后的容量规划。
- **配置漂移治理**：
  - 定位 Harbor chart 内 **6 个随机源**（`randAlphaNum` / `genSelfSignedCert` / `htpasswd` 函数），逐个固定为确定值。
  - 判据：连续两次 `hard refresh`，所有 Secret 与 ConfigMap 的 SHA256 指纹完全不变。
- **密钥与制品可信**：
  - 6 个 Secret 全部经 Sealed Secrets 加密后入 Git，私钥离线备份；删掉 SealedSecret，**10 秒内连 Secret 一起重建**。
  - Harbor 开启 tag 不可变策略（覆盖已发布 tag 被 412 拒绝），values 中同时写 `tag@digest` 做双重保证。
  - 版本追溯链可逐环验证：Pod imageID → Harbor digest → OCI label → Git commit。
- **全链路可观测**：
  - 四层指标来源分离（node-exporter / kube-state-metrics / cAdvisor / DCGM），看指标前缀即可判断来源。
  - 125 条内置告警规则 + 10 条自有规则，按 severity 分级路由；用 Watchdog 心跳 + 外部元监控回答"告警系统自己还活着吗"。

---

## 项目结构

```text
.
├── argocd/
│   ├── bootstrap/root.yaml          # app-of-apps 入口（prune + selfHeal）
│   └── apps/                        # 10 个 Application
│       ├── argocd/                  # ArgoCD 自管
│       ├── kube-system/             # sealed-secrets · nvidia-device-plugin
│       ├── default/                 # vllm 服务 · secrets-manager
│       ├── harbor/  gitea/
│       ├── monitoring/              # dcgm · kube-prometheus-stack
│       └── librechat/               # 对话入口
├── helm/                            # 8 个自维护 Chart
│   ├── vllm/                        # 参数化：util / maxNumSeqs / maxModelLen
│   ├── dcgm/                        # GPU 指标采集
│   ├── nvidia-device-plugin/        # GPU 资源上报
│   ├── prometheus/                  # kube-prometheus-stack + 10 条自有规则
│   ├── harbor/  gitea/  argocd/
│   └── librechat/                   # 官方 OCI chart + 本地 values
├── secrets/                         # 6 个 SealedSecret（密文可直接入 Git）
└── docs/
    └── perf-cost-baseline.md        # 并发-成本基线完整推导
```

---

## 核心组件

### GPU 调度与推理服务

| 组件                   | 部署方式                        | 职责                                                    |
| :------------------- | :-------------------------- | :---------------------------------------------------- |
| NVIDIA 驱动            | 宿主机（Bazzite nvidia-open 镜像） | 提供 NVML 与内核模块                                         |
| nvidia-device-plugin | Helm Chart，DaemonSet        | 向 kubelet 上报 `nvidia.com/gpu`，可配 time-slicing         |
| dcgm-exporter        | Helm Chart，DaemonSet        | 直采显存 / 温度 / 功耗 / Xid 指标                               |
| vLLM 0.33            | 自维护 Chart，Deployment        | PagedAttention + Continuous Batching，暴露 OpenAI 兼容 API |
| 模型分发                 | ImageVolume                 | 权重从 OCI 镜像直接挂进 Pod，跳过 PVC 与 initContainer             |

vLLM 通过参数化 values 管理：`gpu-memory-utilization`（0.80）、`max-model-len`（8192）、`max-num-seqs`（105）。  
显存账本：

```
8 GiB × 0.80                   = 6.40 GiB 可用
 - 模型权重 2.98 GiB
 - 峰值激活 / 驱动 / 框架开销    = 3.47 GiB
----------------------------------------
KV cache 池                     = 2.93 GiB ≈ 87,936 tokens
```

### 可观测与告警

四层指标来源，各自职责不同：

```text
node_*       →  node-exporter        宿主机 /proc、/sys
kube_*       →  kube-state-metrics   API 对象状态（不测物理量）
container_*  →  cAdvisor             cgroup
DCGM_*       →  dcgm-exporter        NVML
vllm:*       →  vLLM 自身            /metrics
```

告警采用四层验收：`Git 提交 → ArgoCD Synced → operator 接受配置 → Alertmanager 生效`。  
**前两层"看起来成功"不代表配置真的生效**——operator 的失败只写日志和 status，这是排查中最容易走偏的地方。

---

## 实测基线

| 指标      | 数值                  | 测量方式                              |
| :------ | :------------------ | :-------------------------------- |
| 显存带宽    | 220.5 GB/s          | torch 大 tensor copy（理论 256 的 86%） |
| fp16 算力 | 39.2 TFLOPS         | torch 4096³ matmul                |
| 机器平衡点   | 178 FLOP/byte       | 带宽 ÷ 算力，决定 compute-bound 拐点       |
| 单请求吞吐   | 72.7 tok/s          | `ignore_eos` 固定 800 token         |
| 峰值吞吐    | 4176 tok/s @ 108 并发 | 同上，8 并发实测 551.8                   |
| 单位成本    | 0.0031 元 / 百万 token | 功耗采样 ÷ 吞吐 × 电价                    |
| 模型加载    | 6.36 s / 3 GB 权重    | ImageVolume 挂载，局域网 85.8 MB/s      |

**并发-成本曲线**

| 并发         |    1    |    14   |    64   |   **108**  |   114   |
| :--------- | :-----: | :-----: | :-----: | :--------: | :-----: |
| 吞吐 (tok/s) |   72.7  |  933.6  |  3206.1 | **4176.4** |  4083.6 |
| 功耗         |  68.2 W |  66.9 W |  78.3 W |   85.5 W   |  86.7 W |
| 元/百万 token |  0.1433 |  0.0109 |  0.0037 | **0.0031** |  0.0032 |
| 单路延迟       | 10.99 s | 11.98 s | 15.93 s |   20.33 s  | 21.39 s |

吞吐不线性的原因是 **KV cache 读取也占显存带宽，且随 batch 线性增长**（108 路时 KV 占带宽 44%）。

> 完整推导、三个上限（算力 / 带宽饱和 / KV 容量）的区分、换到 A100 后瓶颈如何"换边"：  
> [docs/perf-cost-baseline.md](docs/perf-cost-baseline.md)

---

## GitOps 流程

`argocd/bootstrap/root.yaml` 是唯一入口，指向 `argocd/apps/`（`recurse: true`），逐层拉起 10 个 Application。

| 能力    | 做法                             | 判据                               |
| :---- | :----------------------------- | :------------------------------- |
| 全量接管  | app-of-apps，`prune + selfHeal` | 删掉 Deployment，5 秒内自愈             |
| 密钥管理  | 6 个 SealedSecret 入 Git         | 删掉 SealedSecret，10 秒内连 Secret 重建 |
| 制品可信  | Harbor tag 不可变 + `tag@digest`  | 覆盖已发布 tag 被 412 拒绝               |
| 配置一致性 | 所有随机值显式固定                      | 两次 hard refresh 后指纹不变            |

> `root` 应用开了 `prune + selfHeal` 且管着 child Application 对象本身，因此**不要在集群侧直接 patch child 的 syncPolicy**——会被秒级拉回。所有实验都通过改 Git 或使用 ArgoCD 视野外的资源完成。

---

## 配置与注意事项

- 部署前需按实际环境调整各 Chart 的 `values.yaml`：镜像地址与 tag、`storageClass`、NodePort 端口、资源 `requests/limits`。
- 仓库中的镜像地址指向内网 Harbor（`192.168.31.208:30002`），迁移到其他环境时需一并修改，并确认 Harbor 已开启 tag 不可变策略。
- `secrets/` 下的 SealedSecret **与当前集群的密钥对绑定**。换集群必须重新加密，否则无法解密；对应的私钥需离线备份，丢失则所有密文永久不可解。
- `gpu-memory-utilization` 不宜超过 0.85：vLLM 启动时即预分配全部显存，超出物理可用量会直接启动失败（不是运行时 OOM）。
- `max-num-seqs` 应小于等于 `KV 池 ÷ 平均请求长度`。超过后会进入 preemption（抢占），轻微抢占（3 次内）影响可忽略，大量抢占会导致长请求 P99 明显抖动。
- 单节点部署无高可用：节点故障即全业务中断；也无法验证跨节点调度、多卡张量并行与 NVLink 通信。
- 移动版 GPU 的带宽与功耗墙与服务器卡差异很大，本仓库的绝对数值不可直接外推，**但公式与判据可复用**。

---

## 📫 联系我

- **姓名**：彭治皓
- **邮箱**：<424221714@qq.com>
- **GitHub**：[github.com/Decade920](https://github.com/Decade920)

> 另一套 K8s 微服务与 CI/CD 实践：[github.com/Decade920/myapp](https://github.com/Decade920/myapp)

