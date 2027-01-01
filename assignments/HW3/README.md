# Assignment 3: Clustering, BFR & Online Ad Allocation

**Course:** Big Data Analytics (Fall 2026 / Semester 4051)  
**Institution:** Shahid Beheshti University (SBU), Faculty of Computer Science & Engineering  
**Student:** [Alireza Jahanbakhsh](https://github.com/Alizjahan) (Student ID: 404422206)  
**Instructor:** Dr. Mahboobeh Riahi Madvar  
**Teaching Assistants:** Tara Zare, Ali Ramezani  

Language Navigation: **English** | [فارسی](README_FA.md)

---

## Directory Structure

```plaintext
assignments/HW3/
├── HW3_BigData_AlirezaJahanbakhsh.ipynb   # HBData exploration, Greedy vs Generalized Balance & benchmarks
├── README.md                              # English assignment documentation
├── README_FA.md                           # Persian assignment documentation
└── report/
    ├── HW3_BigData_AlirezaJahanbakhsh.pdf # Theoretical & analytical report (XeLaTeX + TikZ)
    ├── HW3_BigData_AlirezaJahanbakhsh.tex # XeLaTeX source code
    └── images/                            # University insignia
```

---

## Practical Implementation: Online Ad Allocation (`HBData`)

Notebook: `HW3_BigData_AlirezaJahanbakhsh.ipynb`

### Overview
Evaluates **Greedy** and **Generalized Balance** on the first `100,000` auction requests of `data_HB_EXP_set_1.csv` and `data_HB_EXP_set_2.csv` (`2` advertisers `HB_1`, `HB_2` with initial budget `10,000` each).

### Key Findings
- **Set 1:** Generalized Balance achieves `13,231.59` total revenue vs. `12,720.26` for Greedy (`+4.02%`), allocating `65,089` requests vs. `61,430` by preserving `HB_2`'s budget.
- **Set 2:** Greedy achieves `10,175.79` vs. `10,054.24` for Generalized Balance (`-1.19%`), demonstrating that neither algorithm dominates on every single non-adversarial sequence when budgets are not exhausted.
- **Scalability:** Both algorithms scale linearly in `O(R * K)` time (`~9.5 ms` for Greedy and `~15.4 ms` for Generalized Balance on `100,000` requests) and support `O(K)`-memory streaming execution.

---

## Theoretical Report

Complete derivations and TikZ dendrograms for Questions 1–4 (Hierarchical Clustering, BFR, Online Matching, and Expected-Revenue Generalized Balance) are in `report/HW3_BigData_AlirezaJahanbakhsh.pdf`.
