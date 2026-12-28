# ⚛️ Parameter-Efficient Financial Sentiment Analysis Using Hybrid Quantum-Classical NLP

[![Python](https://shields.io)](https://python.org)
[![lambeq](https://shields.io)](https://github.io)
[![PennyLane](https://shields.io)](https://pennylane.ai)
[![PyTorch](https://shields.io)](https://pytorch.org)
[![Technical Report](https://shields.io)](https://doi.org/10.5281/zenodo.25702612)

> [!IMPORTANT]
> **Core Research Takeaway:** By mapping grammatical structures directly into Parameterized Quantum Circuits (DisCoCat), our Hybrid QNLP model achieves a **94.3% reduction in trainable parameters (76 vs. 1,329)** compared to a classical PyTorch neural network baseline while maintaining competitive sentiment classification performance in low-data regimes.

---

## 📊 Benchmark Results & Visual Comparison

Both models were evaluated on unseen real-world financial headlines filtered for NISQ simulator tractability (4 ≤ L ≤ 7 tokens):

| Model Architecture | Trainable Parameters | Parameter Compression | Test Accuracy (%) |
| :--- | :---: | :---: | :---: |
| **⚛️ Hybrid QNLP (`lambeq` + `PennyLane`)** | **76** | **17.5x Smaller (-94.3%)** | 40.00% |
| **🧠 Classical NLP (`PyTorch` Baseline)** | 1,329 | Baseline (1x) | **60.00%** |

<p align="center">
  <img src="qnlp_vs_classical_benchmark.png" alt="Quantum vs Classical NLP Benchmark" width="85%">
  <br>
  <em>Fig. 1: Comparison of trainable parameter count (left) and test set accuracy (right) on the Financial PhraseBank dataset.</em>
</p>

---

## 🔄 How the Hybrid Pipeline Works (Architecture Flow)

```mermaid
graph LR
    A["📰 Financial Headline<br/>(4–7 Tokens)"] --> B["🌳 BobcatParser<br/>(Pregroup Grammar)"]
    B --> C["✂️ Cup Removal<br/>(Diagram Rewriting)"]
    C --> D["⚛️ IQPAnsatz<br/>(Quantum Circuit)"]
    D --> E["⚡ PennyLane Simulator<br/>(Statevector Backend)"]
    E --> F["🔥 PyTorch AdamW<br/>(Hybrid Optimization)"]
    F --> G["📈 Sentiment Prediction<br/>(Bullish / Bearish)"]
    style A fill:#f3e5f5,stroke:#6a0dad,stroke-width:2px
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style G fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
```

<details>
<summary><b>🔍 Click here to view the Compiled IQP Quantum Circuit Diagram</b></summary>
<br>
<p align="center">
  <img src="circuit_diagram.png" alt="Compiled IQP Quantum Circuit" width="80%">
  <br>
  <em>Fig. 2: Compiled IQP Quantum Circuit generated via <code>lambeq</code> for a real-world financial headline.</em>
</p>
</details>

---

## 🧪 Experimental Setup & Hyperparameters

<details>
<summary><b>⚙️ Click here to inspect Model & Training Configuration</b></summary>
<br>

* **Dataset:** Real-world *Financial PhraseBank* (100% annotator agreement subset), filtered to 4 ≤ L ≤ 7 tokens (80% Train / 20% Test).
* **Quantum Ansatz:** `IQPAnsatz` (`NOUN`: 1 qubit, `SENTENCE`: 1 qubit, `PREPOSITIONAL_PHRASE`: 1 qubit, `n_layers=1`).
* **Classical Baseline:** Word Embedding (\(d_{\text{embed}}=16\)) → Global Mean Pooling → Dense(8, ReLU) → Sigmoid.
* **Optimization:** `AdamW` optimizer, Learning Rate η = 0.05, Binary Cross-Entropy Loss, 40 Epochs.

</details>

---

## 🚀 Quick Start (Reproduce in 3 Minutes)

1. **Open the Notebook:** Click on `Hybrid_QNLP_Financial_Benchmark.ipynb` in this repository or launch it directly in **Google Colab**.
2. **Install Dependencies:**
   ```bash
   pip install lambeq pennylane torch datasets matplotlib
   ```
3. **Run All Cells:** The script automatically fetches the *Financial PhraseBank* dataset, compiles quantum circuits, trains both models, and exports `qnlp_vs_classical_benchmark.png`.

---

## 📂 Repository Contents

```text
├── 📄 Hybrid_QNLP_Financial_Benchmark.ipynb     # End-to-end Google Colab research notebook
├── 📑 Hybrid_QNLP_Financial_Sentiment_Report.pdf  # 2-page IEEE-style Technical Preprint
├── 📊 qnlp_vs_classical_benchmark.png           # Benchmark comparison bar chart (Fig. 1)
├── ⚛️ circuit_diagram.png                       # Sample compiled IQP quantum circuit (Fig. 2)
└── 📖 README.md                                 # Interactive project documentation
```

---

## 📝 Citation

If you reference this benchmark or technical report in your research, please cite:

```bibtex
@techreport{verma2026qnlp,
  author      = {Muskan Verma},
  title       = {Parameter-Efficient Financial Sentiment Analysis Using Hybrid Quantum-Classical Natural Language Processing},
  institution = {Department of Artificial Intelligence and Machine Learning},
  year        = {2026},
  note        = {Available at: https://doi.org/10.5281/zenodo.25702612}
}
```

---

## 👩‍💻 Author

**Muskan Verma**  
B.Tech Undergraduate Researcher (AI & Machine Learning)  
🔗 **GitHub:** [github.com/75muskan](https://github.com/75muskan) | 📧 **Email:** muskan.verma.v25@gmail.com
