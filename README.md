# R Programming Datasets

The data files used in the [Guru99 R tutorial series](https://www.guru99.com/r-tutorial.html). Every file can be read into R straight from GitHub, so you can run a lesson's code without downloading anything first.

## Quick start

CSV files work with base R:

```r
base <- "https://raw.githubusercontent.com/guru99-edu/R-Programming/master/"
df <- read.csv(paste0(base, "mtcars.csv"))
head(df)
```

The SAS, SPSS and Stata files need the [haven](https://haven.tidyverse.org/) package:

```r
library(haven)
sas   <- read_sas("https://github.com/guru99-edu/R-Programming/blob/master/binary.sas7bdat?raw=true")
spss  <- read_sav("https://github.com/guru99-edu/R-Programming/blob/master/binary.sav?raw=true")
stata <- read_dta("https://github.com/guru99-edu/R-Programming/blob/master/binary.dta?raw=true")
```

## Datasets

| File | Rows | What it contains | Used in |
| :-- | --: | :-- | :-- |
| `mtcars.csv` | 32 | Motor Trend road tests: fuel economy, cylinders, horsepower, weight and more for 32 cars | [Import data into R](https://www.guru99.com/r-import-data.html) |
| `binary.sas7bdat`<br>`binary.sav`<br>`binary.dta` | 400 | Graduate school admissions (admit, GRE, GPA, college rank), saved as SAS, SPSS and Stata files | [Import data into R](https://www.guru99.com/r-import-data.html) |
| `test.csv` | 418 | Titanic passengers, Kaggle test split (no `Survived` column) | [Replace missing values](https://www.guru99.com/r-replace-missing-values.html), [Random forest](https://www.guru99.com/r-random-forest-tutorial.html) |
| `train.csv` | 891 | Titanic passengers, Kaggle training split with `Survived` | [Random forest](https://www.guru99.com/r-random-forest-tutorial.html) |
| `titanic_data.csv` | 1,309 | Full Titanic passenger list with class, age, fare and survival | [Decision trees](https://www.guru99.com/r-decision-trees.html) |
| `british_household.csv` | 1,519 | Budget shares of British households (food, fuel, clothing, alcohol, transport) with income, age and number of children | [Correlation](https://www.guru99.com/r-pearson-spearman-correlation.html) |
| `lahman-batting.csv` | 104,324 | Season batting statistics for Major League Baseball players (Lahman database) | [aggregate() and summarise()](https://www.guru99.com/r-aggregate-function.html) |
| `travel_times.csv` | 205 | One driver's logged commutes: route, distance, speeds, fuel economy and trip time | [select(), filter() and arrange()](https://www.guru99.com/r-select-filter-arrange.html) |
| `poisons.csv` | 48 | Survival times for three poisons and four treatments, a classic factorial experiment | [ANOVA](https://www.guru99.com/r-anova-tutorial.html) |
| `women.csv` | 15 | Average height and weight of American women aged 30 to 39 | [Linear regression](https://www.guru99.com/r-simple-multiple-linear-regression.html) |
| `adult.csv` | 48,842 | US census extract (UCI Adult): age, education, hours worked and whether income is above $50K | [GLM / logistic regression](https://www.guru99.com/r-generalized-linear-model.html) |
| `computers.csv` | 6,259 | Prices and specs (speed, hard drive, RAM, screen) of personal computers sold from 1993 to 1995 | [K-means clustering](https://www.guru99.com/r-k-means-clustering.html) |
| `adult_data.csv` | 48,842 | The same census data with all 15 original attributes | |
| `prison.csv` | 714 | US state panel, 1980 to 1993: prison population, crime rates and economic indicators | |

## Learn more

These files support the free [R Tutorial for Beginners](https://www.guru99.com/r-tutorial.html) on Guru99. If a link breaks or a file doesn't match a lesson, please [open an issue](https://github.com/guru99-edu/R-Programming/issues).
