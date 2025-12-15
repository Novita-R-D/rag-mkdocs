https://huggingface.co/mlx-community

"MLX Community
A community org for MLX model weights that run on Apple Silicon. This organization hosts ready-to-use models compatible with:

mlx-lm - A Python package for LLM text generation and fine-tuning with MLX.
mlx-swift-examples – a Swift package to run MLX models.
mlx-vlm – package for inference and fine-tuning of Vision Language Models (VLMs) using MLX."

---

https://github.com/Blaizzy/mlx-vlm

[![Upload Python Package](https://github.com/Blaizzy/mlx-vlm/actions/workflows/python-publish.yml/badge.svg)](https://github.com/Blaizzy/mlx-vlm/actions/workflows/python-publish.yml)

# MLX-VLM

MLX-VLM is a package for inference and fine-tuning of Vision Language Models (VLMs) and Omni Models (VLMs with audio and video support) on your Mac using MLX.

## Table of Contents

- [Installation](#installation)
- [Usage](#usage)
  - [Command Line Interface (CLI)](#command-line-interface-cli)
  - [Chat UI with Gradio](#chat-ui-with-gradio)
  - [Python Script](#python-script)
- [Multi-Image Chat Support](#multi-image-chat-support)
  - [Supported Models](#supported-models)
  - [Usage Examples](#usage-examples)
- [Fine-tuning](#fine-tuning)

## Installation

The easiest way to get started is to install the `mlx-vlm` package using pip:

```sh
pip install -U mlx-vlm
```

## Usage

### Command Line Interface (CLI)

Generate output from a model using the CLI:

```sh
# Text generation
mlx_vlm.generate --model mlx-community/Qwen2-VL-2B-Instruct-4bit --max-tokens 100 --prompt "Hello, how are you?"

# Image generation
mlx_vlm.generate --model mlx-community/Qwen2-VL-2B-Instruct-4bit --max-tokens 100 --temperature 0.0 --image http://images.cocodataset.org/val2017/000000039769.jpg

# Audio generation (New)
mlx_vlm.generate --model mlx-community/gemma-3n-E2B-it-4bit --max-tokens 100 --prompt "Describe what you hear" --audio /path/to/audio.wav

# Multi-modal generation (Image + Audio)
mlx_vlm.generate --model mlx-community/gemma-3n-E2B-it-4bit --max-tokens 100 --prompt "Describe what you see and hear" --image /path/to/image.jpg --audio /path/to/audio.wav
```

### Chat UI with Gradio

Launch a chat interface using Gradio:

```sh
mlx_vlm.chat_ui --model mlx-community/Qwen2-VL-2B-Instruct-4bit
```

### Python Script

Here's an example of how to use MLX-VLM in a Python script:

```python
import mlx.core as mx
from mlx_vlm import load, generate
from mlx_vlm.prompt_utils import apply_chat_template
from mlx_vlm.utils import load_config

# Load the model
model_path = "mlx-community/Qwen2-VL-2B-Instruct-4bit"
model, processor = load(model_path)
config = load_config(model_path)

# Prepare input
image = ["http://images.cocodataset.org/val2017/000000039769.jpg"]
# image = [Image.open("...")] can also be used with PIL.Image.Image objects
prompt = "Describe this image."

# Apply chat template
formatted_prompt = apply_chat_template(
    processor, config, prompt, num_images=len(image)
)

# Generate output
output = generate(model, processor, formatted_prompt, image, verbose=False)
print(output)
```

#### Audio Example

```python
from mlx_vlm import load, generate
from mlx_vlm.prompt_utils import apply_chat_template
from mlx_vlm.utils import load_config

# Load model with audio support
model_path = "mlx-community/gemma-3n-E2B-it-4bit"
model, processor = load(model_path)
config = model.config

# Prepare audio input
audio = ["/path/to/audio1.wav", "/path/to/audio2.mp3"]
prompt = "Describe what you hear in these audio files."

# Apply chat template with audio
formatted_prompt = apply_chat_template(
    processor, config, prompt, num_audios=len(audio)
)

# Generate output with audio
output = generate(model, processor, formatted_prompt, audio=audio, verbose=False)
print(output)
```

#### Multi-Modal Example (Image + Audio)

```python
from mlx_vlm import load, generate
from mlx_vlm.prompt_utils import apply_chat_template
from mlx_vlm.utils import load_config

# Load multi-modal model
model_path = "mlx-community/gemma-3n-E2B-it-4bit"
model, processor = load(model_path)
config = model.config

# Prepare inputs
image = ["/path/to/image.jpg"]
audio = ["/path/to/audio.wav"]
prompt = ""

# Apply chat template
formatted_prompt = apply_chat_template(
    processor, config, prompt,
    num_images=len(image),
    num_audios=len(audio)
)

# Generate output
output = generate(model, processor, formatted_prompt, image, audio=audio, verbose=False)
print(output)
```

### Server (FastAPI)

Start the server:

```sh
mlx_vlm.server
```

The server provides multiple endpoints for different use cases and supports dynamic model loading/unloading with caching (one model at a time).

#### Available Endpoints

- `/generate` - Main generation endpoint with support for images, audio, and text
- `/chat` - Chat-style interaction endpoint
- `/responses` - OpenAI-compatible endpoint
- `/health` - Check server status
- `/unload` - Unload current model from memory

#### Usage Examples

##### Text Generation

```sh
curl -X POST "http://localhost:8000/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/Qwen2-VL-2B-Instruct-4bit",
    "prompt": "Hello, how are you?",
    "stream": true,
    "max_tokens": 100
  }'
```

##### Image Generation

```sh
curl -X POST "http://localhost:8000/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/Qwen2.5-VL-32B-Instruct-8bit",
    "image": ["/path/to/repo/examples/images/renewables_california.png"],
    "prompt": "This is today'\''s chart for energy demand in California. Can you provide an analysis of the chart and comment on the implications for renewable energy in California?",
    "system": "You are a helpful assistant.",
    "stream": true,
    "max_tokens": 1000
  }'
```

##### Audio Support (New)

```sh
curl -X POST "http://localhost:8000/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/gemma-3n-E2B-it-4bit",
    "audio": ["/path/to/audio1.wav", "https://example.com/audio2.mp3"],
    "prompt": "Describe what you hear in these audio files",
    "stream": true,
    "max_tokens": 500
  }'
```

##### Multi-Modal (Image + Audio)

```sh
curl -X POST "http://localhost:8000/generate" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/gemma-3n-E2B-it-4bit",
    "image": ["/path/to/image.jpg"],
    "audio": ["/path/to/audio.wav"],
    "prompt": "",
    "max_tokens": 1000
  }'
```

##### Chat Endpoint

```sh
curl -X POST "http://localhost:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/Qwen2-VL-2B-Instruct-4bit",
    "messages": [
      {
        "role": "user",
        "content": "What is in this image?",
        "images": ["/path/to/image.jpg"]
      }
    ],
    "max_tokens": 100
  }'
```

##### OpenAI-Compatible Endpoint

```sh
curl -X POST "http://localhost:8000/responses" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/Qwen2-VL-2B-Instruct-4bit",
    "messages": [
      {
        "role": "user",
        "content": [
          {"type": "input_text", "text": "What is in this image?"},
          {"type": "input_image", "image": "/path/to/image.jpg"}
        ]
      }
    ],
    "max_tokens": 100
  }'
```

#### Request Parameters

- `model`: Model identifier (required)
- `prompt`: Text prompt for generation
- `image`: List of image URLs or local paths (optional)
- `audio`: List of audio URLs or local paths (optional, new)
- `system`: System prompt (optional)
- `messages`: Chat messages for chat/OpenAI endpoints
- `max_tokens`: Maximum tokens to generate
- `temperature`: Sampling temperature
- `top_p`: Top-p sampling parameter
- `stream`: Enable streaming responses

## Multi-Image Chat Support

MLX-VLM supports analyzing multiple images simultaneously with select models. This feature enables more complex visual reasoning tasks and comprehensive analysis across multiple images in a single conversation.

### Usage Examples

#### Python Script

```python
from mlx_vlm import load, generate
from mlx_vlm.prompt_utils import apply_chat_template
from mlx_vlm.utils import load_config

model_path = "mlx-community/Qwen2-VL-2B-Instruct-4bit"
model, processor = load(model_path)
config = model.config

images = ["path/to/image1.jpg", "path/to/image2.jpg"]
prompt = "Compare these two images."

formatted_prompt = apply_chat_template(
    processor, config, prompt, num_images=len(images)
)

output = generate(model, processor, formatted_prompt, images, verbose=False)
print(output)
```

#### Command Line

```sh
mlx_vlm.generate --model mlx-community/Qwen2-VL-2B-Instruct-4bit --max-tokens 100 --prompt "Compare these images" --image path/to/image1.jpg path/to/image2.jpg
```

## Video Understanding

MLX-VLM also supports video analysis such as captioning, summarization, and more, with select models.

### Supported Models

The following models support video chat:

1. Qwen2-VL
2. Qwen2.5-VL
3. Idefics3
4. LLaVA

With more coming soon.

### Usage Examples

#### Command Line

```sh
mlx_vlm.video_generate --model mlx-community/Qwen2-VL-2B-Instruct-4bit --max-tokens 100 --prompt "Describe this video" --video path/to/video.mp4 --max-pixels 224 224 --fps 1.0
```

These examples demonstrate how to use multiple images with MLX-VLM for more complex visual reasoning tasks.

# Fine-tuning

MLX-VLM supports fine-tuning models with LoRA and QLoRA.

## LoRA & QLoRA

To learn more about LoRA, please refer to the [LoRA.md](./mlx_vlm/LORA.md) file.


---



https://readyforquantum.com/huggingface_gguf_selection_guide.html



## Choosing the Right Model Format

Selecting the correct model format depends on your **hardware capabilities** and  **memory constraints** .

### BF16 (Brain Float 16) – Use if BF16 acceleration is available

* A 16‑bit floating‑point format designed for **faster computation** while retaining good precision.
* Provides **similar dynamic range** as FP32 but with  **lower memory usage** .
* Recommended if your hardware supports **BF16 acceleration** (check your device's specs).
* Ideal for **high‑performance inference** with **reduced memory footprint** compared to FP32.

**📌 Use BF16 if:**
✔ Your hardware has native **BF16 support** (e.g., newer GPUs, TPUs).
✔ You want **higher precision** while saving memory.
✔ You plan to **requantize** the model into another format.

**📌 Avoid BF16 if:**
❌ Your hardware does **not support BF16** (it may fall back to FP32 and run slower).
❌ You need compatibility with older devices that lack BF16 optimization.

---

### F16 (Float 16) – More widely supported than BF16

* A 16‑bit floating‑point **high precision** but with less range than BF16.
* Works on most devices with **FP16 acceleration support** (including many GPUs and some CPUs).
* Slightly lower numerical precision than BF16 but generally sufficient for inference.

**📌 Use F16 if:**
✔ Your hardware supports **FP16** but  **not BF16** .
✔ You need a  **balance between speed, memory usage, and accuracy** .
✔ You are running on a **GPU** or another device optimized for FP16 computations.

**📌 Avoid F16 if:**
❌ Your device lacks **native FP16 support** (it may run slower than expected).
❌ You have memory limitations.

---

### Hybrid Precision Models (e.g., `bf16_q8_0`, `f16_q4_K`) – Best of Both Worlds

These formats selectively **quantize non‑essential layers** while keeping **key layers in full precision** (e.g., attention and output layers).

* Named like `bf16_q8_0` (means full‑precision BF16 core layers + quantized Q8_0 other layers).
* Strike a  **balance between memory efficiency and accuracy** , better than fully quantized models without requiring full BF16/F16.

**📌 Use Hybrid Models if:**
✔ You need **better accuracy than quant‑only models** but can’t afford full BF16/F16 everywhere.
✔ Your device supports  **mixed‑precision inference** .
✔ You want to **optimize trade‑offs** for production‑grade models on constrained hardware.

**📌 Avoid Hybrid Models if:**
❌ Your target device doesn’t support  **mixed or full‑precision acceleration** .
❌ You are operating under **ultra‑strict memory limits** (use fully quantized formats instead).

---

### Quantized Models (Q4_K, Q6_K, Q8, etc.) – For CPU & Low‑VRAM Inference

Quantization reduces model size and memory usage while maintaining as much accuracy as possible.

* **Lower‑bit models (Q4_K)** →  **Best for minimal memory usage** , may have lower precision.
* **Higher‑bit models (Q6_K, Q8_0)** →  **Better accuracy** , requires more memory.

**📌 Use Quantized Models if:**
✔ You are running inference on a **CPU** and need an optimized model.
✔ Your device has **low VRAM** and cannot load full‑precision models.
✔ You want to reduce **memory footprint** while keeping reasonable accuracy.

**📌 Avoid Quantized Models if:**
❌ You need **maximum accuracy** (full‑precision models are better for this).
❌ Your hardware has enough VRAM for higher‑precision formats (BF16/F16).

---

### Very Low‑Bit Quantization (IQ3_XS, IQ3_S, IQ3_M, Q4_K, Q4_0)

Optimized for  **very high memory efficiency** , ideal for **low‑power devices** or **large‑scale deployments** where memory is critical.

* **IQ3_XS** : Ultra‑low‑bit (3‑bit), **very high memory efficiency** – use when even Q4_K is too large.
* **IQ3_S** : Slightly less aggressive than XS – use on low‑memory devices.
* **IQ3_M** : Medium block size – better accuracy than IQ3_S.
* **Q4_K** : 4‑bit with block‑wise optimization – good for low‑memory devices where Q6_K is too large.
* **Q4_0** : Pure 4‑bit, optimized for ARM devices – ideal for low‑memory/ARM inference.

### Ultra Low‑Bit Quantization (IQ1_S, IQ1_M, IQ2_S, IQ2_M, IQ2_XS, IQ2_XSS)

Ultra‑low‑bit (1‑2 bit) with  **extreme memory efficiency** .

* Use case: fit the model into very constrained memory.
* Trade‑off: very low accuracy – may not function as expected;  **test fully before using** .

---

## Summary Table: Model Format Selection

| Model Format                | Precision    | Memory Usage  | Device Requirements               | Best Use Case                                    |
| --------------------------- | ------------ | ------------- | --------------------------------- | ------------------------------------------------ |
| BF16                        | Very High    | High          | BF16‑supported GPU/CPU           | High‑speed inference with reduced memory        |
| F16                         | High         | High          | FP16‑supported GPU/CPU           | Inference when BF16 isn’t available             |
| Q4_K                        | Medium‑Low  | Low           | CPU or Low‑VRAM devices          | Memory‑constrained inference                    |
| Q6_K                        | Medium       | Moderate      | CPU with more memory              | Better accuracy with quantization                |
| Q8_0                        | High         | Moderate      | GPU/CPU with moderate VRAM        | Highest accuracy among quantized models          |
| IQ3_XS                      | Low          | Very Low      | Ultra‑low‑memory devices        | Max memory efficiency, low accuracy              |
| IQ3_S                       | Low          | Very Low      | Low‑memory devices               | Slightly more usable than IQ3_XS                 |
| IQ3_M                       | Low‑Medium  | Low           | Low‑memory devices               | Better accuracy than IQ3_S                       |
| Q4_0                        | Low          | Low           | ARM‑based/embedded devices       | ARM‑optimized inference                         |
| Ultra Low‑Bit (IQ1/2_*)    | Very Low     | Extremely Low | Tiny edge/embedded devices        | Extreme memory fit; low accuracy                 |
| Hybrid (e.g.,`bf16_q8_0`) | Medium–High | Medium        | Mixed‑precision capable hardware | Balance: performance & memory, near‑FP accuracy |
