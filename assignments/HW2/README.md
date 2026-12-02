# Assignment 2: Data Streams, Frequent Itemsets & Association Rules

**Course:** Big Data Analytics (Fall 2026 / Semester 4051)  
**Institution:** Shahid Beheshti University (SBU), Faculty of Computer Science & Engineering  
**Student:** [Alireza Jahanbakhsh](https://github.com/Alizjahan) (Student ID: 404422206)  
**Instructor:** Dr. Mahboubeh Riahi  
**Teaching Assistants:** Tara Zare, Ali Behdarnejad  

Language Navigation: **English** | [فارسی](README_FA.md)

---

## Directory Structure

```plaintext
assignments/HW2/
├── BigData_HW2_Streaming.ipynb          # DGIM stream-window counter implementation & evaluation
├── BigData_HW2_AssociationRules.ipynb   # A-Priori, Association Rules & two-pass PCY
├── stream_events.csv                    # Binary stream dataset (12,000 events)
├── market_baskets.csv                   # Market-basket dataset (1,000 baskets, 39 items)
├── README.md                            # English assignment documentation
├── README_FA.md                         # Persian assignment documentation
└── report/
    ├── HW2_BigData_AlirezaJahanbakhsh.pdf  # Theoretical & analytical report (XeLaTeX)
    ├── HW2_BigData_AlirezaJahanbakhsh.tex  # XeLaTeX source code
    └── images/                             # University insignia and figures
```

---

## Part 1: Streaming Analytics with DGIM

Notebook: `BigData_HW2_Streaming.ipynb` | Data: `stream_events.csv`

### Overview
Implements the **Datar–Gionis–Indyk–Motwani (DGIM)** algorithm in `DGIMCounter` with a sliding window of size `N = 512`, maintaining all structural invariants (power-of-two bucket sizes, at most two buckets per size, non-increasing sizes from oldest to newest, and automatic expiration of out-of-window buckets) while streaming `12,000` bits chunk-by-chunk.

### Empirical Results
- **Window `k = 512`:** Exact = `113`, DGIM Estimate = `114.0`, Relative Error = `0.00885` (`0.88%`)
- **Window `k = 128`:** Exact = `32`, DGIM Estimate = `26.0`, Relative Error = `0.18750` (`18.75%`)

---

## Part 2: Frequent Itemsets, Association Rules & PCY

Notebook: `BigData_HW2_AssociationRules.ipynb` | Data: `market_baskets.csv`

### Overview
Implements **A-Priori**, single-consequent **Association Rule Mining** (`min_confidence = 0.6`), and two-pass **PCY** (`N_BUCKETS = 97`, `MIN_SUPPORT = 50`) from scratch over `1,000` baskets and `39` distinct items.

### Key Findings
- **A-Priori Frequent Itemsets (`167` total):** `38` singletons, `78` pairs, `45` triples, and `6` quadruples.
- **Confidence vs. Interest:** High-confidence rules such as `butter, oat_milk -> bottled_water` (`confidence = 0.725`, `interest = -0.001`) demonstrate how high consequent prevalence (`0.726`) inflates confidence despite near-independence.
- **PCY Candidate Pruning:** Out of `741` universe pairs and `703` frequent-singleton pairs before the bitmap, `454` theoretical candidates pass the bitmap (`249` pruned, `35.42%` reduction), with `179` distinct pairs observed in Pass 2 and `78` frequent pairs matching A-Priori identically.

---

## Theoretical Report

Complete step-by-step derivations for Questions 1–4 (Stream Sampling & DGIM, Bloom Filter & Flajolet–Martin, Frequent Itemsets / Maximal / Closed / Association Rules, and PCY trace) are documented in `report/HW2_BigData_AlirezaJahanbakhsh.pdf`.
