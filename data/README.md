# Data

The dataset is **not included** in this repository.

The data comes from Study 4 of the public POPANE dataset.
- Paper: [Behnke et al., 2022](https://doi.org/10.1038/s41597-021-01117-0)
- Download: [POPANE on OSF](https://osf.io/94bpx/)

To run the notebook, place the feature file in this folder as:

```
data/Dataset_Study4.csv
```

Expected format: 166 rows, 19 HRV feature columns (`HRV_MeanNN`, `HRV_SDNN`, ...) and a `Label` column
(-1 = baseline, 110 = neutral, 210 = fear).
