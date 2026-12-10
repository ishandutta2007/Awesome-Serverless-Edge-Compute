# Awesome Serverless Edge Compute

![Banner](assets/banner.svg)

<!-- Badges -->
<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Serverless-Edge-Compute?style=flat-square&color=gold" alt="Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Serverless-Edge-Compute?style=flat-square&color=blue" alt="Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Serverless-Edge-Compute?style=flat-square&color=orange" alt="Issues" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Serverless-Edge-Compute?style=flat-square&color=green" alt="License" />
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Serverless-Edge-Compute?style=flat-square&color=purple" alt="Last Commit" />
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Serverless Edge Compute** market is estimated at **~$15–20B ARR (2024)**, projected to reach **$50B+ by 2030** (CAGR ~25%). The sector is **moderately concentrated** at the infrastructure layer—Cloudflare, AWS, and Fastly control the majority of global edge PoPs and anycast capacity—but **fragmented at the developer experience layer** where Vercel, Netlify, Deno Deploy, and Fly.io compete on DX, pricing models, and runtime specialization. No single vendor owns the full stack from edge network to application framework, creating healthy competition for developers.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Category | Pricing (Starting Tier) | Free Tier Limits | Company Size (Valuation/Revenue) |
|----------|----------|-------------------------|------------------|----------------------------------|
| [AWS Lambda](https://aws.amazon.com/lambda/) | Regional FaaS | $0.20 per 1M requests + $0.0000166667 per GB-s | 1M requests/mo + 400,000 GB-s/mo (forever) | **$2.1T** (Amazon market cap, 2024) |
| [Google Cloud Run](https://cloud.google.com/run/pricing) | Regional Container Serverless | $0.00002400/vCPU-s + $0.00000250/GiB-s | 2M requests + 240K vCPU-s + 450K GiB-s/mo (forever) | **$2.0T** (Alphabet market cap, 2024) |
| [Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-consumption-costs) | Regional FaaS | $0.20 per 1M executions + $0.000016/GB-s | 1M executions + 400,000 GB-s/mo (forever) | **$3.1T** (Microsoft market cap, 2024) |
| [Cloudflare Workers](https://workers.cloudflare.com/) | Edge Workers (V8 Isolates) | $5/mo (Workers Paid) → $0.30/M req + $0.02/M CPU-ms | 100K requests/day + 10ms CPU/request (forever) | **$32B** (Market cap, 2024) |
| [Vercel Functions](https://vercel.com/docs/functions) | Edge + Regional (Fluid Compute) | $20/mo (Pro) → $0.140/CPU-hr (Mumbai) | 4 hrs Active CPU + 360 GB-hrs + 1M invocations (Hobby, forever) | **$3.25B** (Valuation, 2024) |
| [Netlify Functions](https://docs.netlify.com/build/functions/) | Edge + Regional | $20/mo (Pro) → 10 credits/GB-hr (1 credit = $0.001) | 300 credits/mo (Free, forever) | **$2B** (Valuation, 2023) |
| [Deno Deploy](https://deno.com/deploy) | Edge Workers (V8 Isolates) | $20/mo (Pro) → 5M req + 200 GiB egress + 50 CPU-hrs | 1M req/mo + 20 GiB egress (Free, forever) | **$500M** (Valuation, 2023) |
| [Fastly Compute](https://www.fastly.com/products/compute) | Edge Workers (Wasm) | Pay-as-you-go: requests + vCPU-ms | Free tier: generous (self-serve, 2026 pricing) | **$2.5B** (Market cap, 2024) |
| [Fly.io](https://fly.io/) | MicroVMs (Firecracker) | $2.19/mo (shared-cpu-1x, 256MB) | No perpetual free tier; trial credits only | **$200M** (Valuation, 2022) |
| [Modal](https://modal.com/) | Serverless AI/ML (Active Resource) | ~$0.14/CPU-hr + $0.024/GiB-hr | No perpetual free tier; $30 free credits (30 days) | **$100M+** (Valuation, 2024) |

> **Sorting**: By company valuation/market cap (descending). "Forever" free tiers are perpetual; trial-based tiers are time-limited.

---

## 📦 Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | Description | License |
|---------|---------|-------------|---------|
| [Node.js](https://github.com/nodejs/node) | [![Stars](https://img.shields.io/github/stars/nodejs/node?style=social)](https://github.com/nodejs/node/stargazers) | JavaScript runtime underlying AWS Lambda, Vercel, Netlify, and many others | MIT |
| [Deno](https://github.com/denoland/deno) | [![Stars](https://img.shields.io/github/stars/denoland/deno?style=social)](https://github.com/denoland/deno/stargazers) | Secure, TypeScript-native V8 runtime powering Deno Deploy | MIT |
| [OpenFaaS](https://github.com/openfaas/faas) | [![Stars](https://img.shields.io/github/stars/openfaas/faas?style=social)](https://github.com/openfaas/faas/stargazers) | Kubernetes-native FaaS framework, portable across any cloud/on-prem/edge | Apache-2.0 |
| [Wasmer](https://github.com/wasmerio/wasmer) | [![Stars](https://img.shields.io/github/stars/wasmerio/wasmer?style=social)](https://github.com/wasmerio/wasmer/stargazers) | Universal WebAssembly runtime for server, edge, and desktop | MIT |
| [WasmEdge](https://github.com/wasmedge/wasmedge) | [![Stars](https://img.shields.io/github/stars/wasmedge/wasmedge?style=social)](https://github.com/wasmedge/wasmedge/stargazers) | High-performance Wasm runtime for edge, cloud, and AI workloads | Apache-2.0 |
| [Fission](https://github.com/fission/fission) | [![Stars](https://img.shields.io/github/stars/fission/fission?style=social)](https://github.com/fission/fission/stargazers) | Kubernetes-native serverless with fast cold starts via container pools | Apache-2.0 |
| [OpenWhisk](https://github.com/apache/openwhisk) | [![Stars](https://img.shields.io/github/stars/apache/openwhisk?style=social)](https://github.com/apache/openwhisk/stargazers) | Apache serverless platform, multi-runtime, event-driven | Apache-2.0 |
| [Spin](https://github.com/spinframework/spin) | [![Stars](https://img.shields.io/github/stars/spinframework/spin?style=social)](https://github.com/spinframework/spin/stargazers) | Wasm-based serverless framework for edge and cloud | Apache-2.0 |
| [Knative Serving](https://github.com/knative/serving) | [![Stars](https://img.shields.io/github/stars/knative/serving?style=social)](https://github.com/knative/serving/stargazers) | Kubernetes-based serverless with scale-to-zero & traffic splitting | Apache-2.0 |
| [Nuclio](https://github.com/nuclio/nuclio) | [![Stars](https://img.shields.io/github/stars/nuclio/nuclio?style=social)](https://github.com/nuclio/nuclio/stargazers) | High-performance serverless for data, I/O, and ML workloads | Apache-2.0 |
| [Kubeless](https://github.com/kubeless/kubeless) | [![Stars](https://img.shields.io/github/stars/kubeless/kubeless?style=social)](https://github.com/kubeless/kubeless/stargazers) | Kubernetes-native serverless framework (deprecated/archived) | Apache-2.0 |

> **Sorting**: By GitHub_Stars (descending). Stars_Badges link directly to each project's stargazers page. Click to star! ⭐

### 🎯 Frameworks for Building Custom Systems

For a **self-hosted FaaS on Kubernetes**:
- **OpenFaaS** — Simplest to operate, most portable across environments
- **Knative Serving** — Tighter scale-to-zero & traffic management, requires more K8s expertise
- **Nuclio** — Best for high-performance or ML-adjacent workloads
- **Spin / WasmEdge / Wasmer** — WebAssembly-first runtimes for near-native performance at edge
- **Deno / Node.js** — Can be self-hosted as runtimes, but you'll need to build deployment, scaling, and storage layers

⚠️ **Key Reality Check**: The **global edge network** (Cloudflare's 330+ cities, Fastly's anycast, Deno Deploy's multi-region distribution) has **no open-source equivalent**. Self-hosted functions run in your data centers, not at the edge.

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit entries** in `README.md` (follow existing table format)
3. **Include**: name, link, 1–2 sentence description, category (SaaS/Open-Source), pricing, free tier, company size (for SaaS), GitHub_Stars (for OSS)
4. **Submit PR** with a short explanation

---

## ⚖️ Disclaimer

- 📋 This is a **community-curated** list — not exhaustive and not an endorsement
- 🌍 **"Edge" means different things**: Cloudflare Workers & Deno Deploy run in hundreds of global locations with V8 isolates. AWS Lambda, Google Cloud Run, Azure Functions run in regional data centers — they are serverless but **not edge**. Fly.io uses microVMs with full OS semantics. Vercel & Netlify offer both edge and regional functions depending on configuration
- 🔓 **Open-source gives you the runtime and orchestration, not the edge**: OpenFaaS, Knative, Nuclio provide FaaS control planes on your Kubernetes. Deno & Node.js are open runtimes. None provide a global anycast network or scale-to-zero at edge locations
- 💰 **Pricing models differ significantly**: Cloudflare bills per request + CPU-ms, Vercel bills Active CPU only during execution, Netlify uses credit-based GB-hours, Deno Deploy bundles requests/CPU/memory into tiers, Fastly bills by vCPU milliseconds, Modal bills per-second for actual resource usage. The cheapest option depends on your workload's I/O vs. CPU profile and geographic distribution needs
- 🖥️ **Fly.io is not strictly serverless**: machines run until stopped or scaled to zero via configuration; billing is per-second while running

---

## 🌟 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Edge-Compute&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Edge-Compute&type=date&legend=top-left)

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Edge-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Edge-Compute&type=date&legend=top-left)

---

## ❤️ Support

If you find this curated list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Thank you for your support! 🙏

---

<p align="center">
  Made for developers, platform engineers, and architects evaluating serverless and edge compute deployment options.<br>
  Let's make function compute more open, cost-predictable, and honestly scoped. 🚀
</p>
