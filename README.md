# Awesome-Serverless-Edge-Compute

# Top Serverless Edge Compute Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Edge Runtimes, Function-as-a-Service & Self-Hosted Compute Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless Edge Compute**. These tools let developers run code without provisioning servers—spanning edge runtimes optimized for sub-5ms cold starts in hundreds of cities (Cloudflare Workers, Deno Deploy), regional FaaS with broader runtime support (AWS Lambda, Google Cloud Run), and container-based platforms that blur the line between serverless and traditional hosting (Fly.io, Modal).

**Examples** include Cloudflare Compute (Workers), AWS Lambda, Vercel Functions, Netlify Functions, Deno Deploy, Fastly Compute, Fly.io, Modal, Google Cloud Run, Azure Functions, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a genuine open-source foundation at the *runtime* layer. **Deno** and **Node.js** are open-source runtimes. **OpenFaaS**, **Knative**, and **Nuclio** provide Kubernetes-native FaaS platforms that can be self-hosted . However, the *edge network* itself—Cloudflare's 330+ cities, Fastly's anycast, Deno Deploy's global distribution—is proprietary infrastructure that no open-source project replicates. Self-hosting gives you a function runtime and orchestration layer; it does not give you a global edge presence.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Workers](https://workers.cloudflare.com/)**  
  V8-isolate-based edge runtime running in 330+ cities with ~5ms cold starts by sharing a single V8 process across thousands of tenants . Free tier: 100K requests/day, 10ms CPU/request. Paid: $0.30/million requests, $0.02/million CPU-ms; default 30s CPU per request on Paid, raisable to 5 minutes . No native binaries—JavaScript, TypeScript, or WebAssembly only.

- **[AWS Lambda](https://aws.amazon.com/lambda/)**  
  The original FaaS with broad runtime support (Node.js, Python, Java, Go, .NET, Ruby, custom runtimes). Runs in regional data centers, **not at edge locations**—cold starts of 50–100ms for microVM-based execution . Bills per GB-second of execution plus per-request; free tier includes 400,000 GB-s and 1M requests/month .

- **[Vercel Functions (Fluid Compute)](https://vercel.com/docs/functions)**  
  Bills **Active CPU only** during actual code execution, pausing during I/O waits (database queries, AI model calls) . Hobby includes 4 hours Active CPU, 360 GB-hrs provisioned memory, and 1M invocations. Pro is on-demand with regional rates (e.g., Mumbai $0.140/CPU-hour, $0.0116/GB-hr). Edge Functions run on Vercel's edge network with ~5ms cold starts .

- **[Netlify Functions](https://docs.netlify.com/build/functions/)**  
  Credit-based compute billing (10 credits per GB-Hour). Default 1024 MB memory; Pro/Enterprise can increase to 4096 MB with proportionally higher vCPU . Free tier: 300 credit limit. Pro starts at $20/month with 3,000 credits included.

- **[Deno Deploy](https://deno.com/deploy)**  
  Globally distributed V8-isolate runtime with sub-50ms cold starts and configurable memory (512 MB to 4 GB depending on plan) . Free: 1M requests/month, 20 GiB egress. Pro at $20/month: 5M requests, 200 GiB egress, 50 CPU-hours. Builder at $200/month: 20M requests, 400 CPU-hours, up to 4 GB runtime memory . Idle apps scale to zero.

- **[Fastly Compute](https://www.fastly.com/products/compute)**  
  WebAssembly-based edge compute on Fastly's anycast network. **Pricing model changed in 2026** to vCPU-based billing (requests + vCPU milliseconds), removing the previous duration/GB-second meter . Self-purchase now available with generous free tiers. Positions efficiency gains as direct cost reductions.

- **[Fly.io](https://fly.io/)**  
  MicroVM platform (Firecracker) that boots hardware-virtualized VMs per tenant—full OS semantics and any language, but cold starts of 50–100ms and higher memory overhead than V8 isolates . Machine pricing: shared-cpu-1x with 256MB RAM at $2.19/month; performance-1x with 2GB RAM at $33.00/month . Not strictly serverless—machines run until stopped—but supports scale-to-zero patterns.

- **[Modal](https://modal.com/)**  
  Serverless compute for AI/ML workloads with **active-resource pricing**: Sandboxes burst CPU/memory as needed and bill per-second for actual usage, with a small request floor . Rate: ~14.19¢/CPU-hour and 2.40¢/GiB-hour. A 20-minute coding agent task costs ~8.4¢ versus ~20¢ for a fixed reservation . Not edge—runs in Modal's cloud regions.

- **[Google Cloud Run](https://cloud.google.com/run/pricing)**  
  Container-based serverless with request-based or instance-based billing, 100ms increments. Free tier: 240,000 vCPU-seconds, 450,000 GiB-seconds, and 2M requests/month . Concurrency settings let multiple requests share instance resources. Runs in regional data centers.

- **[Azure Functions (Flex Consumption)](https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs)**  
  On-demand billing (GB-seconds + executions) or always-ready instances with baseline billing . Free grants apply only to on-demand mode. Execution time includes trigger/binding I/O, not just function code. Regional deployment, not edge-optimized.

## Open-Source GitHub Projects

- **[OpenFaaS](https://github.com/openfaas/faas)**  
  Kubernetes-native Functions-as-a-Service framework (Apache-2.0) with low installation complexity and native Helm integration . Deploy functions as containers with auto-scaling via Prometheus metrics. **Portability is the key differentiator**—the same function runs on any cloud, on-premises, or at the edge without code changes . Cost is a static per-cluster fee, so you can use as much RAM, CPU, and replicas as the cluster allows without per-invocation charges .

- **[Knative Serving](https://github.com/knative/serving)**  
  Kubernetes-based serverless platform (Apache-2.0) with scale-to-zero, request-driven autoscaling (KPA), and traffic splitting for revisions . Medium-to-high installation complexity, native Ingress/Istio integration. The Activator component queues requests during scale-from-zero and forwards them once pods are ready . The foundation for many managed serverless platforms.

- **[Nuclio](https://github.com/nuclio/nuclio)**  
  High-performance serverless framework (Apache-2.0) for data, I/O, and ML workloads. Medium installation complexity with native Kubernetes integration; supports Python, Go, Java, .NET, and R . Claims real-time function deployment and low-overhead execution.

- **[Deno](https://github.com/denoland/deno)**  
  The open-source runtime (MIT) powering Deno Deploy. Secure by default, TypeScript-native, V8-based. Self-hosting Deno gives you the runtime, but **not** the global edge network, scale-to-zero orchestration, or built-in KV/storage that Deno Deploy provides.

- **[Node.js](https://github.com/nodejs/node)**  
  The JavaScript runtime underlying AWS Lambda, Vercel Functions, Netlify Functions, and many others. Open-source (MIT). The runtime is open; the FaaS orchestration and edge distribution are not.

### Additional Strong Open-Source Options

- **OpenWhisk (Apache)** — Serverless platform originally from IBM, now Apache-2.0. Supports multiple runtimes and event triggers; self-hosted on Kubernetes or Docker. Less actively developed than OpenFaaS or Knative.
- **Fission** — Kubernetes-native serverless framework (Apache-2.0) with fast cold starts via container pools. Supports HTTP and event triggers.

**Frameworks for building custom systems**: For a **self-hosted FaaS on Kubernetes**, **OpenFaaS** is the simplest to operate and most portable across environments . **Knative Serving** offers tighter scale-to-zero and traffic management but requires more Kubernetes expertise . **Nuclio** suits high-performance or ML-adjacent workloads . **Deno** can be self-hosted as a runtime, but you will need to build your own deployment, scaling, and storage layer to approximate Deno Deploy. The **global edge network** (Cloudflare's 330+ cities, Fastly's anycast, Deno Deploy's multi-region distribution) has no open-source equivalent—self-hosted functions run in your data centers, not at the edge.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Edge" means different things**: Cloudflare Workers and Deno Deploy run in hundreds of global locations with V8 isolates. AWS Lambda, Google Cloud Run, and Azure Functions run in regional data centers—they are serverless but not edge. Fly.io uses microVMs with full OS semantics. Vercel and Netlify offer both edge and regional functions depending on configuration.
- **Open-source gives you the runtime and orchestration, not the edge**: OpenFaaS, Knative, and Nuclio provide FaaS control planes on your Kubernetes infrastructure. Deno and Node.js are open runtimes. None provide a global anycast network or scale-to-zero at edge locations.
- **Pricing models differ significantly**: Cloudflare bills per request and CPU-ms , Vercel bills Active CPU only during execution , Netlify uses credit-based GB-hours , Deno Deploy bundles requests/CPU/memory into tiers , Fastly now bills by vCPU milliseconds , and Modal bills per-second for actual resource usage . The cheapest option depends on your workload's I/O vs. CPU profile and geographic distribution needs.
- **Fly.io is not strictly serverless**: machines run until stopped or scaled to zero via configuration; billing is per-second while running .

---

**Made for developers, platform engineers, and architects evaluating serverless and edge compute deployment options.**  
Let's make function compute more open, cost-predictable, and honestly scoped.
