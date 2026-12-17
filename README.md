# Agent Sandbox on Amazon EKS

**English** · [한국어](README.ko.md)

What can an AI tool reach when you give it a disposable Kubernetes Pod? This AWS Community Day demo runs a [Model Context Protocol (MCP) server](src/mcp_server/server.py) on AWS Fargate, checks its AWS permissions and network access, then releases the sandbox.

**[Watch the 60-second demo](demo/media/AWS_Community_Day_2026_demo_v18.mp4)** · [Run locally](#quick-start) · [Deploy on EKS](#deploy-on-eks) · [Clean up](#clean-up)

The video is an edited recording of a real AWS run with Korean captions. Jump to **00:18** for the tool call, **00:28** for the access checks, or **00:48** for cleanup. Live runs take longer.

## What the demo checks

The tool can look up its AWS identity but cannot list S3 buckets. It can also resolve a hostname without being able to reach it over HTTPS. The demo separates these outcomes so you can see which evidence to collect.

| Fixed probe | Expected observation | What to check |
| --- | --- | --- |
| STS `GetCallerIdentity` | Succeeds | Workload credentials are available. |
| S3 `ListBuckets` | Access denied | The sandbox role has no S3 permissions. |
| HTTPS to `example.com` | Connects | The allowed path works. |
| HTTPS to `example.org` | DNS resolves, connection fails | Correlate the Pod IP and time with AWS Network Firewall logs. |
| DNS for `evil.example.com` | Does not resolve | Check Route 53 Resolver DNS Firewall logs. |

A timeout alone cannot identify the cause of a failed connection. For the recorded run, open the [slide deck](https://docs.google.com/presentation/d/1D0ushQ9PlXbvWmQBPe7aMOpbENXl1e8kDcaZwg48RIE/edit?slide=id.p20) and advance to slides 22–23 for the investigation and matching firewall evidence.

## Architecture and isolation

[Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) manages the workload lifecycle. The AWS configuration determines which resources the workload can access.

```mermaid
flowchart LR
    D[Demo driver] -->|SandboxClaim| C[Agent Sandbox controller]
    C -->|Assign from warm pool| P[MCP server on EKS Fargate]
    D -->|Tool call| R[Sandbox Router]
    R --> P
    P -->|AWS identity| I[IAM role via IRSA]
    P -->|DNS| F[Route 53 Resolver DNS Firewall]
    P -->|Internet HTTPS| N[AWS Network Firewall]
    N --> G[NAT gateway]
```

The Router and controller run in system subnets. Tool Pods use separate sandbox subnets and a dedicated security group. The driver follows the claim to the actual Pod and checks both the scheduler and the Node's compute type before calling the tool.

The server exposes two bounded tools. `summarize` shortens text to 240 characters. `check_sandbox_boundary` runs only the fixed probes above. Neither accepts a shell command, a caller-selected destination, or an arbitrary AWS operation. Review the [network and IAM configuration](infra/terraform/cluster/README.md) before adapting this demo to other workloads.

## Quick start

With Git and [uv](https://docs.astral.sh/uv/) installed, run both test suites from a fresh checkout. They exercise the MCP tools and demo driver with mocked AWS and Kubernetes calls. No cloud credentials or billable infrastructure are required.

```bash
git clone https://github.com/YoungJinJung/agent-sandbox-on-eks.git
cd agent-sandbox-on-eks
uv run --with-requirements src/mcp_server/requirements.txt python -m unittest discover -s src/mcp_server -v
uv run --with-requirements src/mcp_server/requirements.txt python -m unittest discover -s demo -v
```

These tests check application behavior. Verifying Fargate placement and the deployed network rules requires a live run.

## Deploy on EKS

> [!IMPORTANT]
> Use a dedicated AWS test account. The example provisions **two Availability Zones**, each with a NAT gateway and a Network Firewall endpoint. Budget for both zones, the EKS control plane, Fargate Pods (including idle warm Pods), VPC endpoints, logging, storage, and traffic. Estimate the cost for your region and runtime with the [AWS Pricing Calculator](https://calculator.aws/).

Install the AWS CLI, Terraform, Docker with Buildx, kubectl, Python 3, and uv. Authenticate the AWS CLI and confirm the target account with `aws sts get-caller-identity`. Keep Terraform state private and retain it until teardown.

1. **Choose one deployment path.** For a single run, follow the [Terraform walkthrough](infra/terraform/demo-workloads/README.md) through the kubeconfig step. It covers the cluster, ECR image, controller, and workloads. Replace the example API CIDR with your public IPv4 address as a `/32`. For Argo CD, follow the [cluster setup](infra/terraform/cluster/README.md) and [GitOps Bridge guide](infra/terraform/gitops-bridge/README.md) instead. Both paths manage the same Kubernetes resources.
2. **Check the context and prepare the warm pool.** Run these commands from the repository root after configuring access to the demo cluster.

   ```bash
   kubectl config current-context
   ./demo/run.sh prepare
   ./demo/run.sh
   ```

3. **Press Enter at each prompt.** Watch the driver claim a sandbox, verify Fargate placement, call the tools, then release the environment. The default five-minute claim expiry is a fallback. The driver explicitly removes the claim and checks that the sandbox and Pod disappear.

### Inspect the evidence

Save the run records in `demo/.runs/` before teardown. The file `<claim>.fargate.json` contains the Pod and Node responses. Use the run's Pod IP and timestamps to correlate CloudWatch log groups.

| Evidence | CloudWatch log group |
| --- | --- |
| Tool output | `/aws/eks/<cluster_name>/fargate` |
| DNS queries | `/aws/route53resolver/<cluster_name>` |
| Firewall events | `/aws/network-firewall/<cluster_name>` |
| VPC flows | `/aws/vpc/flow-logs/<cluster_name>` |

## Clean up

Releasing the sandbox leaves the cluster and networking resources running. If you stopped after preparation or interrupted a run, check the Kubernetes context and run `./demo/run.sh cleanup` to remove the demo pool and owned resources.

- **Terraform walkthrough** — follow the [destroy plans](infra/terraform/demo-workloads/README.md#cleanup) in order. Remove `demo-workloads` first, then `cluster`.
- **GitOps Bridge** — remove [GitOps resources](infra/terraform/gitops-bridge/README.md) before destroying the [cluster infrastructure](infra/terraform/cluster/README.md).

Review each destroy plan against the intended account and verify that the billable resources are gone.

## Further reading

- [Architecture and runtime trade-offs (한국어)](docs/architecture.md) · [Implementation plan (한국어)](docs/plan.md)
- [AWS Community Day slides, narration, and recording guide (한국어)](demo/README.md)

## Related open-source contributions

- **[Kubernetes Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox/pulls?q=is%3Apr+is%3Amerged+author%3AYoungJinJung)** manages the sandbox lifecycle in this demo. My contributions include [file metadata support in sandboxd](https://github.com/kubernetes-sigs/agent-sandbox/pull/2269) and [per-sandbox gateway tokens in the OpenClaw example](https://github.com/kubernetes-sigs/agent-sandbox/pull/2263).
- **[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox/pulls?q=is%3Apr+is%3Amerged+author%3AYoungJinJung)** is a separate project. I improved how its `execd` runtime handles [invalid session mounts](https://github.com/opensandbox-group/OpenSandbox/pull/3666) and [out-of-range timeouts](https://github.com/opensandbox-group/OpenSandbox/pull/3693). This EKS demo runs without OpenSandbox.
