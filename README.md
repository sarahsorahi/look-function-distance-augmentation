## Experimental Pipeline

This project investigates how distance-aware synthetic data augmentation affects the classification of the discourse function of the word *look*.

The experiment follows a strictly split-aware and leakage-free pipeline.

### 1. Data Splitting (Real Data Only)

- The original dataset contains both real and synthetic examples.
- Only **real examples** are used to create evaluation splits.
- We create **5 repeated stratified 80/20 train–test splits** based on the `function` label.
- Test sets are **real-only** and remain fixed across all conditions.

Output per split:
- `real_train.csv`
- `real_test.csv`

---

### 2. Training Embeddings (Training Set Only)

- Embeddings are computed **only for the training set** of each split.
- Training data includes:
  - real training examples
  - synthetic training examples (never test data)
- Test data is **never used** for embedding computation or distance estimation.

For each split, we generate:
- `train_embeddings.npy`
- `train_metadata.csv`

The metadata file aligns with the embeddings and includes:
- `sample` (text)
- `function` (label)
- `source` (real / synthetic)

---

### 3. Distance Computation (Split-wise)

- Cosine distance is computed **per split**, using:
  - synthetic training embeddings
  - real training embeddings from the same split
- For each synthetic example, we compute the **minimum cosine distance** to the real training set.
- Test data is never involved in distance computation.

Output per split:
- `train_synthetic_with_cosine_dist.csv`

---

### 4. Distance-based Augmentation Conditions

Using the split-specific distance values, we construct six training conditions:

1. **REAL_ONLY**
2. **REAL_PLUS_NEAR**
3. **REAL_PLUS_MIDDLE**
4. **REAL_PLUS_FAR**
5. **REAL_PLUS_RANDOM**
6. **REAL_PLUS_DISTANCE_BALANCED**

All conditions:
- share the same real training data
- differ only in the synthetic examples added
- are evaluated on the same real-only test set

---

### 5. Model Training and Evaluation

- A single classifier is trained per split and condition.
- The target is the `function` label.
- Evaluation is performed **exclusively on real test data**.
- Final results are reported as mean ± variance across the 5 splits.

---

### Key Methodological Principles

- No test leakage at any stage
- Distance is defined in embedding space, independently of labels
- Synthetic data is used only during training
- All comparisons are made on identical real test sets
