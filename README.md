# CCADMACL Exercises — SY 2026–2027

**Student:** Ken Ira Talingting  
**Section:** COM242  
**Course:** CCADMACL  
**School Year:** 2026–2027

This public repository contains my completed exercise notebooks for CCADMACL. All notebooks are saved with their executed outputs (tables, metrics, and plots).

## Submission files (Exercises 3–5)

The assignment-tab filename format is `Talingting_COM242_SY26-27_CCADMACL_Exercises.ipynb`. The exercise number is appended to each submission copy so all three exercises have distinct files:

| Exercise | Submission file |
|---|---|
| 3 | [Talingting_COM242_SY26-27_CCADMACL_Exercises_3.ipynb](Talingting_COM242_SY26-27_CCADMACL_Exercises_3.ipynb) |
| 4 | [Talingting_COM242_SY26-27_CCADMACL_Exercises_4.ipynb](Talingting_COM242_SY26-27_CCADMACL_Exercises_4.ipynb) |
| 5 | [Talingting_COM242_SY26-27_CCADMACL_Exercises_5.ipynb](Talingting_COM242_SY26-27_CCADMACL_Exercises_5.ipynb) |

The earlier unnumbered `Talingting_COM242_SY26-27_CCADMACL_Exercises.ipynb` copy of Exercise 3 is retained at the root so the link shared earlier keeps working.

## Exercises

| # | Notebook | Topic |
|---|---|---|
| 1 | [Exercise_1_Talingting_COM242.ipynb](Exercise_1/Exercise_1_Talingting_COM242.ipynb) | Generative vs. Discriminative Models |
| 2 | [Exercise_2_Talingting_COM242.ipynb](Exercise_2/Exercise_2_Talingting_COM242.ipynb) | Feature Selection |
| 3 | [Exercise_3_Talingting_COM242.ipynb](Exercise_3/Exercise_3_Talingting_COM242.ipynb) | Feature Engineering for Unsupervised Learning |
| 4 | [Exercise_4_Talingting_COM242.ipynb](Exercise_4/Exercise_4_Talingting_COM242.ipynb) | Introduction to Unsupervised Learning |
| 5 | [Exercise_5_Talingting_COM242.ipynb](Exercise_5/Exercise_5_Talingting_COM242.ipynb) | Clustering Algorithms: Hierarchical, K-Means, and DBSCAN |

## Repository structure

```text
Talingting_COM242_SY26-27_CCADMACL_Exercises/
├── README.md
├── Talingting_COM242_SY26-27_CCADMACL_Exercises_3.ipynb
├── Talingting_COM242_SY26-27_CCADMACL_Exercises_4.ipynb
├── Talingting_COM242_SY26-27_CCADMACL_Exercises_5.ipynb
├── Talingting_COM242_SY26-27_CCADMACL_Exercises.ipynb
├── Exercise_1/
│   └── Exercise_1_Talingting_COM242.ipynb
├── Exercise_2/
│   └── Exercise_2_Talingting_COM242.ipynb
├── Exercise_3/
│   ├── Exercise_3_Talingting_COM242.ipynb
│   └── ex3_output/
│       ├── ex3_final_clusters.csv
│       ├── ex3_part1_numeric.csv
│       ├── ex3_part2_item_map.csv
│       ├── ex3_part2_mapped.csv
│       ├── ex3_part3_encoded.csv
│       ├── ex3_part4_orders.csv
│       ├── ex3_part5_customers.csv
│       ├── ex3_part6_scaled.csv
│       └── ex3_part7_pca.csv
├── Exercise_4/
│   └── Exercise_4_Talingting_COM242.ipynb
└── Exercise_5/
    └── Exercise_5_Talingting_COM242.ipynb
```

## Exercise 3 — required output files

Exercise 3 saves one CSV after every part inside `Exercise_3/ex3_output/`:

| Part | File | Contents |
|---|---|---|
| 1 | `ex3_part1_numeric.csv` | Order lines with the new `UnitPrice` and `LineMargin` ratio features |
| 2 | `ex3_part2_mapped.csv` | Line data with `ProductCode`, `ItemCode`, and `ShipSpeed` |
| 2 | `ex3_part2_item_map.csv` | The item-code map (`Code` → `Number`) |
| 3 | `ex3_part3_encoded.csv` | One-hot `Segment` columns and frequency-encoded `StateFreq` |
| 4 | `ex3_part4_orders.csv` | One row per order, with `OrderSales` and `GapDays` |
| 5 | `ex3_part5_customers.csv` | One row per customer (793 rows) with all rollup features |
| 6 | `ex3_part6_scaled.csv` | Standardized customer feature matrix (15 features) |
| 7 | `ex3_part7_pca.csv` | PCA-compressed customer matrix (8 components, 84.2% variance kept) |
| Model | `ex3_final_clusters.csv` | Final customer table with `Cluster` and `MainSegment` |

## Notes

- All five notebooks were executed from top to bottom with no errors; the outputs are embedded in each `.ipynb`.
- Each notebook downloads its dataset automatically with `kagglehub`, so no local data files are required.
- The complete Exercise 3 output folder is included alongside its notebook.
