<div align="center">

# Hi, I'm Elham 👋
### *3rd-Year Undergraduate AI Researcher | Classical ML, Deep Learning, Transformer Systems & Computational Oncology*

[![GitHub followers](https://img.shields.io/github/followers/elham715?style=for-the-badge&logo=github&color=24292e)](https://github.com/elham715)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://linkedin.com)
[![Email](https://img.shields.io/badge/Email-elham4ml.ai@gmail.com-EA4335?style=for-the-badge&logo=gmail)](mailto:elham4ml.ai@gmail.com)

```
"What I cannot create, I do not understand." — Richard Feynman
```

</div>

---

### 👋 Who I Am & What I'm Learning

> **Current Phase:** *I am a 3rd-year undergraduate student who has studied the theoretical foundations of machine learning, deep architectures, and molecular biology. I am focused on strengthening my mastery through rigorous **project-based learning**, first-principles paper reproductions, and real clinical validation. Below is my complete stack — what I have built, what I am actively building, and my structured roadmap ahead.*

Instead of treating AI as a black-box wrapper, I learn by **deriving algorithms from scratch, testing falsifiable hypotheses, auditing failure modes, and verifying mathematical invariants** — from analytical gradients and PyTorch tensor mechanics up to clinical cancer genomics.

**🎯 Currently Deepening Mastery In:**
- **Foundation Model & LLM Internals:** Modern Transformer blocks (RoPE, GQA, RMSNorm, SwiGLU), PEFT (`LoRA` / `QLoRA` / `Soft MixLoRA`), KV-cache inference physics, and alignment (`DPO`, `GRPO`).
- **Translational Cancer ML & Statistics:** Zero-leakage cross-domain transfer, survival modeling (Cox PH, Kaplan-Meier, nested CV), multi-omics, and single-cell transcriptomics.
- **Mechanistically Constrained Bio-AI:** Embedding biological priors (co-expression conservation, metabolic topology, anatomical attention masks, stoichiometry verifiers) directly into neural architectures.
- **Core Math & Systems:** Linear algebra, probability/statistics, convex & non-convex optimization, and clean PyTorch engineering (**101 verified unit tests** across all repositories).

---

### 📊 1. Classical Machine Learning & Statistical Modeling

| Category | Skills, Algorithms & Knowledge | Applied In & Upcoming Projects |
|---|---|---|
| **Linear & Regularized Models** | Linear/Logistic Regression, Lasso ($L_1$), Ridge ($L_2$), Elastic Net ($L_1 + L_2$), SVM, Conservation Penalty Weighting (`penalty.factor`) | Applied in [`platinum-response-transfer-learning`](https://github.com/elham715/platinum-response-transfer-learning) *(dedicated classical ML benchmark repo will be uploaded)* |
| **Tree-Based & Boosted Ensembles** | Decision Trees, Random Forests, Extra Trees, Gradient Boosting (`XGBoost`, `LightGBM`, `CatBoost`), Feature Importance, Stability Selection & OOF Stacking | Applied in HGSOC pathway survival (`p = 0.00033`) *(focused application GitHub project will be uploaded)* |
| **Unsupervised Learning & Clustering** | Cross-Domain Co-Expression Conservation, PCA, UMAP, t-SNE, K-Means, Hierarchical / Agglomerative Clustering, DBSCAN, Floyd-Warshall Graph SPD | Applied in [`platinum-response-transfer-learning`](https://github.com/elham715/platinum-response-transfer-learning) & [`biopath-reaction-transformer`](https://github.com/elham715/biopath-reaction-transformer) *(focused unsupervised GitHub project will be uploaded)* |
| **Survival & Clinical Statistics** | Kaplan-Meier Log-Rank, Univariate & Multivariable Cox PH, IPCW Time-Dependent ROC AUC | Applied in [`platinum-response-transfer-learning`](https://github.com/elham715/platinum-response-transfer-learning) (TCGA-OV $N=419$, External `GSE26712` $N=185$) |
| **Validation & Statistical Rigor** | Leak-Free Nested & 20-Repeat 5-Fold CV, Fisher's Exact Test, Kruskal-Wallis, Mann-Whitney U, Cohen's $d$, McNemar's Test | Applied in [`platinum-response-transfer-learning`](https://github.com/elham715/platinum-response-transfer-learning) & [`BioPath-SLM`](https://github.com/elham715/BioPath-SLM) |

---

### 🧠 2. Deep Learning & Neural Architectures

| Category | Architectures & Algorithms | Repositories & Highlights |
|---|---|---|
| **Recurrent & Sequence Models** | Elman Simple Recurrent Network (Pure NumPy, manual BPTT, analytical gradcheck $\le 6.93 \times 10^{-11}$), LSTM (Constant Error Carousel), BiLSTM + Additive Attention | [`first-principles-ai-lab`](https://github.com/elham715/first-principles-ai-lab) • `biomedical-sequence-lab` *(upcoming)* |
| **Convolutional & Signal CNNs** | ResNets, 2D Log-Mel Spectrogram ConvNet (COPD acoustic classification), ShallowConvNet (64-ch EEG motor imagery, Schirrmeister et al.), Grad-CAM Explainability | `biomedical-cnn-lab` *(upcoming)* |
| **Domain Adaptation & Adversarial ML** | Domain-Adversarial Neural Networks (DANN) with Gradient Reversal Layer (GRL), Label-Shift Failure Analysis & Multi-Seed Ensembling | [`platinum-response-transfer-learning`](https://github.com/elham715/platinum-response-transfer-learning) |
| **Graph & Multimodal Deep Learning** | Graphormer Geodesic Spatial-Bias Attention, Bi-Modal Cross-Attention, 1D Enformer Downsampling Stem | [`biopath-reaction-transformer`](https://github.com/elham715/biopath-reaction-transformer) • [`cross-attention-drug-synergy`](https://github.com/elham715/cross-attention-drug-synergy) |

---

### ⚡ 3. Transformer Architecture, LLM Systems & Post-Training Projects

#### A. [`llm-engineering-lab`](https://github.com/elham715/llm-engineering-lab) — 7 Modern LLM Engines from Scratch in Pure PyTorch
[![Tests](https://img.shields.io/badge/Tests-21%2F21%20Passing-brightgreen.svg)](https://github.com/elham715/llm-engineering-lab) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

| # | Engine | Transformer & Systems Core | Verification |
|---|---|---|:---:|
| **01** | [`01_gpt2_from_scratch/`](https://github.com/elham715/llm-engineering-lab/tree/main/01_gpt2_from_scratch) | **Full GPT-2 (124M)**: Causal MHA, OpenAI `Conv1D` weight transfer, weight tying, Top-K/Top-p nucleus sampling. | [test_model.py](https://github.com/elham715/llm-engineering-lab/blob/main/01_gpt2_from_scratch/test_model.py) 🟢 |
| **02** | [`02_chronosteer_studio/`](https://github.com/elham715/llm-engineering-lab/tree/main/02_chronosteer_studio) | **ChronoSteer Studio**: Real-time interpretability UI (`bfloat16` + WebSockets), dynamic KV time-travel rewind, Layer-6 contrastive steering. | Live GUI 🟢 |
| **03** | [`03_bpe_tokenizer/`](https://github.com/elham715/llm-engineering-lab/tree/main/03_bpe_tokenizer) | **Byte-Level BPE**: 256-byte UTF-8 base vocab, iterative pair merging, regex pre-tokenization, zero `<unk>` round-trip on Bengali & bio sequences. | [test_bpe.py](https://github.com/elham715/llm-engineering-lab/blob/main/03_bpe_tokenizer/test_bpe.py) 🟢 |
| **04** | [`04_modern_architecture_gqa_rope/`](https://github.com/elham715/llm-engineering-lab/tree/main/04_modern_architecture_gqa_rope) | **LLaMA-3 / Mistral Backbone**: RoPE 2D complex rotation, scale-invariant RMSNorm, SwiGLU gating ($\lfloor \frac{8}{3}d \rfloor$), GQA zero-copy broadcasting. | 6/6 Passing 🟢 |
| **05** | [`05_lora_peft_from_scratch/`](https://github.com/elham715/llm-engineering-lab/tree/main/05_lora_peft_from_scratch) | **LoRA & QLoRA NF4**: $W_0 + \frac{\alpha}{r}(BA)$ with $B=0$, $O(r)$ associative contraction $(x A^T)B^T$, zero-latency merging, 16-quantile NF4. | 6/6 Passing 🟢 |
| **06** | [`06_preference_optimization_dpo/`](https://github.com/elham715/llm-engineering-lab/tree/main/06_preference_optimization_dpo) | **Direct Preference Optimization (DPO)**: Closed-form Bradley-Terry loss, analytical $Z(x)$ cancellation, target shift & prompt masking (`-100`). | 5/5 Passing 🟢 |
| **07** | [`07_inference_kvcache_speculative_decoding/`](https://github.com/elham715/llm-engineering-lab/tree/main/07_inference_kvcache_speculative_decoding) | **High-Throughput Inference**: Zero-reallocation static KV cache + Leviathan/Chen Speculative Decoding ($2\times\text{–}3\times$ speedup, exact distribution). | 4/4 Passing 🟢 |

#### B. [`BioPath-SLM`](https://github.com/elham715/BioPath-SLM) — Mechanistically Constrained Transformer on `Llama-3.2-3B`
[![Module Tests](https://img.shields.io/badge/Module%20Tests-17%2F17%20Passing-brightgreen.svg)](https://github.com/elham715/BioPath-SLM)

* Grafts a **Topological Bio-Encoder** ($S^1$ Cyclic Fourier Harmonics + 2D `TreeDAGGPS`, zero-init `W_graft`), **4D Anatomical Attention Mask** (`M_tissue`), **Soft MixLoRA (`Topo-LoRA`)** across all 196 `Llama-3.2-3B` projections (`1.15%` trainable), and a **Deterministic 4-Law Stoichiometry & Thermodynamics Verifier** over a leak-free 3,120-row dataset and 124 held-out multi-organ perturbation tests.

---

### 🧬 4. Cancer Biology & Computational Oncology Projects

```
┌──────────────────────────────────────┬────────────────────────────────────────────────┬───────────┐
│ Repository                           │ Cancer Biology & ML Core                       │ Tests     │
├──────────────────────────────────────┼────────────────────────────────────────────────┼───────────┤
│ platinum-response-transfer-learning  │ HGSOC 50-Gene Conservation, GEO & Single-Cell  │  8 /  8 🟢│
│ oncogenic-attention-disruption       │ Meta ESM-2 Attention & EGFR C797S (PDB 2J6M)   │  9 /  9 🟢│
│ cross-attention-drug-synergy         │ SMILES × 128 Hallmark Cancer Genes (GDSC)      │ 12 / 12 🟢│
│ promoter-variant-transformer         │ RoPE Enformer TERT Promoter ISM (C228T/C250T)  │ 11 / 11 🟢│
│ biopath-reaction-transformer         │ Graphormer SPD Attention & IDH1 R132H 2-HG     │  8 /  8 🟢│
└──────────────────────────────────────┴────────────────────────────────────────────────┴───────────┘
```

1. **🩺 [Cross-Domain Co-Expression Conservation for Ovarian Platinum Response](https://github.com/elham715/platinum-response-transfer-learning)**
   * **Zero-Leakage Unsupervised Conservation ($r \ge 0.55$):** Filtered 1,002 DDR genes (Reactome + KEGG + Hallmark) strictly blind to survival via canonical ovarian DDR enrichment ($\text{OR} = 3.02, p = 7.89 \times 10^{-5}$), purging **92% of stromal confounders**.
   * **5-Way Independent Validation (Zero Retraining):** Frozen 50-gene CCLE Cisplatin Lasso weights stratify **TCGA-OV** ($N=419$, PFI $p = 0.037$, OS $p = 0.034$), replicate strongly on external hospital cohort **`GSE26712`** ($N=185$, Affymetrix; Log-Rank **$p = 0.00623$**, Continuous Cox $p = 0.0087$, **Multivariable Cox adjusted for surgical debulking $\text{HR} = 0.628, p = 0.0093$**), transfer zero-shot to **CTRPv2 Carboplatin** ($N=458$, $r = 0.3055, p = 2.38 \times 10^{-11}$), and localize to **Malignant Epithelial Cells** in **`GSE146026`** single-cell RNA-seq (9,609 cells, $p = 4.68 \times 10^{-198}$, **Cohen's $d = +0.841$**).
   * **Ablations:** Proves convex Lasso outperforms 4,600-parameter PyTorch DANN ($p = 0.410$–$0.422$, biological label-shift over-alignment), confirms RNA dominance over RPPA proteomics ($N=293$), and documents the 2-color Cy3/Cy5 array boundary (`GSE32062`, $p = 0.631$).

2. **🔬 [Mechanistic Attention Disruption in Oncogenic Kinases](https://github.com/elham715/oncogenic-attention-disruption)**
   * Proves Meta's ESM-2 autonomously detects Osimertinib resistance mutation **EGFR C797S** as the **#2 top disrupted residue** ($\text{ADI} = 9.3 \times 10^{-5}$) and **Met793** as **#3**, aligning with crystal structure **PDB `2J6M`** ($r_s = 0.4464$ across 306 $C_\alpha$ atoms) without 3D training labels.

3. **💊 [Bi-Modal Cross-Attention for Anticancer Drug Sensitivity](https://github.com/elham715/cross-attention-drug-synergy)**
   * Fuses small-molecule SMILES with 128 hallmark cancer genes across 8 oncogenic pathways (`RTK_EGFR`, `PI3K_AKT_MTOR`, `DNA_DAMAGE_REPAIR`, etc.), achieving test Spearman $\rho = 0.3123$ across GDSC cell lines in 90.8s CPU training.

4. **🧬 [RoPE Enformer for Non-Coding Cancer Driver Mutations](https://github.com/elham715/promoter-variant-transformer)**
   * Models the 512 bp human *TERT* promoter with RoPE and $4\times$ Enformer stem; evaluates all 1,536 single-nucleotide mutations (ISM), capturing de novo `GGAA` GABP/ETS motif creation at hotspots **`C228T`** and **`C250T`**.

5. **⚡ [Graphormer SPD Attention for Oncogenic Metabolic Shunts](https://github.com/elham715/biopath-reaction-transformer)**
   * Injects Floyd-Warshall Shortest-Path Distance (SPD) bias into Multi-Head Attention across 25 metabolites and 16 enzymes, achieving $\rho = 0.9453$ on primary flux and capturing the **$1.81\times$ D-2-HG surge** in *IDH1* $R132H$.

6. **🩺 Biomedical Vision & Sequence Labs *(Private / Upcoming)***
   * COPD stethoscope Log-Mel Spectrogram ConvNet + Grad-CAM, 64-channel EEG ShallowConvNet, and BiLSTM-Attention oncolytic peptide predictor.

---

### 🔬 5. Seminal Research Paper Reproductions (Across 6 Milestone Groups)
*Primary Repository: [**`first-principles-ai-lab`**](https://github.com/elham715/first-principles-ai-lab) (`15/15` tests passing across `00`–`06`) • Unified PyTorch Engines in [**`llm-engineering-lab`**](https://github.com/elham715/llm-engineering-lab) & [**`BioPath-SLM`**](https://github.com/elham715/BioPath-SLM)*

* **Group 01 — Sequence Foundations** — *Completed & Verified* 🟢 (`first-principles-ai-lab/01_sequence_foundations`)
  * **Elman (1990)** *"Finding Structure in Time"* (Pure NumPy SRN, manual BPTT, gradcheck $\le 6.93 \times 10^{-11}$) + **Hochreiter & Schmidhuber (1997)** *LSTM* + **Sutskever et al. (2014)** *Seq2Seq* + **Bahdanau et al. (2014)** *Additive Attention* — *Completed & Verified* 🟢
* **Group 02 — Modern Transformer Core (6 Papers Unified)** — *Completed & Verified* 🟢 (`02_transformer_core` & `llm-engineering-lab`)
  * **Vaswani et al. (2017)** *Attention* + **Radford et al. (2019)** *GPT-2* + **Zhang & Sennrich (2019)** *RMSNorm* (`float64` gradcheck) + **Shazeer (2020)** *SwiGLU* + **Su et al. (2021)** *RoPE 2D Rotations* + **Ainslie et al. (2023)** *GQA* — *Completed & Verified* 🟢
* **Group 03 — Residual Highway & Gradient Stability (4 Papers)** — *Completed & Verified* 🟢 (`03_residual_stream`)
  * **He et al. (2015, 2016)** *ResNet & Identity Mappings* + **Veit et al. (2016)** *Shallow Ensemble Lesion Proof* + **Xiong et al. (2020)** *Pre-LN vs Post-LN Gradient Analysis* + **Wang et al. (2022)** *DeepNet ($\alpha = (2N)^{1/4}$)* — *Completed & Verified* 🟢
* **Group 04 — Parameter-Efficient Fine-Tuning & Adapters** — *3/4 Verified* 🟢 (`04_peft_lora`, `llm-engineering-lab`, `BioPath-SLM`)
  * **Hu et al. (2021)** *LoRA ($\Delta W = BA$, step-0 identity & lossless merge)* + **Zhang et al. (2023)** *Zero-Init Gated Attention Adapter* + **Li et al. (2024)** *Soft MixLoRA* — *Completed & Verified* 🟢
  * **Pfeiffer et al. (2021)** *AdapterFusion* — *Planned* ⚪
* **Group 05 — Alignment, Scaling & Reasoning** — *Core Alignment Verified* 🟢 (`05_alignment_dpo`, `llm-engineering-lab`, `BioPath-SLM`)
  * **Rafailov et al. (2023)** *Direct Preference Optimization (DPO)* (exact $\ln 2$ step-0 loss, prompt masking, `100%` toy alignment) — *Completed & Verified* 🟢
  * **Wei et al. (2022)** *CoT* + **Hoffmann et al. (2022)** *Chinchilla* + **Zhou et al. (2023)** *LIMA* — *Planned* ⚪
* **Group 06 — High-Throughput Inference Systems** — *2/3 Verified* 🟢 (`06_inference_systems` & `llm-engineering-lab`)
  * **Dao et al. (2022)** *Tiled Online-Softmax FlashAttention* (exact SDPA match, `max_err = 9.54e-07`) + **Paged Block KV-Cache** + **Leviathan et al. (2022)** *Speculative Decoding* (`100%` identical-draft acceptance) — *Completed & Verified* 🟢
  * **Sheng et al. (2023)** *FlexGen* — *Planned* ⚪

---

### 🗺️ 6. Full-Stack Research Roadmap (Done → Active → Planned)

| Status | Repository / Track | Scope & Milestone |
|:---:|---|---|
| **🟢 Done** | [`platinum-response-transfer-learning`](https://github.com/elham715/platinum-response-transfer-learning) | 50-gene HGSOC platinum-response transfer learning — 5-way validated (TCGA, `GSE26712`, Carboplatin, Single-Cell, `8/8` tests). |
| **🟢 Done** | [`llm-engineering-lab`](https://github.com/elham715/llm-engineering-lab) | 7 modern LLM engines from scratch in pure PyTorch (`GPT-2`, `BPE`, `RoPE/GQA/SwiGLU`, `LoRA/NF4`, `DPO`, `Speculative Decoding`, `21/21` tests). |
| **🟢 Done** | [`first-principles-ai-lab`](https://github.com/elham715/first-principles-ai-lab) | All 7 foundational modules (`00`–`06`) complete: Sequence models, Transformer Core, Residual Dynamics, LoRA/MixLoRA, DPO, Paged KV & FlashAttention/Speculative Decoding (`15/15` tests). |
| **🟢 Done** | [`oncogenic-attention-disruption`](https://github.com/elham715/oncogenic-attention-disruption) • [`cross-attention-drug-synergy`](https://github.com/elham715/cross-attention-drug-synergy) • [`promoter-variant-transformer`](https://github.com/elham715/promoter-variant-transformer) • [`biopath-reaction-transformer`](https://github.com/elham715/biopath-reaction-transformer) | 4 verified Bio-ML & Genomic Transformer labs (`40/40` combined unit tests passing on CPU). |
| **🟡 Active** | [`BioPath-SLM`](https://github.com/elham715/BioPath-SLM) | v1 complete (`17/17` module tests, SFT/DPO/GRPO on Colab L4); **Part E (`v2`) in progress** (live KV-cache 4D mask decode, 3-seed ablations, McNemar's test). |
| **🔵 Planned** | **CUDA / Triton Kernels & Classical ML Benchmark Labs** | Custom GPU FlashAttention kernels, dedicated Classical ML / Unsupervised benchmark repos, and bridging pathway-topology encoders with multi-omics clinical drug response. |

---

### 🛠️ 7. Tools, Frameworks & Engineering Stack

<div align="center">

| Stack Layer | Tools, Libraries & Platforms |
|---|---|
| **Languages** | Python 3.10+, R, Bash / Zsh, SQL, LaTeX, Markdown |
| **Deep Learning & LLMs** | PyTorch, Hugging Face `transformers`, Custom `nn.Module` / Autograd, `bfloat16` / NF4 Quantization, CUDA / Colab L4 |
| **Classical ML & Statistics** | `scikit-learn`, `lifelines`, `scipy.stats`, `statsmodels`, R (`glmnet`, `survival`, `survminer`, `timeROC`, `randomForest`) |
| **Bioinformatics & Genomics** | `BioPython`, NCBI GEO / TCGA / CCLE / GDSC2 / CTRPv2, MSigDB (Reactome / KEGG / Hallmark), 10x Single-Cell RNA-seq, PDB 3D Structures |
| **Data, Visualization & Web** | `NumPy`, `pandas`, `matplotlib`, `seaborn`, `Starlette`, `WebSockets` |
| **Engineering & Testing** | `pytest` (101 verified unit tests), Analytical `gradcheck`, `Git` / GitHub, Linux / macOS CLI, Jupyter |

</div>

---

<div align="center">

<!-- GitHub Streak Card -->
<img src="https://github-readme-streak-stats.herokuapp.com/?user=elham715&theme=tokyonight&hide_border=true" width="49%" />

<!-- Top Languages Card -->
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=elham715&layout=compact&theme=tokyonight&hide_border=true" width="49%" />

</div>
