# 🧠 AI Hangman — Bayesian Inference & Explainable AI Engine

An interactive **Reverse-Hangman** game where you pick the secret word and an AI agent deduces it using **Bayesian probability updates** combined with real-time natural-language reasoning powered by **Groq (`Llama 3.3 70B`)**.

🚀 **Live Demo:** [YOUR_HANGMAN_STREAMLIT_URL](YOUR_HANGMAN_STREAMLIT_URL)

---

## ✨ Key Features

- **Bayesian Inference Engine:** Computes posterior probabilities \(P(L \mid E) \propto P(E \mid L) \times P(L)\) after every turn by combining an English letter-frequency prior with dynamic word-corpus filtering.
- **Explainable AI Reasoning:** Uses `llama-3.3-70b-versatile` via Groq to generate concise, human-readable explanations of why each letter was selected based on remaining candidates and prior probabilities.
- **Live Posterior Probability Bars:** Visualizes the top 10 candidate letters and their updated posterior probabilities in real time.
- **Categorized 1,000+ Word Corpus:** Supports domain-specific filtering across **Animals, Countries, Science, Food, Technology, and General** vocabularies, with automatic fallback when custom words fall outside the corpus.
- **Turn-by-Turn Strategy Log:** Tracks corpus reductions, Bayesian updates, letter hits/misses, and AI commentary across every turn.

---

## 🏗️ How It Works

```text
Human Word Setter (Length + Category + Yes/No & Position Feedback)
   │
   ▼
Corpus Filter (Eliminates words violating positions or wrong guesses)
   │
   ▼
Bayesian Engine ──► Prior P(L) × Likelihood P(E|L) ──► Posterior P(L|E)
   │
   ├──► Top-10 Posterior Bar Chart (Streamlit UI)
   └──► Groq Llama 3.3 70B ──► 2-Sentence Explainable AI Commentary
```

---

## 🛠️ Tech Stack

- **Frontend & UI:** Streamlit (Custom Retro-Terminal Dark UI, Dynamic SVG Gallows)
- **Statistical Modeling:** Python (`collections.defaultdict`, Bayesian Posterior Updating)
- **LLM Commentary:** Groq API (`llama-3.3-70b-versatile`)

---

## 🚀 Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd AI_HANGMAN
   ```

2. **Install dependencies:**
   ```bash
   pip install streamlit groq
   ```

3. **Set your Groq API key:**
   Add `GROQ_API_KEY="gsk_..."` to `.streamlit/secrets.toml` or export it as an environment variable:
   ```bash
   export GROQ_API_KEY="gsk_..."
   ```

4. **Launch the app:**
   ```bash
   streamlit run app.py
   ```
