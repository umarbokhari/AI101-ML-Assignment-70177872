# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Details |
|---|---|
| **Student Name** | Umar Bokhari |
| **Roll Number** | 70177872 |
| **Section** | BSRAI-A |
| **Course** | Introduction to Artificial Intelligence (AI-101), Fall 2026 |
| **Instructor** | Dr. Muhammad Awais, AI Architect (Department of Intelligent Systems, The University of Lahore) |
| **GitHub Repository** | https://github.com/umarbokhari/AI101-ML-Assignment-70177872 |
| **Graded Tasks (1 per pool)** | `A1`, `B1`, `C1` |
| **Bonus Tasks (all remaining 6)** | `A2`, `A3`, `B2`, `B3`, `C2`, `C3` |
| **Total Tasks Completed** | 9 / 9 tasks with 9 executed notebooks and 9 double-column reports |

---

## Attempted Tasks, Notebooks & Reports

### Graded Tasks (Primary Submission — One per Pool)

| ID | Pool | Task Title | Dataset | Executed Notebook | Two-Page Report PDF |
|---|---|---|---|---|---|
| **A1** | Pool A (Numerical) | Breast Cancer Diagnosis | Breast Cancer Wisconsin (Diagnostic) | [A1_notebook.ipynb](./A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177872_A1_Report.pdf](./A1_Breast_Cancer_Diagnosis/report/70177872_A1_Report.pdf) |
| **B1** | Pool B (Mixed: Num + Text) | Detecting Fraudulent Job Postings | EMSCAD Real or Fake Job Postings | [B1_notebook.ipynb](./B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177872_B1_Report.pdf](./B1_Fake_Job_Postings/report/70177872_B1_Report.pdf) |
| **C1** | Pool C (Seq2Seq) | English-to-Urdu Neural Machine Translation | OPUS-100 (`en-ur`) | [C1_notebook.ipynb](./C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177872_C1_Report.pdf](./C1_English_Urdu_Translation/report/70177872_C1_Report.pdf) |

### Bonus Tasks (All Six Additional Tasks)

| ID | Pool | Task Title | Dataset | Executed Notebook | Two-Page Report PDF |
|---|---|---|---|---|---|
| **A2** | Pool A (Numerical) | Concrete Compressive Strength | UCI Concrete Compressive Strength (ID 165) | [A2_notebook.ipynb](./A2_Concrete_Strength/A2_notebook.ipynb) | [70177872_A2_Report.pdf](./A2_Concrete_Strength/report/70177872_A2_Report.pdf) |
| **A3** | Pool A (Numerical) | Dry Bean Variety Recognition | UCI Dry Bean Dataset (ID 602) | [A3_notebook.ipynb](./A3_Dry_Bean_Varieties/A3_notebook.ipynb) | [70177872_A3_Report.pdf](./A3_Dry_Bean_Varieties/report/70177872_A3_Report.pdf) |
| **B2** | Pool B (Mixed: Num + Text) | Wine Critic-Score Prediction | WineEnthusiast Reviews (`130k`) | [B2_notebook.ipynb](./B2_Wine_Review_Scores/B2_notebook.ipynb) | [70177872_B2_Report.pdf](./B2_Wine_Review_Scores/report/70177872_B2_Report.pdf) |
| **B3** | Pool B (Mixed: Num + Text) | Clothing Review Star Rating | Women's E-Commerce Clothing Reviews | [B3_notebook.ipynb](./B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177872_B3_Report.pdf](./B3_Clothing_Review_Ratings/report/70177872_B3_Report.pdf) |
| **C2** | Pool C (Seq2Seq) | Abstractive News Summarisation | BBC XSum (`EdinburghNLP/xsum`) | [C2_notebook.ipynb](./C2_News_Summarisation/C2_notebook.ipynb) | [70177872_C2_Report.pdf](./C2_News_Summarisation/report/70177872_C2_Report.pdf) |
| **C3** | Pool C (Seq2Seq) | Image Captioning | Flickr8k (`8,091` images, `40,455` captions) | [C3_notebook.ipynb](./C3_Image_Captioning/C3_notebook.ipynb) | [70177872_C3_Report.pdf](./C3_Image_Captioning/report/70177872_C3_Report.pdf) |

---

## Repository Structure

Each task folder follows the exact structure:
```text
<TaskID>_<Task_Name>/
|-- <TaskID>_notebook.ipynb       # Executed top-to-bottom with outputs & seed 42
|-- data/
|   `-- README.md                 # Instructions to download the dataset locally
|-- figures/                      # High-DPI EDA and result plots
`-- report/
    |-- 70177872_<TaskID>_Report.pdf
    `-- source/
        `-- 70177872_<TaskID>_Report.tex
```

Raw datasets (`data/*` except `data/README.md`) and model checkpoints (`> 50 MB`) are excluded via [`.gitignore`](./.gitignore). AI assistance details are documented in [`AI_DISCLOSURE.md`](./AI_DISCLOSURE.md).

---

## Environment & How to Run

1. **Create a Python 3.11 virtual environment** and install dependencies (CUDA-enabled PyTorch recommended for Pool C):
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install --index-url https://download.pytorch.org/whl/cu124 torch torchvision
   pip install -r requirements.txt
   ```
   All notebooks were executed on **Python 3.11.9** with an **NVIDIA GeForce RTX 4050 Laptop GPU (6 GB VRAM)**.

2. **Download datasets** (only needed for Pool B & C3; Pool A, C1, and C2 download automatically via `scikit-learn`, `ucimlrepo`, and Hugging Face `datasets`):
   See each task's `data/README.md` (`B1_Fake_Job_Postings/data/README.md`, `B2_Wine_Review_Scores/data/README.md`, `B3_Clothing_Review_Ratings/data/README.md`, `C3_Image_Captioning/data/README.md`).

3. **Re-run any notebook top-to-bottom**:
   ```powershell
   jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb
   ```
   Fixed random seed `42` is enforced across NumPy, scikit-learn, and PyTorch in every notebook.
