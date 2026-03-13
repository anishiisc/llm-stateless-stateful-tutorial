# 🧠 Stateless vs Stateful LLM Architecture — Hands-On Tutorial

[![Python 3.9+](https://img.shields.io/badge/Python-3.9+-blue.svg)](https://python.org)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-green.svg)](https://ollama.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A practical, code-first tutorial that teaches the difference between **stateless** and **stateful** LLM architectures using **Ollama** (100% local, zero API cost). Includes cost analysis, optimization strategies, and production-scale projections.

---

## 📖 What You'll Learn

| Concept | Description |
|---------|-------------|
| **Stateless Architecture** | Every API call is independent — no memory of prior turns |
| **Stateful Architecture** | Conversation history is maintained and resent each turn |
| **Cost Implications** | How token usage grows quadratically in stateful mode |
| **Optimization Strategies** | Sliding window, summarization, and hybrid approaches |
| **Production Projections** | Cost estimates at 10K users/day across major LLM APIs |

## 🎯 Who Is This For?

- AI/ML engineers building chatbots and conversational agents
- Students and educators learning LLM application architecture
- Product managers evaluating LLM API costs for production
- Anyone curious about why ChatGPT and similar tools cost what they do

---

## 🚀 Quick Start

### Prerequisites

1. **Python 3.9+**
2. **Ollama** — Install from [ollama.com](https://ollama.com)
3. **A model** — We use `llama3.2` (runs on 8GB RAM)

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/anishroychowdhury/llm-stateless-stateful-tutorial.git
cd llm-stateless-stateful-tutorial

# 2. Install dependencies
pip install requests jupyter

# 3. Pull an Ollama model
ollama pull llama3.2

# 4. Start Ollama (if not running)
ollama serve

# 5. Launch the notebook
jupyter notebook stateless_vs_stateful_ollama_tutorial.ipynb
```

---

## 📂 Repository Structure

```
llm-stateless-stateful-tutorial/
├── stateless_vs_stateful_ollama_tutorial.ipynb   # Main tutorial notebook
├── README.md                                      # This file
├── LICENSE                                        # MIT License
└── assets/
    └── architecture_diagram.png                   # (Optional) Diagrams
```

---

## 🏗️ Architecture Overview

### Stateless (No Memory)

```
User ──"What is my name?"──▶ LLM ──"I don't know"──▶ User
         (no prior context)
```

Each request is self-contained. The LLM has zero knowledge of prior interactions. Best for: summarization, classification, translation, batch processing.

### Stateful (Full History)

```
User ──[Turn1 + Turn2 + ... + TurnN]──▶ LLM ──response──▶ User
          (entire conversation resent)
```

The client maintains conversation history and resends everything. The LLM itself is still stateless — the *illusion* of memory comes from resending context. Best for: chatbots, AI assistants, multi-turn reasoning.

### The Cost Problem

| Turn | Stateless Tokens | Stateful Tokens | Why |
|------|-----------------|-----------------|-----|
| 1 | 50 | 50 | Same — no history yet |
| 2 | 50 | 250 | Resends Turn 1 + Response 1 |
| 5 | 50 | 850 | Resends all 4 prior exchanges |
| 10 | 50 | 1,870 | Entire conversation resent |
| **Total** | **500** | **~10,700** | **21x more tokens!** |

---

## 💰 Cost Analysis (Commercial APIs — Early 2026)

For a **10-turn conversation**, projected across **10,000 users/day**:

| Model | Stateless / Month | Stateful / Month | Difference |
|-------|-------------------|-------------------|------------|
| GPT-4o ($2.50/$10 per 1M) | ~$4,875 | ~$14,325 | +$9,450 |
| GPT-5 ($1.25/$10 per 1M) | ~$4,688 | ~$12,538 | +$7,850 |
| Claude Sonnet ($3/$15 per 1M) | ~$7,200 | ~$21,150 | +$13,950 |
| **Ollama (local)** | **$0** | **$0** | **$0** |

> **This is why architecture choice matters at scale.**

---

## 🔧 Optimization Strategies (Covered in Notebook)

1. **Sliding Window** — Keep only the last N turn-pairs; drop older messages
2. **Conversation Summarization** — Periodically compress history into a summary
3. **Hybrid Approach** — Summary of old turns + full recent turns
4. **Token Budgeting** — Hard cap on prompt tokens; truncate when exceeded
5. **Caching** — Use provider-side prompt caching (where available) for repeated prefixes

---

## 🔗 Related Article

📝 **LinkedIn Article:** [Stateless vs Stateful LLM Architectures: The Hidden Cost You're Ignoring](https://www.linkedin.com/in/anishroychowdhury/)

The companion article provides a detailed, non-code walkthrough of these concepts with business-oriented cost analysis.

---

## 📚 References

1. OpenAI API Pricing — [developers.openai.com](https://developers.openai.com/api/docs/pricing/)
2. Anthropic Claude Pricing — [anthropic.com/pricing](https://anthropic.com/pricing)
3. Ollama Documentation — [ollama.com](https://ollama.com)
4. Google Gemini API Pricing — [ai.google.dev/pricing](https://ai.google.dev/pricing)
5. "LLM Cost Per Token: A 2026 Guide" — [silicondata.com](https://www.silicondata.com/blog/llm-cost-per-token)
6. "AI API Pricing Comparison 2026" — [intuitionlabs.ai](https://intuitionlabs.ai/articles/ai-api-pricing-comparison-grok-gemini-openai-claude)

---

## 👤 Author

**Dr. Anish Roychowdhury**  
AI Educator & Practitioner | Published Poet (*Gin and Ginger*)

- LinkedIn: [linkedin.com/in/anishroychowdhury](https://www.linkedin.com/in/anishroychowdhury/)
- GitHub: [github.com/anishroychowdhury](https://github.com/anishroychowdhury)

---

## 📄 License

MIT License. See [LICENSE](LICENSE) for details.
