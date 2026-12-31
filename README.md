# Awesome-AI-Model-Gateway

## Top AI Model Gateway Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on LLM Routing, Unified API Interfaces, Load Balancing, Rate Limiting & AI Governance*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Model Gateways**. These tools provide unified API endpoints, intelligent request routing, semantic caching, rate limiting, fallback orchestration, cost tracking, and security guardrails across multiple foundational model providers and self-hosted LLMs.

**Examples** include Elastic AI Gateway, Portkey, LiteLLM Proxy, OpenRouter, Cloudflare AI Gateway, Kong AI Gateway, Martian, TrueFoundry, Helicone, and Unify AI (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, custom routing policies, token budgeting, and zero-trust proxy orchestration — ideal for platform engineers, AI infrastructure teams, and developers building resilient multi-LLM applications.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## Sector Overview & Market Dynamics

The global AI model gateway and LLM orchestration market is estimated at **$1.5B–$2.5B+ in 2026** and growing rapidly as enterprises adopt multi-model architectures. The sector is currently **moderately fragmented**, with infrastructure giants (Cloudflare, Elastic, Kong) competing alongside specialized AI-native startups (Portkey, OpenRouter, Martian) and high-velocity open-source proxies rather than a single winner-take-all monopoly.

## SaaS/Hosted Platforms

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

## Open-Source GitHub Projects

- **[LiteLLM](https://github.com)**  
  Lightweight open-source Python SDK and proxy server that standardizes API calls across 100+ LLM providers into the OpenAI ChatCompletions format.

- **[Portkey AI Gateway](https://github.com)**  
  Blazing-fast, lightweight open-source AI gateway written in TypeScript supporting universal APIs, retries, fallbacks, load balancing, and multimodal routing.

- **[Kong Gateway (OSS)](https://github.com)**  
  Cloud-native open-source API gateway featuring built-in AI proxy, AI prompt decorator, and AI rate-limiting plugins for multi-LLM orchestration.

- **[One API](https://github.com)**  
  Popular open-source OpenAI interface management and distribution system supporting dozens of commercial and local LLM backends with token quota controls.

- **[New API](https://github.com)**  
  Next-generation open-source AI model interface and asset distribution gateway forked from One API, adding enhanced routing, billing, and model support.

- **[TensorZero](https://github.com)**  
  High-performance open-source LLM gateway, observability, and experimentation stack written in Rust for production-grade inference routing and A/B testing.

- **[Bifrost](https://github.com)**  
  Ultra-low-latency open-source AI gateway built in Go featuring automatic failovers, adaptive load balancing, semantic caching, and MCP tool integration.

- **[Envoy AI Gateway](https://github.com)**  
  Official open-source Envoy Proxy extension built on Kubernetes Gateway API for enterprise-grade GenAI traffic routing, token rate limiting, and upstream failover.

- **[AIGW (AI Gateway)](https://github.com)**  
  High-throughput open-source AI gateway built on Envoy and Go designed for unified model routing, prompt guardrails, and observability.

- **[RouteLLM](https://github.com)**  
  Open-source framework from LMSYS for training and serving cost-effective LLM routers that dynamically dispatch queries between strong and weak models.

- **[Semantic Router](https://github.com)**  
  Superfast open-source decision-making layer for LLMs and agents using semantic vector space rather than slow LLM generation to route requests.

- **[BricksLLM](https://github.com)**  
  Cloud-native open-source AI gateway written in Go offering fine-grained rate limits, cost limits, user-level API keys, and Prometheus metrics.

- **[Higress](https://github.com)**  
  Cloud-native open-source API and AI gateway powered by Istio and Envoy, featuring native multi-model routing, token rate limiting, and AI security plugins.

- **[Apache APISIX](https://github.com)**  
  Dynamic, real-time, high-performance open-source API gateway with dedicated `ai-proxy` and `ai-rate-limiting` plugins for multi-LLM traffic management.

- **[KubeAI](https://github.com)**  
  Open-source Kubernetes-native AI inference operator and OpenAI-compatible model gateway with scale-to-zero and multi-model routing capabilities.

- **[Solo.io Gloo AI Gateway](https://github.com)**  
  Envoy-based open-source cloud-native API and AI gateway supporting LLM provider failover, prompt guards, and semantic caching in Kubernetes environments.

- **[LlamaBox / LocalAI](https://github.com)**  
  Open-source drop-in OpenAI API replacement acting as a local model gateway and inference engine for open-weights LLMs, embeddings, and audio models.

- **[Helicone OSS](https://github.com)**  
  Open-source LLM observability and proxy platform enabling self-hosted request logging, custom rate limits, caching, and cost analytics.

### Additional Strong Open-Source Options

- **[OpenLLM](https://github.com)** for running and routing open-source LLMs as OpenAI-compatible API endpoints.
- **[vLLM Router / Production Stack](https://github.com)** for KV-cache-aware routing and load balancing across distributed vLLM inference clusters.
- **[LLM Guard](https://github.com)** for open-source input/output sanitization, PII redaction, and prompt injection protection alongside AI gateways.
- **[GPTCache](https://github.com)** for open-source semantic caching to reduce LLM API latency and token consumption.
- Many community **OpenAI-compatible proxy** and **Kubernetes Gateway API Inference Extension** projects for self-hosted AI infrastructure.

**Frameworks for building custom systems**: Combine **LiteLLM** or **Envoy AI Gateway** with **Redis (Semantic Cache)**, **LLM Guard**, and **Prometheus + Grafana** or **Langfuse** for resilient, observable, and cost-controlled AI model gateways.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- AI model gateways handle sensitive prompts, API keys, and proprietary data; ensure strict compliance with data privacy standards (SOC 2, GDPR, HIPAA) and zero-data-retention policies.
- Self-hosted open-source gateways require proper authentication, TLS termination, rate limiting, and secret management before production deployment.

---

**Made for AI engineers, platform teams, MLOps architects, and open-source developers.**  
Let's make AI model routing more open, reliable, and cost-efficient.

# Awesome-AI-Model-Gateway

