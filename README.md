# 🚀 Attention Studio AI — Advanced Attention Lab

An interactive AI and Machine Learning platform designed to explore, understand, and experiment with advanced Transformer attention mechanisms using Python, NumPy, and FastAPI.

Explore the mathematical foundations of attention, visualize attention weights, compare attention architectures, and understand modern optimizations used in Large Language Models (LLMs).

## 🌟 Features

### 1. Scaled Dot-Product Attention
- Understand Query (Q), Key (K), and Value (V).
- Explore scaled dot-product attention.
- Analyze causal masking.
- Visualize attention weights using heatmaps.
- Study the impact of scaling by \(1/\sqrt{d_k}\).

### 2. Self-Attention vs Cross-Attention
- Compare encoder self-attention.
- Explore decoder-encoder cross-attention.
- Understand attention matrix dimensions.
- Analyze token alignments.

### 3. Modern Attention Variants
- Grouped-Query Attention (GQA).
- Multi-Query Attention (MQA).
- Sliding Window Attention.
- Online Softmax and FlashAttention simulation.

### 4. KV Cache Memory Calculator
- Estimate KV cache memory requirements.
- Compare standard Multi-Head Attention (MHA), GQA, and MQA.
- Understand memory optimization in LLM inference.

### 5. Attention Benchmarking
- Benchmark different sequence lengths.
- Compare standard attention and sliding window attention.
- Analyze theoretical FLOPs and execution latency.

### 6. Interactive Terminal CLI
- Run individual attention demonstrations.
- View ASCII-based attention heatmaps.
- Explore mathematical simulations.
- Execute all demonstrations sequentially.

## 🛠️ Technologies Used

- **Python** — Core programming language
- **NumPy** — Numerical computation and attention simulations
- **FastAPI** — Backend API framework
- **Pydantic** — Request validation
- **Uvicorn** — ASGI application server
- **HTML, CSS, JavaScript** — Web interface

## 📂 Project Structure

```text
Attention-Studio-AI/
│
├── app.py
├── demo_cli.py
├── attention_engine/
│   ├── scaled_dot_product.py
│   ├── self_cross_engine.py
│   ├── modern_variants.py
│   └── benchmark_engine.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   └── js/
│
├── data/
│   └── sample_prompts.json
│
├── requirements.txt
├── run.sh
└── README.md
```

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
cd Attention-Studio-AI
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

### Step 4: Install Dependencies

```bash
pip install -r requirements.txt
```

If you don't have a requirements file yet:

```bash
pip install fastapi uvicorn numpy pydantic
```

### Step 5: Run the Application

```bash
python app.py
```

Open your browser:

```text
http://localhost:8155
```

### Step 6: Run the Terminal Demonstration

```bash
python demo_cli.py
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Web application |
| GET | `/healthz` | Health check |
| GET | `/api/presets` | Attention presets |
| POST | `/api/sdpa/compute` | Scaled Dot-Product Attention |
| POST | `/api/sdpa/scaling-analysis` | Scaling factor analysis |
| POST | `/api/self-vs-cross/compare` | Self vs Cross Attention |
| POST | `/api/variants/gqa` | Grouped-Query Attention |
| POST | `/api/variants/sliding-window` | Sliding Window Attention |
| POST | `/api/variants/online-softmax` | Online Softmax simulation |
| POST | `/api/kv-cache/calculate` | KV Cache memory calculation |
| POST | `/api/benchmark/run` | Attention benchmark |

Interactive API documentation:

```text
http://localhost:8155/docs
```

## 🧠 Learning Objectives

- Understand the mathematics behind Transformer attention.
- Learn how Query, Key, and Value interact.
- Compare different attention mechanisms.
- Explore memory-efficient attention architectures.
- Understand KV Cache optimization.
- Analyze attention performance and computational complexity.

## 🎯 Project Goals

To make advanced Transformer attention mechanisms easier to understand through interactive simulations, mathematical analysis, visualizations, and practical demonstrations.

## 👨‍💻 Author

**Shaik Nawaz Shareef**

GitHub: https://github.com/ShaikNawazShareef

Machine Learning | Artificial Intelligence | Deep Learning | Generative AI

## ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub!

---

**Built with Python, NumPy, and FastAPI.** 🚀
