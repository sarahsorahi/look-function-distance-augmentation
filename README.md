# look-function-distance-augmentation

## Project Structure

look-function-distance-augmentation/
├── data/
│   └── look_data.csv                # Original data (REAL + synthetic, untouched)
│
├── experiment/
│   ├── splits/                      # Real-only 80/20 splits (5 runs)
│   │   ├── split_1/
│   │   │   ├── real_train.csv
│   │   │   └── real_test.csv
│   │   ├── split_2/
│   │   ├── split_3/
│   │   ├── split_4/
│   │   └── split_5/
│   │
│   ├── synthetic/                   # Synthetic data only (never in test)
│   │   ├── near.csv
│   │   ├── middle.csv
│   │   └── far.csv
│   │
│   ├── conditions/                  # Training conditions per split
│   │   ├── REAL_ONLY/
│   │   ├── REAL_PLUS_NEAR/
│   │   ├── REAL_PLUS_MIDDLE/
│   │   ├── REAL_PLUS_FAR/
│   │   ├── REAL_PLUS_RANDOM/
│   │   └── REAL_PLUS_DISTANCE_BALANCED/
│   │
│   └── results/                     # Evaluation outputs
│       ├── split_1/
│       ├── split_2/
│       ├── split_3/
│       ├── split_4/
│       └── split_5/
│
├── README.md                        # Experiment description & methodology
└── requirements.txt
