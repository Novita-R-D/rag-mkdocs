# OCR Model Benchmark Comparison

## Benchmark Charts (PNG)

These images are stored locally in `docs/options-analysis/` so they render directly in MkDocs.

### Cross-platform benchmark

![Cross-platform benchmark](cross_platform_benchmark.png)

### Apple Silicon (M4 Pro) benchmark

![M4 Pro benchmark](m4_pro_benchmark.png)

### Windows/Linux (HP ZBook) benchmark

![HP ZBook benchmark](hp_zbook_benchmark.png)

### GPU speedup

![GPU speedup](hp_speedup.png)

### Model size vs speed

![Model size vs speed](model_size_vs_speed.png)

## Test Environment

### Apple Silicon Setup (M4 Pro)

| Spec                     | Value                                   |
| ------------------------ | --------------------------------------- |
| **Chip**           | Apple M4 Pro                            |
| **Unified Memory** | 48 GB                                   |
| **Framework**      | Metal Performance Shaders (MPS) / MLX   |
| **Test Document**  | 1991.pdf (3 pages) / 1983.pdf (2 pages) |

### HP ZBook Firefly (Intel/NVIDIA)

| Spec           | Value                                    |
| -------------- | ---------------------------------------- |
| **CPU**  | Intel Core i7-1185G7 (11th Gen, 4 cores) |
| **RAM**  | 16 GB                                    |
| **GPU**  | NVIDIA T500 4GB                          |
| **CUDA** | Enabled                                  |

---

## MLX/Metal Models on M4 Pro (48GB)

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                        OCR Model Performance on Apple M4 Pro (MLX/Metal)                    │
├─────────────────────────────────────────────────────────────────────────────────────────────┤
```

| Model                       | Quantization | Framework | Pages | Time (s) | Sec/Page       | Text Length | Status           |
| --------------------------- | ------------ | --------- | ----- | -------- | -------------- | ----------- | ---------------- |
| **DeepSeek-OCR-8bit** | 8-bit        | MLX-VLM   | 2     | 11.67    | **5.84** | 4,993       | ✅ Best          |
| **Chandra-4bit**      | 4-bit        | MLX-VLM   | 3     | 109.88   | 36.63          | 4,567       | ✅               |
| **olmOCR-2-7B-4bit**  | 4-bit        | MLX-VLM   | 3     | 127.78   | 42.59          | 3,879       | ✅               |
| **Dolphin-1.5**       | FP32         | CPU       | 2     | 63.26    | 31.63          | 22          | ⚠️ Poor output |
| **olmOCR-2-7B-bf16**  | BF16         | MLX-VLM   | -     | -        | -              | -           | ❌ Error         |
| **LightOn-OCR**       | -            | MPS       | -     | -        | -              | -           | ❌ Error         |
| **Nanonets-OCR2-3B**  | BF16         | MLX       | -     | -        | -              | -           | ❌ Error         |

### Performance Chart (Seconds per Page - Lower is Better)

```
DeepSeek-OCR-8bit  ████████████ 5.84s/page ⭐ FASTEST
Dolphin-1.5 (CPU)  ███████████████████████████████████████████████████████████ 31.63s/page
Chandra-4bit       ██████████████████████████████████████████████████████████████████████ 36.63s/page
olmOCR-2-7B-4bit   ████████████████████████████████████████████████████████████████████████████ 42.59s/page
                   |--------|--------|--------|--------|--------|--------|--------|--------|
                   0        5       10       15       20       25       30       35       40+
```

### Model Sizes (Approximate)

| Model         | Parameters | Quantized Size  | Memory Usage |
| ------------- | ---------- | --------------- | ------------ |
| DeepSeek-OCR  | 8B         | ~4.5 GB (8-bit) | ~6-8 GB      |
| olmOCR-2-7B   | 7B         | ~4 GB (4-bit)   | ~5-7 GB      |
| Chandra       | ~7B        | ~4 GB (4-bit)   | ~5-7 GB      |
| Dolphin-1.5   | ~1.5B      | ~3 GB (FP32)    | ~4-5 GB      |
| Nanonets-OCR2 | 3B         | ~3 GB (BF16)    | ~4 GB        |

---

## Docling OCR on HP ZBook Firefly

### Model Info

| Spec                        | Value                            |
| --------------------------- | -------------------------------- |
| **Model**             | ibm-granite/granite-docling-258M |
| **Parameters**        | 258M                             |
| **Model Size**        | ~500 MB                          |
| **Supported Formats** | PDF, DOCX, XLSX, Images          |

### CPU vs GPU Performance

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                     Docling OCR Performance on HP ZBook Firefly                             │
├─────────────────────────────────────────────────────────────────────────────────────────────┤
```

| Configuration                  | DPI | Avg Time/Page     | Speedup vs CPU  |
| ------------------------------ | --- | ----------------- | --------------- |
| **CPU Only** (i7-1185G7) | 200 | **37 sec** | 1.0x (baseline) |
| **GPU (CUDA)** T500 4GB  | 200 | **10 sec**  | 3.5x faster     |
| **GPU (CUDA)** T500 4GB  | 300 | **30 sec**  | 1.17x faster    |

### Performance Chart

```
                        Docling OCR - Time per Page (seconds)
                      
CPU (DPI 200)      ███████████████████████████████████████████████████████████████████████ 35s
GPU/CUDA (DPI 300) ████████████████████████████████████████████████████████████ 30s
GPU/CUDA (DPI 200) ████████████████████ 10s ⭐ FASTEST
                   |--------|--------|--------|--------|--------|--------|--------|
                   0        5       10       15       20       25       30       35
```

### Key Observations

1. **GPU acceleration provides 3.5x speedup** at DPI 200
2. **Higher DPI (300) triples processing time** on GPU (10s → 30s)
3. **CPU performance is consistent** regardless of GPU availability
4. **T500 4GB VRAM** is sufficient for Docling's 258M model

---

## Cross-Platform Comparison

### Speed Ranking (All Models)

| Rank | Model                 | Platform       | Sec/Page | Notes                |
| ---- | --------------------- | -------------- | -------- | -------------------- |
| 🥇 1 | DeepSeek-OCR-8bit     | M4 Pro (MLX)   | 5.84     | Best overall         |
| 🥈 2 | Docling (GPU DPI 200) | i7 + T500 CUDA | 10.0     | Best on Intel/NVIDIA |
| 🥉 3 | Docling (GPU DPI 300) | i7 + T500 CUDA | 30.0     | Higher quality       |
| 4    | Dolphin-1.5           | M4 Pro (CPU)   | 31.63    | Poor text extraction |
| 5    | Docling (CPU)         | i7-1185G7      | 35.0     | No GPU required      |
| 6    | Chandra-4bit          | M4 Pro (MLX)   | 36.63    | Good quality         |
| 7    | olmOCR-2-7B-4bit      | M4 Pro (MLX)   | 42.59    | Reliable             |

### Quality vs Speed Trade-off

```
                            Quality vs Speed Matrix
                          
    HIGH QUALITY │                          ★ DeepSeek-OCR-8bit
                 │                    ★ Chandra-4bit
                 │              ★ olmOCR-2-7B-4bit
                 │        ★ Docling (GPU)
    MEDIUM       │  
                 │                                  
    LOW QUALITY  │                              ★ Dolphin-1.5
                 └────────────────────────────────────────────────
                   FAST (5s)              MEDIUM (20s)         SLOW (40s+)
```

---

## Recommendations

### For Apple Silicon (M4 Pro with 48GB):

- **Best Speed**: DeepSeek-OCR-8bit (~5.8s/page)
- **Best Balance**: Chandra-4bit (good quality, reasonable speed)
- **Avoid**: Dolphin-1.5 (poor text extraction)

### For Intel/NVIDIA Laptops:

- **With CUDA GPU**: Docling at DPI 200 (10s/page)
- **CPU Only**: Docling still works well (35s/page)
- **High Quality Scans**: Use DPI 300 if time permits

### Model Selection Guide

| Use Case               | Recommended Model | Why                           |
| ---------------------- | ----------------- | ----------------------------- |
| High volume processing | DeepSeek-OCR-8bit | Fastest on Apple Silicon      |
| Limited VRAM (<8GB)    | Docling           | Only 258M params              |
| Cross-platform         | Docling           | Works on CPU and CUDA         |
| Best text accuracy     | Chandra/DeepSeek  | Larger models, better context |
| Quick prototyping      | Docling GPU       | Fast setup, reliable          |

---

## Test Methodology

- **Test Documents**: Historical CRF grant documents (1983.pdf, 1991.pdf)
- **Pages**: 2-3 pages per document
- **Measurements**: Total processing time, text length extracted
- **Multiple Runs**: Averaged where applicable
- **Cold Start**: First run after model load included

---

*Generated: December 2025*
*Test Platform: macOS (M4 Pro) / Windows (HP ZBook Firefly)*
