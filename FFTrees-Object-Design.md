
The goal of this page is to document a proposed set of object designs


# Objects

|Object|Creation Function|
|:------|:-----------|
|FFTrees|`fft_create_fftrees()`|
|fft_definition|`fft_create_definition()`|
|fft_level_stats|`fft_create_level_stats()`|
|fft_outcomes|`fft_create_outcomes()`|

# FFTrees

```
-definitions
  - in_words
  - tbl
-level_stats
  - train
  - test
-decisions
  - train
  - test
-accuracy
  - train
  - test
- params
  - formula
  - algorithm
  - goal
  - max.levels
  - ...
```

