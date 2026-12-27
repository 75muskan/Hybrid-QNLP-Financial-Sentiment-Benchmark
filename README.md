Hybrid-QNLP-Financial-Sentiment-Benchmark

Parameter-Efficient Financial Sentiment Analysis using Hybrid Quantum-Classical NLP (lambeq, PennyLane, and PyTorch) on the real-world Financial PhraseBank dataset.
Overview

Large-scale classical Natural Language Processing (NLP) models require substantial memory and computational power due to dense parameterization. This repository presents a Hybrid Quantum-Classical NLP (QNLP) pipeline that maps grammatical structures of real-world financial headlines into Parameterized Quantum Circuits (PQCs) using the DisCoCat (Distributional Compositional Categorical) framework.
Using lambeq, PennyLane, and PyTorch, we benchmark a compositional quantum classifier against a classical neural network baseline on the real-world Financial PhraseBank dataset.

Key Research Findings

• 94.3% Parameter Reduction: The Hybrid QNLP architecture requires only 76 trainable parameters compared to 1,329 parameters in the classical PyTorch baseline (~17.5x compression).
• NISQ-Compatible Syntactic Filtering: Sentences from the Financial PhraseBank (100% annotator agreement) are filtered to 4 ≤ L ≤ 7 tokens to ensure tractable statevector simulation on Noisy Intermediate-Scale Quantum (NISQ) backends.
• Expressivity vs. Compression Trade-off: While the single-layer (n_layers=1) IQP ansatz achieves 40.00% test accuracy (compared to 60.00% for the denser classical baseline), it demonstrates significant parameter efficiency in low-data regimes.

Benchmark Results


Model Architecture	Trainable Parameters	Test Accuracy (%)
Hybrid QNLP (lambeq + PennyLane)
	76	40.00%
Classical NLP (PyTorch Baseline)
	1,329	60.00%

Benchmark ResultsExport to Sheets

Methodology & Quantum Circuit Compilation

1. Syntactic Parsing (BobcatParser): Financial headlines are parsed into pregroup grammar string diagrams, and topological "cups" are removed via diagram rewriting rules.
2. Quantum Circuit Ansatz (IQPAnsatz): NOUN, SENTENCE, and PREPOSITIONAL_PHRASE atomic types are mapped to q = 1 qubit each (\(n_{\text{layers}} = 1\)) using Hadamard (H) and parameterized diagonal multi-qubit rotations (\(R_z(\theta)\)).
3. Hybrid Optimization: Quantum circuits are simulated via PennyLane and trained end-to-end as differentiable PyTorch modules using AdamW (η = 0.05, Binary Cross-Entropy loss, 40 epochs).

Repository Structure

Show Code
Download diagram SVG

How to Run

1. Open Hybrid_QNLP_Financial_Benchmark.ipynb directly in Google Colab.
2. Install the required dependencies:bash
pip install lambeq pennylane torch datasets matplotlib
Use code with caution.
3. Run all cells sequentially to load the Financial PhraseBank dataset, compile the DisCoCat quantum circuits, train both models, and reproduce the benchmark plots.

Citation

If you find this code or technical report useful in your research, please cite:
bibtex
@techreport{verma2026qnlp,
  author      = {Muskan Verma},
  title       = {Parameter-Efficient Financial Sentiment Analysis Using Hybrid Quantum-Classical Natural Language Processing},
  institution = {Department of Artificial Intelligence and Machine Learning},
  year        = {2026},
  note        = {Available at: YOUR_ZENODO_DOI_LINK}
}
Use code with caution.

Author

Muskan Verma
B.Tech Undergraduate Researcher (AI & Machine Learning)
GitHub: github.com/75muskan | Email: muskan.verma.v25@gmail.com
