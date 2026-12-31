<h2>Hi, I'm Ezgi Taştan <img src="https://raw.githubusercontent.com/ABSphreak/ABSphreak/master/gifs/Hi.gif" height="25px"></h2>

I am an AI Infrastructure Engineer, working on rack-scale GPU fleet reliability and Kubernetes-based AI model serving.

I write at **[ezgitastan.systems](https://ezgitastan.systems/)**

## Skills

**GPU & AI infrastructure**
GB300 NVL72 · B300 / B200 · H200 / H100 · NVLink / NVSwitch · InfiniBand · NVIDIA GPU Operator · MIG slicing · NFD · DCGM · NCCL · vLLM · CUDA · Redfish / IPMI

**Orchestration & platform**
Kubernetes · OpenShift (ROSA) · Helm · Kustomize · ArgoCD · Slurm

**Observability & reliability**
Prometheus · VictoriaMetrics · Grafana · eBPF / bpftime · Datadog · Sentry · Langfuse · K6 · PagerDuty

**Cloud, IaC & automation**
AWS · GCP · Terraform · Terragrunt · SaltStack · Packer · Vagrant · Python · Go · Bash

**Datacenter & storage**
Ceph · MAAS · NetBox · libvirt / KVM

## What I'm working on

- Performance-regression detection for GPU fleets
- NVLink and NVSwitch fault isolation
- eBPF for GPU observability
- Automated GPU node remediation over BMC and Redfish (NVSentinel, bmclib)

## Merged upstream

- **[bpftime: GB300 and CUDA 13 support](https://github.com/eunomia-bpf/bpftime/pull/647)** — NVIDIA GB300 (`sm_103`) and CUDA 13 support, plus a config rename across 36 files of the userspace eBPF runtime
- [OpenTelemetry OBI](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/3814) — fixed per-thread CUDA launch tracing; an H200 test went from detecting 0 of 3,010 launches to all 3,010, while normal builds remained unchanged
- [NVIDIA/NVSentinel](https://github.com/NVIDIA/NVSentinel/pull/2717) — Verda Cloud provider for the janitor, so NVSentinel can restart the VM of a faulty GPU node and wait for a new boot
- [dsx-ai-factory/nv-redfish](https://github.com/dsx-ai-factory/nv-redfish/pull/354) — Compal HGX B300 quirk for NVIDIA's Rust Redfish crate: skip `$expand`, because this BMC drops the required `Name` on 71 of 75 chassis
- [bmc-toolbox/bmclib](https://github.com/bmc-toolbox/bmclib/pull/480) — Compal provider for NVIDIA HGX B300 BMCs: power state, power set and boot device, picking the right Redfish system when the BMC lists the host and the HGX baseboard separately; plus Compal vendor recognition in [bmc-toolbox/common](https://github.com/bmc-toolbox/common/pull/29)
- [stmcginnis/gofish](https://github.com/stmcginnis/gofish/pull/584) — exposes the BIOS attribute apply times the BMC reports, without added defaults
- [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi/pull/19496) — Verda Inference as a built-in model provider in the coding agent's catalog
- [MiniMax-AI/awesome-minimax-h3-integration](https://github.com/MiniMax-AI/awesome-minimax-h3-integration/pull/12) — GB300 benchmarking and observability resource for SGLang serving, eBPF/PMU profiling, energy, and Nsight comparison
- [vllm-project/production-stack](https://github.com/vllm-project/production-stack/pulls?q=author%3AEzgiTastan) — least-privilege RBAC for Kubernetes secrets
- [kubernetes-sigs/gateway-api-inference-extension](https://github.com/kubernetes-sigs/gateway-api-inference-extension/pulls?q=author%3AEzgiTastan) — release-process fix
- [dstackai/gpuhunt](https://github.com/dstackai/gpuhunt/pulls?q=author%3AEzgiTastan) — Azure H100 NVL + H200 support
- [aws-actions/amazon-ecs-deploy-task-definition](https://github.com/aws-actions/amazon-ecs-deploy-task-definition/pulls?q=author%3AEzgiTastan) — bounded exponential backoff in deployment waiters
- Also [agentgateway](https://github.com/agentgateway/agentgateway/pulls?q=author%3AEzgiTastan), [llm-d](https://github.com/llm-d/llm-d/pulls?q=author%3AEzgiTastan), [bifrost](https://github.com/maximhq/bifrost/pulls?q=author%3AEzgiTastan), [ratty](https://github.com/orhun/ratty/pulls?q=author%3AEzgiTastan), [rustypaste](https://github.com/orhun/rustypaste/pulls?q=author%3AEzgiTastan) → [see all merged PRs](https://github.com/search?q=author%3AEzgiTastan+is%3Apr+is%3Amerged&type=pullrequests)

## Writing

- [**Profiling MiniMax-H3 on GB300 with SGLang and eBPF**](https://ezgitastan.systems/blog/minimax-h3-sglang-gb300-ebpf/) — end-to-end stage timing, Ulysses scaling, concurrency, Grace–GPU fabric traffic, and energy measurements, with a [reproducible benchmark repository](https://github.com/EzgiTastan/minimax-h3-gb300-ebpf)
- [**Profiling Voice AI on H100 with eBPF**](https://ezgitastan.systems/blog/gpu-observability-ebpf) — traced STT and TTS containers with bpftime: the GPU sat at 0% while the CPU ran 169K malloc/s
- [**Optimizing LLM Inference with Kubernetes and vLLM**](https://medium.com/@ezgitastan/optimizing-llm-inference-with-kubernetes-and-vllm-919ce4cd4491)
