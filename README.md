![Awesome AI Model Gateway Banner](assets/banner.svg)

# Awesome AI Model Gateway

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## 🌐 Top AI Model Gateway & LLM Proxy Ecosystem

**Curated List of SaaS AI Gateways & Open-Source LLM Routing Projects**  
*Focused on Unified LLM APIs, Multi-Model Routing, Semantic Caching, Token Rate Limiting & AI Governance*  
**Last updated: December 2026**

This repository tracks the leading **SaaS AI gateway platforms** and **open-source LLM proxy projects** for production AI infrastructure. These tools provide unified OpenAI-compatible API endpoints, intelligent request routing, semantic caching, token rate limiting, automatic provider fallbacks, cost attribution, and security guardrails across commercial foundation models and self-hosted LLMs.

**Examples** include Elastic AI Gateway, Portkey, LiteLLM Proxy, OpenRouter, Cloudflare AI Gateway, Kong AI Gateway, Martian, TrueFoundry, Helicone, and Unify AI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, custom routing policies, token budgeting, and zero-trust proxy orchestration — ideal for platform engineers, AI infrastructure teams, and developers building resilient multi-LLM applications.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global AI model gateway and LLM orchestration market is estimated at **$1.5B–$2.5B+ in 2026** and growing rapidly as enterprises adopt multi-model architectures. The sector is currently **moderately fragmented**, with infrastructure giants (Cloudflare, Elastic, Kong) competing alongside specialized AI-native startups (Portkey, OpenRouter, Martian) and high-velocity open-source proxies rather than a single winner-take-all monopoly.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Company Size (Revenue / Valuation) | Pricing | Free Tier Limit |
| :--- | :--- | :--- | :--- | :--- |
| **[Cloudflare AI Gateway](https://cloudflare.com)** | Edge-based AI proxy offering request caching, rate limiting, analytics, and multi-provider routing on Cloudflare's global network. | `$35B+ market cap` ($1.6B+ ARR) | `$5/mo` (Workers Paid) | Free forever up to 100,000 requests/day |
| **[Elastic AI Gateway](https://elastic.co)** | Enterprise-grade AI gateway integrated with Elasticsearch for unified LLM access, governance, and observability. | `$10B+ market cap` ($1.4B+ ARR) | `$95/mo` (Elastic Cloud Standard) | 14-day free trial, full Elastic Cloud features, no CC required |
| **[Kong AI Gateway (Konnect)](https://konghq.com)** | Cloud-native API and AI gateway built on Kong Enterprise providing no-code AI plugins, prompt engineering, and centralized credential management. | `$2.0B valuation` | `$250/mo` (Konnect Plus) | Free forever for 1 control plane & 1M API requests/mo |
| **[OpenRouter](https://openrouter.ai)** | Unified API aggregator providing single-endpoint access, automatic provider failover, and dynamic pricing optimization across commercial and open-weights models. | `$500M+ valuation` (est.) | `$5` min credit (5% platform fee) | Free forever with rate-limited access to free open-weights models |
| **[TrueFoundry](https://truefoundry.com)** | Enterprise AI deployment and gateway platform featuring unified LLM routing, RBAC, token quotas, and low-latency inference management. | `$100M+ valuation` (est.) | `$499/mo` (Growth) | 14-day free trial, full platform & LLM gateway access |
| **[Portkey](https://portkey.ai)** | Full-stack AI gateway and observability suite offering automatic fallbacks, load balancing, semantic caching, and guardrails across 200+ LLMs. | `$50M+ valuation` (est.) | `$49/mo` (Team) | Free forever up to 10,000 requests/mo, 1 seat |
| **[Martian](https://withmartian.com)** | Dynamic model router that analyzes prompt complexity in real time to route requests to the most cost-effective and performant LLM. | `$50M+ valuation` (est.) | `$20/mo` (Pro) | Free tier with $5 starter credits |
| **[LiteLLM Proxy (Hosted)](https://litellm.ai)** | Managed LLM proxy service translating inputs and outputs across 100+ model providers into an OpenAI-compatible format with spend tracking. | `$25M+ valuation` (est.) | `$250/mo` (Managed Proxy) | 14-day free trial, managed proxy & spend tracking |
| **[Helicone](https://helicone.ai)** | Developer-focused LLM observability and proxy platform providing request logging, caching, rate limiting, and prompt versioning via a single header change. | `$15M+ valuation` (est.) | `$20/mo` (Pro) | Free forever up to 10,000 requests/mo |
| **[Unify AI](https://unify.ai)** | Intelligent LLM routing and benchmarking platform that dynamically selects the optimal model and provider based on latency, cost, and quality benchmarks. | `$10M+ valuation` (est.) | `$20/mo` (Pro) | Free tier with $5 starter credits |

## 🔓 Open-Source GitHub Projects

- **[Open WebUI](https://github.com/open-webui/open-webui)** [![GitHub_Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers)  
  Extensible, self-hosted AI interface and multi-model proxy supporting Ollama and OpenAI-compatible APIs with built-in RBAC and routing.

- **[Kong Gateway (OSS)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Cloud-native open-source API gateway featuring built-in AI proxy, AI prompt decorator, and AI rate-limiting plugins for multi-LLM orchestration.

- **[LocalAI](https://github.com/mudler/LocalAI)** [![GitHub_Stars](https://img.shields.io/github/stars/mudler/LocalAI?style=social&color=white)](https://github.com/mudler/LocalAI/stargazers)  
  Open-source drop-in OpenAI API replacement acting as a local model gateway and inference engine for open-weights LLMs, embeddings, and audio models.

- **[One API](https://github.com/songquanpeng/one-api)** [![GitHub_Stars](https://img.shields.io/github/stars/songquanpeng/one-api?style=social&color=white)](https://github.com/songquanpeng/one-api/stargazers)  
  Popular open-source OpenAI interface management and distribution system supporting dozens of commercial and local LLM backends with token quota controls.

- **[LiteLLM](https://github.com/BerriAI/litellm)** [![GitHub_Stars](https://img.shields.io/github/stars/BerriAI/litellm?style=social&color=white)](https://github.com/BerriAI/litellm/stargazers)  
  Lightweight open-source Python SDK and proxy server that standardizes API calls across 100+ LLM providers into the OpenAI ChatCompletions format.

- **[Apache APISIX](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Dynamic, real-time, high-performance open-source API gateway with dedicated `ai-proxy` and `ai-rate-limiting` plugins for multi-LLM traffic management.

- **[OpenLLM](https://github.com/bentoml/OpenLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/bentoml/OpenLLM?style=social&color=white)](https://github.com/bentoml/OpenLLM/stargazers)  
  Open-source platform for running and routing open-source LLMs as OpenAI-compatible API endpoints in production.

- **[Langfuse](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Open-source LLM engineering, observability, tracing, and prompt management platform commonly paired with AI model gateways.

- **[GPTCache](https://github.com/zilliztech/GPTCache)** [![GitHub_Stars](https://img.shields.io/github/stars/zilliztech/GPTCache?style=social&color=white)](https://github.com/zilliztech/GPTCache/stargazers)  
  Open-source semantic caching library to reduce LLM API latency and token consumption across gateway deployments.

- **[Portkey AI Gateway](https://github.com/Portkey-AI/gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/Portkey-AI/gateway?style=social&color=white)](https://github.com/Portkey-AI/gateway/stargazers)  
  Blazing-fast, lightweight open-source AI gateway written in TypeScript supporting universal APIs, retries, fallbacks, load balancing, and multimodal routing.

- **[New API](https://github.com/Calcium-Ion/new-api)** [![GitHub_Stars](https://img.shields.io/github/stars/Calcium-Ion/new-api?style=social&color=white)](https://github.com/Calcium-Ion/new-api/stargazers)  
  Next-generation open-source AI model interface and asset distribution gateway forked from One API, adding enhanced routing, billing, and model support.

- **[Solo.io Gloo](https://github.com/solo-io/gloo)** [![GitHub_Stars](https://img.shields.io/github/stars/solo-io/gloo?style=social&color=white)](https://github.com/solo-io/gloo/stargazers)  
  Envoy-based open-source cloud-native API and AI gateway supporting LLM provider failover, prompt guards, and semantic caching in Kubernetes environments.

- **[Higress](https://github.com/alibaba/higress)** [![GitHub_Stars](https://img.shields.io/github/stars/alibaba/higress?style=social&color=white)](https://github.com/alibaba/higress/stargazers)  
  Cloud-native open-source API and AI gateway powered by Istio and Envoy, featuring native multi-model routing, token rate limiting, and AI security plugins.

- **[RouteLLM](https://github.com/lm-sys/RouteLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/lm-sys/RouteLLM?style=social&color=white)](https://github.com/lm-sys/RouteLLM/stargazers)  
  Open-source framework from LMSYS for training and serving cost-effective LLM routers that dynamically dispatch queries between strong and weak models.

- **[TensorZero](https://github.com/tensorzero/tensorzero)** [![GitHub_Stars](https://img.shields.io/github/stars/tensorzero/tensorzero?style=social&color=white)](https://github.com/tensorzero/tensorzero/stargazers)  
  High-performance open-source LLM gateway, observability, and experimentation stack written in Rust for production-grade inference routing and A/B testing.

- **[Helicone OSS](https://github.com/Helicone/helicone)** [![GitHub_Stars](https://img.shields.io/github/stars/Helicone/helicone?style=social&color=white)](https://github.com/Helicone/helicone/stargazers)  
  Open-source LLM observability and proxy platform enabling self-hosted request logging, custom rate limits, caching, and cost analytics.

- **[Semantic Router](https://github.com/aurelio-labs/semantic-router)** [![GitHub_Stars](https://img.shields.io/github/stars/aurelio-labs/semantic-router?style=social&color=white)](https://github.com/aurelio-labs/semantic-router/stargazers)  
  Superfast open-source decision-making layer for LLMs and agents using semantic vector space rather than slow LLM generation to route requests.

- **[LLM Guard](https://github.com/protectai/llm-guard)** [![GitHub_Stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source input/output sanitization, PII redaction, and prompt injection protection toolkit designed to run alongside AI gateways.

- **[BricksLLM](https://github.com/bricks-cloud/BricksLLM)** [![GitHub_Stars](https://img.shields.io/github/stars/bricks-cloud/BricksLLM?style=social&color=white)](https://github.com/bricks-cloud/BricksLLM/stargazers)  
  Cloud-native open-source AI gateway written in Go offering fine-grained rate limits, cost limits, user-level API keys, and Prometheus metrics.

- **[Envoy AI Gateway](https://github.com/envoyproxy/ai-gateway)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/ai-gateway?style=social&color=white)](https://github.com/envoyproxy/ai-gateway/stargazers)  
  Official open-source Envoy Proxy extension built on Kubernetes Gateway API for enterprise-grade GenAI traffic routing, token rate limiting, and upstream failover.

- **[KubeAI](https://github.com/substratusai/kubeai)** [![GitHub_Stars](https://img.shields.io/github/stars/substratusai/kubeai?style=social&color=white)](https://github.com/substratusai/kubeai/stargazers)  
  Open-source Kubernetes-native AI inference operator and OpenAI-compatible model gateway with scale-to-zero and multi-model routing capabilities.

- **[Bifrost](https://github.com/maximhq/bifrost)** [![GitHub_Stars](https://img.shields.io/github/stars/maximhq/bifrost?style=social&color=white)](https://github.com/maximhq/bifrost/stargazers)  
  Ultra-low-latency open-source AI gateway built in Go featuring automatic failovers, adaptive load balancing, semantic caching, and MCP tool integration.

- **[vLLM Production Stack](https://github.com/vllm-project/production-stack)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/production-stack?style=social&color=white)](https://github.com/vllm-project/production-stack/stargazers)  
  KV-cache-aware routing and load balancing stack across distributed vLLM inference clusters.

**Frameworks for building custom systems**: Combine **LiteLLM** or **Envoy AI Gateway** with **Redis (Semantic Cache)**, **LLM Guard**, and **Prometheus + Grafana** or **Langfuse** for resilient, observable, and cost-controlled AI model gateways.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- AI model gateways handle sensitive prompts, API keys, and proprietary data; ensure strict compliance with data privacy standards (SOC 2, GDPR, HIPAA) and zero-data-retention policies.
- Self-hosted open-source gateways require proper authentication, TLS termination, rate limiting, and secret management before production deployment.

---

**Made for AI engineers, platform teams, MLOps architects, and open-source developers.**  
Let's make AI model routing more open, reliable, and cost-efficient.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Model-Gateway&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Model-Gateway&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Model Gateway**! If you found this curated list helpful, please consider **starring, forking, and sharing** the repository with your team and the broader AI engineering community.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

