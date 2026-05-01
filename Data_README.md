# Data Instructions

This project uses sequential healthcare data for prediction tasks such as heart failure prediction and mortality prediction.

The dataset is not included in this repository.

## Why the Data Is Not Included

Healthcare datasets may contain private or restricted information. You should not upload:

- Protected health information
- Private patient records
- Restricted course datasets
- Hospital or institutional data
- Large processed data files

## Suggested Local Folder

Create this folder on your computer:

```text
data/
```

Place your permitted dataset files inside that folder.

Possible examples:

```text
data/
├── train/
├── val/
├── test/
├── train.pkl
├── val.pkl
└── test.pkl
```

Your exact file names may be different depending on your course or dataset source.

## GitHub Safety

The `.gitignore` file is configured to avoid uploading common data files such as:

```text
*.csv
*.pkl
*.zip
*.pt
*.pth
data/
```

Only share datasets if you have clear permission.
