# Interpretable Single-Channel Fetal ECG Extraction using Symbolic KAN

Clean, reproducible implementation for extracting fetal electrocardiogram (fECG) signals from a **single abdominal maternal channel** using **Kolmogorov-Arnold Networks (KAN)** with symbolic white-box equation extraction, evaluated on the PhysioNet Abdominal and Direct Fetal ECG Database (`adfecgdb`: `r01`, `r04`, `r07`, `r08`, `r10`).

## Repository Structure

```text
.
├── notebooks/
│   └── fecg_kan_adfecgdb.ipynb                     # Full clean experiment notebook
├── results/
│   └── adfecgdb_5record_optimal_channel_results.csv # Per-record quantitative metrics
├── figures/
│   ├── fig_multirecord_optimal_benchmark.png        # Statistical comparison (300 DPI)
│   └── fig_all_records_waveforms.png                # Waveforms across 5 subjects (300 DPI)
├── requirements.txt
└── .gitignore
```

## Methodology Pipeline
1. **Bandpass Filtering & Train-Only Optimal Lead Selection**: Applies a 4th-order Butterworth filter (10–65 Hz) and selects the single optimal abdominal channel (`Abdomen_1`–`Abdomen_4`) per subject using only the training segment (first 75% of a 60 s clip) to prevent test leakage (`r01 → Abdomen_4`, `r04 → Abdomen_2`, `r07 → Abdomen_2`, `r08 → Abdomen_4`, `r10 → Abdomen_1`).
2. **Adaptive Maternal Cancellation**: Detects maternal R-peaks on the selected single channel and builds a local median template from the nearest 15 beats.
3. **Physics-Guided Features**: Extracts the maternal-cancelled residual ($x_1$), its temporal derivative ($x_2$), local smoothed envelope ($x_3$), and estimated maternal template ($x_4$).
4. **Models Benchmarked**: Linear Regression, MLP (Black-Box, 1,249 params), Refined KAN (B-Splines, 450 params), and Symbolic KAN (White-Box explicit formula over the bounded library `['x', 'x^2', 'x^3', 'tanh', 'sin', 'cos', 'abs']`).

## Benchmark Results (Mean ± SD across 5 Records)

| Model | Paradigm | RMSE ↓ | ΔSNR (dB) ↑ | Corr ($r$) ↑ | F1-Score ↑ | CPU Time ↓ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Linear | White-Box | 0.6469 ± 0.0806 | +4.49 ± 1.70 | 0.756 ± 0.057 | 97.6 ± 3.8% | 0.26 ms |
| MLP (1,249 params) | Black-Box | **0.4688 ± 0.0580** | **+7.29 ± 1.77** | **0.879 ± 0.027** | 98.4 ± 1.6% | 0.67 ms |
| Refined KAN (Splines) | Grey-Box | 0.4990 ± 0.0746 | +6.77 ± 2.06 | 0.863 ± 0.034 | 96.9 ± 3.1% | 20.85 ms |
| **Symbolic KAN** | **White-Box** | 0.4958 ± **0.0546** | +6.79 ± 1.80 | 0.866 ± **0.023** | **99.0 ± 1.5%** | **0.61 ms** |

## Visual Results

### Multi-Record Benchmark
![Multi-Record Benchmark](figures/fig_multirecord_optimal_benchmark.png)

### Extracted vs. Reference fECG Waveforms
![All Records Waveforms](figures/fig_all_records_waveforms.png)

## Quick Start
Open `notebooks/fecg_kan_adfecgdb.ipynb` in Google Colab or run locally after installing dependencies:

```bash
pip install -r requirements.txt
```

EDF recordings from PhysioNet `adfecgdb` are downloaded automatically when the notebook is executed.
````[cite: 2]

---

**نصيحة أخيرة للظهور الاحترافي:** من الشريط الجانبي الأيمن للمستودع (بجانب **About** اضغط أيقونة الترس ⚙️)، أضف وصفاً قصيراً ووسوم (**Topics**) مثل: `fetal-ecg`, `kolmogorov-arnold-networks`, `symbolic-regression`, `physionet`, `biomedical-signal-processing` — ولو كان المستودع `Private` حالياً، أبقِه خاصاً لحين تسليم الورقة ثم حوّله لـ `Public` وقت النشر.

بعد ما يجهز المستودع، تحب نبدأ مباشرة بكتابة **جداول LaTeX وقسم النتائج والمناقشة** لورقتك البحثية، ونضيف رابط المستودع بفقرة توفر الكود (*Code Availability*)؟
