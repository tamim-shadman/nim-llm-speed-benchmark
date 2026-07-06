# NVIDIA NIM LLM Speed Benchmark

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![NVIDIA NIM](https://img.shields.io/badge/NVIDIA-NIM-76B900.svg)](https://www.nvidia.com/en-us/nim/)

Benchmarks 36 free NVIDIA NIM models on the same prompt and visualizes results as an animated bar chart.

## Repository

**GitHub:** `nim-llm-speed-benchmark` (or `nvidia-nim-llm-benchmark`)

## Features

- 🚀 Tests 36 NVIDIA NIM models (chat, vision, safety, extraction)
- 📊 Animated bar chart visualization (works offline via `file://`)
- 🔄 Resume capability — interrupt and continue anytime
- ⚡ Measures tokens/second, time-tokens/second and time-to-first-token (TTFT)
- 💾 Auto-saves results after every model

## Model Categories

| Type | Count | Examples |
|------|-------|----------|
| Chat | 28 | Mistral, Nemotron, GPT-OSS, Llama, Gemma, Qwen, MiniMax |
| Vision | 4 | Llama 3.2 11B/90B Vision, Nemotron Nano VL |
| Safety | 3 | Llama Guard 4, Nemotron Content Safety |
| Extraction | 1 | GLiNER PII |

## Setup

1. Create and activate a Python environment.

```bash
python -m venv .venv
.venv\Scripts\activate
```

2. Install the dependencies.

```bash
pip install -r requirements.txt
```

3. Add your NVIDIA API key.

```bash
copy .env.example .env
```

Then edit `.env` and set:

```env
NVIDIA_API_KEY=your_key_here
```

Get your free API key at [build.nvidia.com](https://build.nvidia.com/explore/discover).

## Run

```bash
# Fresh run
python benchmark.py --restart

# Resume after interruption
python benchmark.py --resume
```

Results are saved to `results.json` after every model — safe to interrupt and resume.

If `NVIDIA_API_KEY` is missing, the script exits immediately with a setup hint.

## Visualize

### Option 1: Local file (no server needed)
Simply open `visualize.html` in your browser — it uses embedded data and works offline.

### Option 2: Local server
```bash
python -m http.server 8080
# open http://localhost:8080/visualize.html
```

## Files

| File | Purpose |
|------|---------|
| `benchmark.py` | Runs the benchmark |
| `models.json` | List of 36 models to test (with type categorization) |
| `results.json` | Output — generated after running |
| `visualize.html` | Animated bar chart (self-contained, works offline) |
| `requirements.txt` | Python dependencies |
| `.env.example` | Template for API key |

## Example Output

```
→ Ministral 14B Instruct 2512 (mistralai/ministral-14b-instruct-2512)
   9 tokens in 0.42s = 21.31 tok/s

→ Sarvam M (sarvamai/sarvam-m)
   95 tokens in 3.84s = 24.74 tok/s

Top 5 by tokens/second:
  1. Sarvam M: 24.74 tok/s
  2. Ministral 14B Instruct 2512: 21.31 tok/s
  3. Mistral Medium 3.5 128B: 17.88 tok/s
  4. Mistral Small 4 119B 2603: 17.40 tok/s
  5. Mistral Nemotron: 16.59 tok/s
```

## License

MIT License — see [LICENSE](LICENSE) for details.

## Disclaimer

This is an independent benchmark tool. Results may vary based on network conditions, API load, and NVIDIA's infrastructure. Not affiliated with NVIDIA.
