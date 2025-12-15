# OCR Model Benchmark Comparison

> Simplified visual comparison using Mermaid diagrams

---

## Test Hardware

```mermaid
graph LR
    subgraph M4[Apple M4 Pro]
        M4RAM[48 GB Unified Memory]
        M4FW[MLX Metal]
    end
    
    subgraph HP[HP ZBook Firefly]
        HPCPU[i7-1185G7 4 cores]
        HPRAM[16 GB RAM]
        HPGPU[NVIDIA T500 4GB]
    end
```

---

## Performance Comparison

```mermaid
graph LR
    DS[DeepSeek 5.84s] --> DG[Docling GPU 10s]
    DG --> DO[Dolphin 31.6s]
    DO --> DC[Docling CPU 35s]
    DC --> CH[Chandra 36.6s]
    CH --> OL[olmOCR 42.6s]
    
    style DS fill:#27ae60,color:#fff
    style DG fill:#2ecc71,color:#fff
    style DO fill:#e74c3c,color:#fff
    style DC fill:#f39c12,color:#fff
    style CH fill:#e67e22,color:#fff
    style OL fill:#d35400,color:#fff
```

---

## Model Decision Tree

```mermaid
graph TD
    Start[Choose OCR Model] --> Platform{What Platform}
    
    Platform -->|Apple Silicon| ASMem{Available Memory}
    Platform -->|Intel NVIDIA| GPU{Has CUDA GPU}
    
    ASMem -->|8GB plus| DeepSeek[DeepSeek 5.84s]
    ASMem -->|Less than 8GB| Chandra[Chandra 36.63s]
    
    GPU -->|Yes| DocGPU[Docling GPU 10s]
    GPU -->|No| DocCPU[Docling CPU 35s]
    
    style DeepSeek fill:#2ecc71,color:#fff
    style DocGPU fill:#2ecc71,color:#fff
    style Chandra fill:#f39c12,color:#fff
    style DocCPU fill:#f39c12,color:#fff
```

---

## M4 Pro Results

```mermaid
graph LR
    subgraph Working[Working Models]
        DS[DeepSeek 5.84s]
        CH[Chandra 36.63s]
        OLM[olmOCR 42.59s]
    end
    
    subgraph Failed[Failed Models]
        F1[olmOCR-bf16]
        F2[LightOn-OCR]
        F3[Nanonets-OCR2]
        F4[Dolphin-1.5]
    end
    
    style DS fill:#27ae60,color:#fff
    style CH fill:#f39c12,color:#fff
    style OLM fill:#e67e22,color:#fff
    style F1 fill:#c0392b,color:#fff
    style F2 fill:#c0392b,color:#fff
    style F3 fill:#c0392b,color:#fff
    style F4 fill:#c0392b,color:#fff
```

---

## Docling Performance

```mermaid
graph TB
    GPU200[GPU DPI 200 - 10s FASTEST] -->|3x slower| GPU300[GPU DPI 300 - 30s]
    GPU300 -->|1.2x slower| CPU200[CPU DPI 200 - 35s SLOWEST]
    
    style GPU200 fill:#27ae60,color:#fff
    style GPU300 fill:#f39c12,color:#fff
    style CPU200 fill:#e74c3c,color:#fff
```

---

## GPU Speedup

```mermaid
graph LR
    CPU[CPU Only 35s] -->|3.5x faster| GPU[GPU CUDA 10s]
    
    style CPU fill:#e74c3c,color:#fff
    style GPU fill:#27ae60,color:#fff
```

---

## Model Size Comparison

```mermaid
graph TB
    subgraph Large[Large 7-8B]
        L1[DeepSeek 8B]
        L2[olmOCR 7B]
        L3[Chandra 7B]
    end
    
    subgraph Medium[Medium 1.5-3B]
        M1[Nanonets 3B]
        M2[Dolphin 1.5B]
    end
    
    subgraph Small[Small Under 1B]
        S1[Docling 258M]
    end
    
    style L1 fill:#3498db,color:#fff
    style L2 fill:#3498db,color:#fff
    style L3 fill:#3498db,color:#fff
    style M1 fill:#9b59b6,color:#fff
    style M2 fill:#9b59b6,color:#fff
    style S1 fill:#1abc9c,color:#fff
```

---

## Recommendations

```mermaid
graph LR
    subgraph Apple[Apple Silicon]
        A1[Best DeepSeek]
        A2[Backup Chandra]
    end
    
    subgraph Intel[Intel NVIDIA]
        I1[GPU Docling]
        I2[CPU Docling]
    end
    
    subgraph Avoid[Avoid]
        X1[Dolphin]
        X2[Nanonets]
    end
    
    style A1 fill:#27ae60,color:#fff
    style A2 fill:#f39c12,color:#fff
    style I1 fill:#27ae60,color:#fff
    style I2 fill:#f39c12,color:#fff
    style X1 fill:#c0392b,color:#fff
    style X2 fill:#c0392b,color:#fff
```

---

## Speed vs Quality

```mermaid
graph TB
    subgraph Best[FAST HIGH QUALITY]
        BEST1[DeepSeek Best Overall]
        BEST2[Docling GPU Best Intel]
    end
    
    subgraph OK[SLOWER HIGH QUALITY]
        OK1[Chandra]
        OK2[olmOCR]
        OK3[Docling CPU]
    end
    
    subgraph Bad[AVOID]
        BAD1[Dolphin Poor Quality]
    end
    
    style BEST1 fill:#27ae60,color:#fff
    style BEST2 fill:#2ecc71,color:#fff
    style OK1 fill:#f39c12,color:#fff
    style OK2 fill:#e67e22,color:#fff
    style OK3 fill:#d35400,color:#fff
    style BAD1 fill:#c0392b,color:#fff
```

---

## Summary Table

| Rank | Model | Platform | Speed | Quality |
|:----:|-------|----------|:-----:|:-------:|
| 1 | DeepSeek-OCR-8bit | M4 Pro | 5.84s | Best |
| 2 | Docling GPU | HP CUDA | 10s | Good |
| 3 | Docling CPU | HP | 35s | Good |
| 4 | Chandra-4bit | M4 Pro | 36.63s | Good |
| 5 | olmOCR-4bit | M4 Pro | 42.59s | Good |
| X | Dolphin-1.5 | M4 Pro | 31.63s | Poor |

---

*Generated: December 2025*
