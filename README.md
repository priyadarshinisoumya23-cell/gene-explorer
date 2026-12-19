# Gene Explorer 🧬

Travel along a 3D strand of DNA and see how active 24 genes are in 12 kinds of cancer.

**[Open the explorer](https://priyadarshinisoumya23-cell.github.io/gene-explorer/)**

## What you can do

- Scroll along the strand and tap a gene to learn what it does
- Pick a cancer and compare its tumors with normal tissue
- See all 12 cancers side by side for any gene, with the numbers in a table
- Use it on a phone or a computer

## The data

- 6,396 tumors and 640 normal samples from [The Cancer Genome Atlas PanCancer Atlas](https://gdc.cancer.gov/about-data/publications/pancanatlas), downloaded from the [cBioPortal datahub](https://github.com/cBioPortal/datahub)
- Tumor and normal files are both batch-normalized RSEM values from RNA sequencing, converted to log2(value + 1)
- Dots show the median of each group. The table adds the range covering the middle half of the samples.
- Values below 3 are treated as too faint to compare

## Limits

- The normal samples come from tissue next to a tumor, which isn't always the same as tissue from a healthy person
- The chart shows activity, not changes in a gene's spelling
- No statistical tests were run on the differences
- It's for learning, not for medical decisions

## Built with

Three.js, HTML, CSS, JavaScript and Python, with help from Claude.
