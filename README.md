# nsenter — 进入 Kubernetes Pod 网络命名空间

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

在 Kubernetes 节点上通过 `crictl` 找到 Pod 的容器和宿主机 PID，再用 `nsenter` 进入该容器的网络命名空间执行诊断命令。适合排查 Pod 网络时直接运行 `ip`、`tcpdump`、`ss` 等工具。

## 依赖

- 在 Kubernetes 节点上以 root（或 `sudo`）运行；
- `crictl` 与 `nsenter` 已在节点的 `PATH` 中；
- 可选：`python3`、`python` 或 `jq`（用于解析 `crictl inspect` 的 JSON；都没有时会退回正则匹配）。

## 用法

```bash
sudo ./nsenter.sh [-n <namespace>] <pod_name> <command> [args...]
```

- `-n`：Pod 所在命名空间，默认 `default`；
- `pod_name`：Pod 名称；脚本按名称和命名空间文本匹配 `crictl ps` 的输出，请确认名称足够唯一；
- 之后的参数会原样交给 `nsenter`。

## 示例

```bash
# 查看 Pod 网络接口和地址
sudo ./nsenter.sh -n default my-pod ip addr

# 在 Pod 网络命名空间里抓 eth0 的 ICMP 包
sudo ./nsenter.sh -n default my-pod tcpdump -i eth0 -ennvvv icmp

# 查看监听端口
sudo ./nsenter.sh my-pod ss -ltnp
```

## 安装

```bash
curl -fsSLO https://raw.githubusercontent.com/historyliao/nsenter/main/nsenter.sh
chmod +x nsenter.sh
```

节点没有外网时，直接复制 `nsenter.sh` 到节点即可。

## License

本项目采用 [MITNC-1.0](LICENSE)（MIT + NO CLAUDE）：对一般使用者提供 MIT 风格许可，但排除 Anthropic, PBC 及其关联方，并保留文本与数据挖掘权利。该许可证属于 source-available，不是 OSI 认证的开源许可证；第三方依赖保留各自原有许可。
