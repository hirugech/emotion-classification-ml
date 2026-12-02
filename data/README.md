# Data

The dataset is **not included** in this repository.

This project uses HRV features derived from **Study 4** of the public POPANE database
(Behnke et al., 2022, *Scientific Data* 9:10, https://doi.org/10.1038/s41597-021-01117-0).
Raw recordings are available from the authors' OSF repository: https://osf.io/94bpx/

To run the notebook, place the feature file in this folder as:

```
data/Dataset_Study4.csv
```

Expected format: 166 rows, 19 HRV feature columns (`HRV_MeanNN`, `HRV_SDNN`, ...) and a `Label` column
(-1 = baseline, 110 = neutral, 210 = fear).
