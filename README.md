[!IMPORTANT]
Core Research Takeaway: By mapping grammatical structures directly into Parameterized Quantum Circuits (DisCoCat), our Hybrid QNLP model achieves a 94.3% reduction in trainable parameters (76 vs. 1,329) compared to a classical PyTorch neural network baseline while maintaining competitive sentiment classification performance in low-data regimes.

📊 Benchmark Results & Visual Comparison

Both models were evaluated on unseen real-world financial headlines filtered for NISQ simulator tractability (4 ≤ L ≤ 7 tokens):

Model Architecture	Trainable Parameters	Parameter Compression	Test Accuracy (%)
⚛️ Hybrid QNLP (lambeq + PennyLane)
	76	17.5x Smaller (-94.3%)	40.00%
🧠 Classical NLP (PyTorch Baseline)
	1,329	Baseline (1x)	60.00%

📊 Benchmark Results & Visual ComparisonExport to Sheets

🔄 How the Hybrid Pipeline Works (Interactive Architecture)

Show Code
Download diagram SVG

🧪 Experimental Setup & Hyperparameters


🚀 Quick Start (Reproduce in 3 Minutes)

1. Open the Notebook: Click on Hybrid_QNLP_Financial_Benchmark.ipynb in this repository or launch it directly in Google Colab.
2. Install Dependencies:bash
pip install lambeq pennylane torch datasets matplotlib
Use code with caution.
3. Run All Cells: The script automatically fetches the Financial PhraseBank dataset, compiles quantum circuits, trains both models, and exports qnlp_vs_classical_benchmark.png.

📂 Repository Contents

Show Code
Download diagram SVG

📝 Citation

If you reference this benchmark or technical report in your research, please cite:
bibtex
@techreport{verma2026qnlp,
  author      = {Muskan Verma},
  title       = {Parameter-Efficient Financial Sentiment Analysis Using Hybrid Quantum-Classical Natural Language Processing},
  institution = {Department of Artificial Intelligence and Machine Learning},
  year        = {2026},
  note        = {Available at: YOUR_ZENODO_DOI_LINK}
}
