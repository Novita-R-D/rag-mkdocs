# Azure Private Hosting Case Study: OCR Model Deployment Options

## Executive Summary

Based on OCR benchmarks and research into Azure hosting options, this case study compares deployment costs for **Docling**, **DeepSeek OCR**, **Qwen VL 3**, and **OmniParser** for private enterprise use.

---

## 1. Models Overview

| Model | Parameters | Best Speed | Use Case |
|-------|------------|------------|----------|
| **Docling** | 258M | 0.5s/page (GPU L4) | Document structure + OCR |
| **DeepSeek-OCR** | 8B | 5.84s/page (MLX) | High-quality text extraction |
| **Qwen VL 3** | 2B-32B | Variable | Vision-language tasks |
| **OmniParser** | YOLO Nano + PaddleOCR | <1s/page | UI/screen parsing |

---

## 2. Hosting Options & Monthly Cost Estimates

### Option A: Docling on Azure Container Apps (CPU)

**Best for:** Cost-sensitive workloads, moderate throughput

| Resource | Specs | Hourly | Monthly (8hr/day) |
|----------|-------|--------|-------------------|
| vCPU | 4 cores | ~$0.12 | ~$24 |
| Memory | 8GB | ~$0.06 | ~$12 |
| Storage | 50GB | - | ~$5 |
| **Total** | | | **~$41/month** |

- **Throughput:** ~1,000 pages/day @ 3s/page
- **Scale-to-zero:** Yes (costs only when active)

Source: [Azure Container Apps Pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/)

---

### Option B: Docling on Azure Container Apps (T4 GPU)

**Best for:** Higher throughput, faster processing

| Resource | Specs | Hourly | Monthly (8hr/day) |
|----------|-------|--------|-------------------|
| T4 GPU | 16GB VRAM | ~$0.35-0.50 | ~$70-100 |
| vCPU | 4 cores | ~$0.12 | ~$24 |
| Memory | 16GB | ~$0.12 | ~$24 |
| **Total** | | | **~$120-150/month** |

- **Throughput:** ~5,000-10,000 pages/day @ 0.5s/page
- **Scale-to-zero:** Yes (serverless GPU)

Source: [Azure Container Apps GPU Types](https://learn.microsoft.com/en-us/azure/container-apps/gpu-types)

---

### Option C: DeepSeek Vision via Azure AI Foundry (Serverless API)

**Best for:** Variable workloads, no infrastructure management

| Metric | Price |
|--------|-------|
| Input tokens | $1.35/million |
| Output tokens | $5.40/million |
| **Per document (~1K tokens)** | **~$0.0014-0.007** |

**Monthly estimate (10,000 docs):** **~$14-70/month**

- No infrastructure costs
- Pay only for usage
- Enterprise compliance included

Source: [Azure AI Foundry DeepSeek Pricing](https://azure.microsoft.com/en-us/pricing/details/ai-foundry-models/deepseek/)

---

### Option D: DeepSeek/Qwen VL Self-Hosted (A100 GPU)

**Best for:** High volume, data sovereignty requirements

| Resource | Specs | Hourly | Monthly (24/7) |
|----------|-------|--------|----------------|
| NC A100 v4 | 80GB VRAM | ~$3.67-4.00 | ~$2,700 |
| Storage | 100GB | - | ~$10 |
| Networking | - | - | ~$20 |
| **Total** | | | **~$2,730/month** |

**With Reserved Instance (1yr):** ~$1,900/month (-30%)

- **Throughput:** Unlimited (hardware-bound)
- Supports multiple models simultaneously

Source: [GPU Cloud Pricing 2025](https://cast.ai/reports/gpu-price-2025/)

---

### Option E: Qwen VL 3 via Azure AI Foundry (Managed Compute)

**Best for:** Production vision-language workloads

| Instance | GPU | Hourly | Monthly (8hr/day) |
|----------|-----|--------|-------------------|
| Qwen3-VL 2B | T4 | ~$0.50 | ~$100 |
| Qwen3-VL 8B | A100 | ~$4.00 | ~$800 |
| Qwen3-VL 32B | A100x2 | ~$8.00 | ~$1,600 |

- Managed by Azure + Hugging Face
- vLLM optimized inference
- Auto-scaling available

Source: [Qwen3-VL on Azure AI Foundry](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-qwen3-vl-family-of-models-on-azure-ai-foundry/4464830)

---

### Option F: OmniParser V2 via Azure AI Foundry Labs

**Best for:** UI/screen parsing, GUI automation

| Deployment | Cost Model |
|------------|------------|
| Azure AI Labs | Preview/Research (likely free tier) |
| Self-hosted | T4 GPU sufficient (~$100/month) |
| Replicate API | ~$0.0023/run |

Source: [OmniParser on Azure AI Foundry](https://ai.azure.com/labs/projects/omniparserv2), [OmniParser GitHub](https://github.com/microsoft/OmniParser)

---

## 3. Cost Comparison Summary

| Solution | Monthly Cost | Pages/Month | Cost/Page |
|----------|--------------|-------------|-----------|
| Docling (CPU Container) | $41 | ~20,000 | $0.002 |
| Docling (T4 GPU Container) | $120-150 | ~100,000 | $0.0012-0.0015 |
| DeepSeek Serverless API | $14-70 | 10,000 | $0.0014-0.007 |
| Self-hosted A100 (24/7) | $2,730 | Unlimited | ~$0.001 at scale |
| Qwen VL 8B (Managed) | $800 | ~50,000 | $0.016 |

---

## 4. Recommendations by Use Case

### Low Volume (<10K pages/month)

**Recommendation: DeepSeek via Azure AI Foundry Serverless**

- Zero infrastructure
- Pay per use: ~$14-70/month
- Best for variable workloads

### Medium Volume (10K-100K pages/month)

**Recommendation: Docling on Azure Container Apps (T4 GPU)**

- ~$120-150/month
- Scale-to-zero when idle
- 3.7x faster than CPU
- Best cost/performance ratio

### High Volume (>100K pages/month)

**Recommendation: Self-hosted on Reserved A100**

- ~$1,900/month (1yr reserved)
- Run Docling + DeepSeek + Qwen together
- Full data sovereignty
- Lowest cost per page at scale

### UI/Screen Parsing

**Recommendation: OmniParser V2**

- Use Azure AI Labs (preview)
- Or Replicate API at $0.0023/run
- Specialized for interactive elements

---

## 5. Architecture Recommendation

```
┌─────────────────────────────────────────────────────────────┐
│                    Azure Private Network                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐    ┌─────────────────────────────┐    │
│  │ Azure Container │    │ Azure AI Foundry            │    │
│  │ Apps (T4 GPU)   │    │ ┌─────────────────────────┐ │    │
│  │                 │    │ │ DeepSeek Serverless API │ │    │
│  │ ┌─────────────┐ │    │ └─────────────────────────┘ │    │
│  │ │   Docling   │ │    │ ┌─────────────────────────┐ │    │
│  │ │   (258M)    │ │    │ │ Qwen VL 3 (Managed)    │ │    │
│  │ └─────────────┘ │    │ └─────────────────────────┘ │    │
│  │                 │    │ ┌─────────────────────────┐ │    │
│  │ Scale-to-zero   │    │ │ OmniParser (Labs)      │ │    │
│  │ ~$120/month     │    │ └─────────────────────────┘ │    │
│  └────────┬────────┘    └──────────────┬──────────────┘    │
│           │                            │                    │
│           └────────────┬───────────────┘                    │
│                        ▼                                    │
│           ┌─────────────────────────┐                      │
│           │    Azure Blob Storage   │                      │
│           │    (Document Queue)     │                      │
│           └─────────────────────────┘                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 6. Key Considerations

### Data Sovereignty

- Container Apps and self-hosted: **Full control**
- AI Foundry Serverless: Data processed in Azure region, not retained
- All options support **Azure Private Link**

### Scaling

- Container Apps: Auto-scales 0-N instances
- AI Foundry: Rate limits apply (200K tokens/min default)
- Self-hosted: Fixed capacity, add VMs for scale

### GPU Availability

- Azure H100: $6.98/hr (highest among cloud providers)
- Azure A100: ~$3.67-4.00/hr
- Consider **Spot instances** for 60-80% savings on batch workloads

---

## 7. Detailed Hardware Requirements

### Docling (258M parameters)

| Mode | Hardware | Speed | Notes |
|------|----------|-------|-------|
| CPU | 4 cores, 8GB RAM | 3.1s/page | Works everywhere |
| GPU (T4) | 16GB VRAM | 0.5s/page | 6x speedup |
| GPU (L4) | 24GB VRAM | 0.48s/page | Best performance |
| Apple M3 | 16GB unified | 1.26s/page | MPS acceleration |

Source: [Docling GPU Support](https://docling-project.github.io/docling/usage/gpu/)

### DeepSeek-OCR (8B parameters)

| Mode | Hardware | Speed | Notes |
|------|----------|-------|-------|
| MLX 8-bit | M4 Pro 48GB | 5.84s/page | Excellent quality |
| CUDA FP16 | A100 80GB | ~2-3s/page | Full precision |
| CUDA INT8 | T4 16GB | ~4-5s/page | Quantized |

### Qwen VL 3 Family

| Model | Min VRAM | Recommended | Notes |
|-------|----------|-------------|-------|
| 2B | 8GB | T4 | Budget option |
| 8B | 24GB | A10/L4 | Balanced |
| 32B | 80GB | A100 | Best quality |
| 235B MoE | 2x80GB | A100x2 | Enterprise |

---

## 8. Azure Service Comparison

| Feature | Container Apps | AI Foundry Serverless | ML Managed Endpoint |
|---------|----------------|----------------------|---------------------|
| Scale-to-zero | Yes | Yes | No |
| GPU Support | T4, A100 | N/A (API) | All SKUs |
| Custom Models | Yes | No | Yes |
| Private Network | Yes | Yes | Yes |
| Auto-scaling | Yes | Built-in | Yes |
| Min Monthly | ~$0 | ~$0 | ~$100+ |
| Best For | Docling | DeepSeek/Qwen API | Heavy workloads |

---

## 9. Cost Optimization Strategies

### 1. Scale-to-Zero (Save 60-80%)
- Use Azure Container Apps for Docling
- Apps scale down when no traffic
- Perfect for batch processing

### 2. Reserved Instances (Save 30-40%)
- 1-year commitment: ~30% discount
- 3-year commitment: ~40% discount
- Best for 24/7 workloads

### 3. Spot Instances (Save 60-90%)
- Use for batch OCR processing
- May be interrupted
- Best for non-time-sensitive work

### 4. Hybrid Approach
- Serverless API for burst traffic
- Reserved GPU for baseline load
- Spot instances for large batches

---

## 10. Implementation Checklist

### Phase 1: Proof of Concept
- [ ] Deploy Docling on Container Apps (CPU)
- [ ] Test DeepSeek via AI Foundry API
- [ ] Benchmark against local results
- [ ] Validate accuracy requirements

### Phase 2: Production Setup
- [ ] Enable T4 GPU for Docling
- [ ] Configure auto-scaling rules
- [ ] Set up Azure Blob Storage queue
- [ ] Implement monitoring/alerting

### Phase 3: Optimization
- [ ] Analyze usage patterns
- [ ] Evaluate reserved instances
- [ ] Consider spot instances for batches
- [ ] Review and right-size resources

---

## Sources

- [Azure AI Foundry Pricing](https://azure.microsoft.com/en-us/pricing/details/ai-foundry/)
- [Azure Container Apps GPU](https://learn.microsoft.com/en-us/azure/container-apps/gpu-serverless-overview)
- [Azure Container Apps Pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/)
- [Docling GPU Support](https://docling-project.github.io/docling/usage/gpu/)
- [Docling Technical Report](https://arxiv.org/html/2408.09869v4)
- [DeepSeek on Azure](https://azure.microsoft.com/en-us/blog/deepseek-r1-is-now-available-on-azure-ai-foundry-and-github/)
- [DeepSeek API Pricing](https://api-docs.deepseek.com/quick_start/pricing)
- [Qwen3-VL on Azure AI Foundry](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/announcing-qwen3-vl-family-of-models-on-azure-ai-foundry/4464830)
- [OmniParser GitHub](https://github.com/microsoft/OmniParser)
- [OmniParser on Azure AI Foundry](https://ai.azure.com/labs/projects/omniparserv2)
- [2025 GPU Price Report](https://cast.ai/reports/gpu-price-2025/)
- [Azure vs AWS GPU Pricing](https://computeprices.com/compare/aws-vs-azure)
- [H100 Rental Prices Comparison](https://intuitionlabs.ai/articles/h100-rental-prices-cloud-comparison)

---

*Document generated: December 2025*
*Prices are estimates and subject to change. Verify current pricing on Azure portal.*
