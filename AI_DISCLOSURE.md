# AI Use Disclosure

Repository: `AI101-ML-Assignment-70177872`  
Student: **Umar Bokhari** | Roll Number: **70177872** | Section: **BSRAI-A**  
Course: Introduction to Artificial Intelligence (AI-101), The University of Lahore

---

## General Statement (All Nine Tasks: A1, A2, A3, B1, B2, B3, C1, C2, C3)

I used the **Antigravity AI coding assistant** for structuring reproducible scikit-learn/PyTorch pipelines, debugging tensor shapes, dataset loading/download scripts, visualization layouts, and IEEE two-column LaTeX report formatting. The following parts were generated or substantially assisted by AI: notebook boilerplate cells (data preprocessing, `ColumnTransformer` pipelines, PyTorch training loops, evaluation harnesses, and Matplotlib figure generation) and the two-column LaTeX report templates and section drafts across Tasks A1--A3, B1--B3, and C1--C3. I verified this content by executing every notebook end-to-end inside a dedicated Python 3.11.9 virtual environment on local hardware (NVIDIA GeForce RTX 4050 Laptop GPU), inspecting every generated table, metric, confusion matrix, and plot against the assignment specifications, and visually checking all nine compiled PDF reports. All experiments, results, and analysis in this repository were produced and checked locally, and I take full responsibility for this work.

---

## Per-Task Summary

| Task | AI-Assisted Components | Verification Performed |
|---|---|---|
| **A1** (Breast Cancer Diagnosis) | Stratified CV grid search boilerplate, threshold-sweep script, EDA/ROC plots, LaTeX report layout | Executed `A1_notebook.ipynb` end-to-end; verified confusion matrix, CV metrics, and precision/recall tradeoff |
| **A2** (Concrete Strength) | Feature engineering (`water/cement`, `log(age)`), Polynomial/Ridge/GBM/MLP pipelines, residual plots, LaTeX formatting | Executed `A2_notebook.ipynb` end-to-end; verified `with` vs. `without` engineered feature metrics |
| **A3** (Dry Bean Varieties) | 70/15/15 stratified split, class-weighting comparison, PCA (`k=2,4,8,16`) ablation, LaTeX formatting | Executed `A3_notebook.ipynb` end-to-end; verified 7x7 confusion matrix and PCA retention curve |
| **B1** (Fake Job Postings) | `ColumnTransformer` mixed-modality pipeline, validation threshold tuning, modality ablation, LaTeX formatting | Executed `B1_notebook.ipynb` end-to-end; verified PR-AUC, fraud F1, and false-positive examples |
| **B2** (Wine Review Scores) | Exact deduplication prior to splitting, Ridge/SVR/LightGBM pipelines, band MAE analysis, LaTeX formatting | Executed `B2_notebook.ipynb` end-to-end; verified no-leakage split and top positive/negative TF-IDF coefficients |
| **B3** (Clothing Review Ratings) | Leakage guard excluding `Recommended IND`, 5-class vs. 3-class experiments, ordinal MAE, LaTeX formatting | Executed `B3_notebook.ipynb` end-to-end; verified 5x5 confusion matrix and misclassified examples |
| **C1** (English-Urdu NMT) | OPUS-100 multi-stage filter, SentencePiece BPE, BiGRU+Bahdanau model, MarianMT eval, RTL Urdu table rendering, LaTeX formatting | Executed `C1_notebook.ipynb` on RTX 4050 GPU; verified `sacreBLEU`/`chrF`, attention maps, and 10 bilingual examples |
| **C2** (News Summarisation) | XSum SentencePiece+BiGRU model, `t5-small` fine-tuning loop, ROUGE eval, LaTeX formatting | Executed `C2_notebook.ipynb` on RTX 4050 GPU; verified ROUGE scores and manually audited 20 summaries for hallucinations |
| **C3** (Image Captioning) | ResNet-50 feature caching, Merge LSTM vs. Spatial-Attention LSTM, greedy/beam decoding, BLEU-1..4 eval, LaTeX formatting | Executed `C3_notebook.ipynb` on RTX 4050 GPU; verified corpus BLEU, vocabulary diversity, and 6 captioned image examples |
