# Marketing Analytics in R

A hands-on collection of **marketing analytics case studies in R**: market testing, segmentation, factor analysis, consumer choice modelling, conjoint analysis, pricing optimisation, sales promotion and recommender systems.

Each folder answers a concrete business question with a statistical or machine learning method. It contains the R Markdown notebook (`.Rmd`), the rendered report (`.html`) with code and outputs, the dataset, and the lecture slides that give the business context.

> **Origin of the material.** The notebooks, datasets and slides come from the *Marketing Analytics* course of Columbia Business School (ColumbiaX **BAMM.104x**, edX). I worked through every case and ran the analyses in R. The value of this repository is the end-to-end view: from the business question to the model and the decision.

---

## Table of contents

- [What this repository shows](#what-this-repository-shows)
- [Repository structure](#repository-structure)
- [Case studies](#case-studies)
  - [1. Advertising and market testing (Fruitazia)](#1-advertising-and-market-testing-fruitazia)
  - [2. Market segmentation](#2-market-segmentation)
  - [3. Factor analysis and perceptual maps](#3-factor-analysis-and-perceptual-maps)
  - [4. Consumer choice modelling](#4-consumer-choice-modelling)
  - [5. Conjoint analysis and product line optimisation](#5-conjoint-analysis-and-product-line-optimisation)
  - [6. Pricing optimisation](#6-pricing-optimisation)
  - [7. Sales promotion](#7-sales-promotion)
  - [8. Customer lifetime and recommender systems](#8-customer-lifetime-and-recommender-systems)
  - [9. Bonus: data frames in Python](#9-bonus-data-frames-in-python)
- [Summary of methods and results](#summary-of-methods-and-results)
- [Tech stack](#tech-stack)
- [How to run the notebooks](#how-to-run-the-notebooks)
- [Notes](#notes)

---

## What this repository shows

| Business question | Method |
|---|---|
| Do price and advertising change sales, and do they interact? | ANOVA / linear regression with interactions |
| Which customer segments exist, and how do we target them? | Hierarchical clustering (Ward), K-means, NbClust |
| Which hidden dimensions drive how customers see brands? | Exploratory factor analysis, perceptual maps |
| Who is going to buy, and which option will they choose? | Binary logit, multinomial logit (MNL) |
| How much is each product feature worth to customers? | Ratings-based and choice-based conjoint |
| Which set of products should we launch? | Product line optimisation with genetic algorithms |
| Which price maximises profit? | Willingness-to-pay distributions, demand curves, `optim`, bootstrap |
| Which price should we quote to each B2B customer? | Logistic regression with reference prices + optimisation |
| Which items should we recommend to each user? | Matrix factorisation (`recosystem`) |

---

## Repository structure

```text
Marketing-Analytics/
├── Adverstising/                      # Market test: price x advertising (ANOVA)
│   ├── fruitazia_market_test.Rmd
│   ├── R Notebook_ Market Test - Fruitazia.html
│   ├── fruitazia.csv
│   └── Advertising_presented__1_.pdf
├── Segmentación/                      # Market segmentation (clustering)
│   ├── MarketSegmentation.Rmd
│   ├── Statistical Analysis Handout for the Market Segmentation Lecture.html
│   ├── SegmentationData.csv
│   ├── SelfStatedData.csv
│   └── segmentation.pdf
├── Factoranalysis/                    # Factor analysis and perceptual maps
│   ├── Factor Analysis with R.html
│   ├── Application of Factor Analysis on Car Perception Data.html
│   ├── cardata.xls · testscoresdata.xls · PersonalityData.xls
│   └── Factor_Analysis slides (.pdf)
├── Consumer Choice/                   # Binary logit and multinomial logit
│   ├── LogisticReg.Rmd · choice_mnl.Rmd
│   ├── R Notebook_ Binary choice modeling.html
│   ├── R Notebook_ Multinomial Logit.html
│   ├── RFMdata.csv · transportation_data.csv
│   └── Consumer Choice slides (.pdf)
├── Conjoint analysis/                 # Conjoint and product line optimisation
│   ├── conjoint2.Rmd                  # ratings-based conjoint
│   ├── choice_based_conjoint.Rmd      # choice-based conjoint (MNL)
│   ├── productOptimization.rmd        # genetic algorithm
│   ├── *.html (rendered reports)
│   ├── conjointData.csv · conjoint_tablet_data.csv · productUtils.csv
│   ├── Conjoint_Analysis_Questionnaire.docx
│   └── ConjointAnalysisCBC.pdf
├── Pricing/                           # Price optimisation and B2B bidding
│   ├── PriceOptimizationLogisticWTP.Rmd
│   ├── B2BBiddingEdX.Rmd
│   ├── Pricing Optimization.html · Targeted Optimal Bidding.html
│   ├── wtpData.csv · RawShort1.csv · EmbeddedFile1-4.xlsx
│   └── B2BTargeting__3_.pdf
├── Sales promotion/                   # Promotion effects (data + slides)
│   ├── Dataset_week12.xlsx · Dataset_week12_reg.csv
│   └── Promotions slides (.pdf)
├── Consumer Life/                     # CLV and recommender systems
│   ├── recommender1.Rmd
│   ├── Matrix Factorization for Recommender Systems.html
│   ├── train.csv · test.csv
│   └── W5_clv_Final.pdf
├── Archivos_LMA_Intro_Data_Frames_python/   # Bonus: pandas data frames
│   ├── LMA_INTRO_DATAFRAMES_PYTHON.ipynb / .html
│   └── iris.csv · iris_merge.csv
├── fruitazia_market_test.Rmd          # Copy of the market test at the root
├── R Notebook_ Market Test - Fruitazia.html
├── fruitazia.csv
└── README.md
```

---

## Case studies

### 1. Advertising and market testing (Fruitazia)

**Folder:** `Adverstising/` (a copy is also at the root)

**Business question.** A company tests a new product, *Fruitazia*, in several test markets. It changes the price (3.9, 4.9 and 5.9) and the advertising budget (low or high). Which lever moves sales, and do the two levers interact?

**Data.** `fruitazia.csv`: 30 market observations with `Sales`, `Price` and `AdSpend`, plus dummy variables for each level.

**Method.**
- Descriptive summary of sales by price and advertising level.
- Two-way **ANOVA** with `lm()` and `anova()`: first main effects only (`Sales ~ Price + AdSpend`), then with the interaction (`Sales ~ Price * AdSpend`).
- Interaction plots with `ggpubr`.

**Results.** Price and advertising are both significant. Adding the interaction raises the explained variance from **R² = 0.77** to **R² = 0.87**: the effect of advertising depends on the price level. This is the main input for choosing the launch price and the media budget together.

---

### 2. Market segmentation

**Folder:** `Segmentación/`

**Business question.** Car buyers split 100 importance points across six attributes: *Trendy, Styling, Reliability, Sportiness, Performance, Comfort*. Which segments exist, what defines them, and how do we reach each one?

**Data.** `SegmentationData.csv`: constant-sum importance scores, MBA vs. undergraduate profile, and the car each respondent chose.

**Method.**
1. Standardise the variables and compute Euclidean distances.
2. **Hierarchical clustering** with Ward's criterion (`hclust`, `ward.D2`). Read the dendrogram and compare 3- and 4-cluster solutions with cluster means.
3. Choose the number of clusters with **NbClust**, which applies about 30 indices and a majority vote. Only 5 of the 6 variables are used, because constant-sum data are collinear.
4. **Targeting:** profile the segments by demographics (MBA vs. undergraduate) and by the car chosen, with cross-tabs (`gmodels::CrossTable`).
5. **K-means** (`kmeans`, `nstart = 100`) as a second method, compared with the hierarchical solution in a cross-tab.
6. **Latent class / model-based clustering** with `mclust` (Gaussian mixtures), where the number of segments is chosen by BIC, profiled in the same way.

**Takeaway.** Segments are only useful if they are *different*, *reachable* and *actionable*. The notebook checks all three by linking the segments to who the customers are and what they buy.

---

### 3. Factor analysis and perceptual maps

**Folder:** `Factoranalysis/` (rendered reports and data)

**Business question.** How many underlying dimensions explain how consumers perceive six premium sedans (Acura, BMW, Cadillac, Lexus, Lincoln, Mercedes)? Does perception differ by education level, and which dimension drives preference?

**Data.**
- `testscoresdata.xls`: a teaching example with 10 students and 6 tests. It shows how verbal and maths skills appear as two factors.
- `cardata.xls`: 92 respondents rate 6 cars on 6 attributes, plus their preference for each car.
- `PersonalityData.xls`: extra practice data.

**Method.**
- Inspect the correlation matrix (`corrplot`).
- Choose the number of factors with the scree plot, eigenvalues and parallel analysis (`nFactors`).
- Extract and rotate factors with `psych`, and compute factor scores.
- Build a **perceptual map** of the brands in factor space (`ggplot2`, `ggrepel`, `scatterplot3d`), and compare the maps of MBA and undergraduate students.
- **Regression of preference on factor scores**, to measure how much each perceptual dimension matters for preference.

**Results.** In the car data, the factor scores are significant drivers of preference (R² = 0.19 at the respondent-by-car level). The perceptual map shows which brands compete in the same space.

---

### 4. Consumer choice modelling

**Folder:** `Consumer Choice/`

#### 4a. Binary choice: who will buy? (`LogisticReg.Rmd`)

**Data.** `RFMdata.csv`: customers described by **Recency, Frequency and Monetary value (RFM)**, plus a purchase flag.

**Method.**
- First a "naive" **linear probability model** (`lm`). It shows why OLS fails here: it predicts probabilities above 1.
- Then a **logistic regression** (`glm`, `family = binomial`) with Recency, Frequency and Monetary, and a likelihood-ratio test against the null model.
- Predicted purchase probabilities, a 0.5 threshold, a **confusion matrix** (`caret`) and the **ROC curve / AUC** (`pROC`).

**Results.** **Accuracy 0.94** (95% CI 0.87–0.98) against a no-information rate of 0.55, with a balanced accuracy of 0.94.

#### 4b. Multinomial choice: which option? (`choice_mnl.Rmd`)

**Data.** `transportation_data.csv`: 210 travellers choose between four transport modes. Each option is described by waiting time (`TTME`), cost (`INVC`) and travel time (`INVT`), and each traveller by household income (`HINC`).

**Method.**
- **Multinomial logit** with `mlogit` on long-format data. Model 1 uses product attributes only; model 2 adds income as an individual-specific variable.
- Likelihood-ratio tests against the null model, predicted choice probabilities and accuracy.
- **What-if simulation:** change an attribute (for example the cost of one mode) and recompute market shares.

**Results.** **Accuracy 0.74** for four alternatives, against 0.25 for a random guess and 0.30 for the majority class.

---

### 5. Conjoint analysis and product line optimisation

**Folder:** `Conjoint analysis/`

#### 5a. Ratings-based conjoint (`conjoint2.Rmd`)

Profiles described by *Career, Fitness, Humor, Religiosity* and *Interests* are rated by a respondent. A dummy-coded linear regression estimates the **part-worth** of each level (R² = 0.93). The part-worths are plotted per attribute, and **attribute importance** is the range of each attribute's part-worths.

#### 5b. Choice-based conjoint (`choice_based_conjoint.Rmd`)

**Data.** `conjoint_tablet_data.csv`: 137 consumers × 15 choice sets = **2,055 choices** among 3 tablets. Attributes: brand, screen size, storage, RAM, battery life and price.

**Method.**
- **MNL conjoint model** with `mlogit`, without an intercept. Price is treated as a continuous variable.
- Interpretation of the part-worths and **willingness to pay** for each feature (part-worth divided by the price coefficient).
- Accuracy of predicted choices: **0.56**, against 0.33 for a random guess.
- **Conjoint market simulator:** predicted market shares for any set of competing product profiles.

#### 5c. Product line optimisation (`productOptimization.rmd`)

Given customer utilities for a set of candidate products (`productUtils.csv`), choose the **3 products** that maximise profit. This is a binary optimisation problem with a constraint on the number of products. It is solved with a **genetic algorithm** (`GA` package), with the constraint added as a penalty term. The optimal line is products **1, 2 and 5**.

---

### 6. Pricing optimisation

**Folder:** `Pricing/`

#### 6a. Optimal price from willingness to pay (`PriceOptimizationLogisticWTP.Rmd`)

**Data.** `wtpData.csv`: stated willingness to pay of individual respondents.

**Method.**
1. Fit a **normal** and a **logistic** distribution to the WTP data (`fitdistrplus`) and compare the fits.
2. Derive the **demand curve**: the share of the market whose WTP is at least the price.
3. Build the **profit function** with a variable cost of 15 and a market size of 10,000, and maximise it with `optim` (BFGS).
4. **Bootstrap** the demand parameters (1,000 resamples) to get a confidence interval for the profit at the chosen price.

**Results.** Optimal price **43.70**, optimal profit **262,560**, plus a bootstrap interval that shows the risk around this figure.

#### 6b. Targeted B2B bidding (`B2BBiddingEdX.Rmd`)

**Business question.** A B2B supplier quotes a price for every request. What is the probability that the customer accepts the bid, and which price should we quote to each customer?

**Data.** `RawShort1.csv`: bids with order flag, time, quantity, price and cost per pound, and the previous price paid (`LagPrice`).

**Method.**
- **Logistic regression** of the probability of winning the bid on time, quantity and price.
- An **expected profit function** (margin × win probability) maximised per customer with `optim`.
- First model: the optimal price is **7.09**, which is not realistic. This shows that the model is missing something.
- Second model with **reference prices**: gains and losses relative to the last price (`gain`, `loss`) and their interactions with quantity, following prospect theory. This gives realistic, customer-specific optimal prices.

**Takeaway.** A model can be statistically fine and still give a bad decision. Checking the decision it produces is part of the validation.

---

### 7. Sales promotion

**Folder:** `Sales promotion/`

Monthly sales data with a **trend**, **monthly seasonality dummies**, and **consumer** and **trade promotion** spend, with lags (`Dataset_week12_reg.csv`). The data supports a regression that separates the baseline from the promotion lift and checks for **post-promotion dips** through the lagged variables. The folder contains the dataset (CSV and Excel) and the lecture slides.

---

### 8. Customer lifetime and recommender systems

**Folder:** `Consumer Life/`

- **Customer lifetime value (CLV):** lecture slides (`W5_clv_Final.pdf`).
- **Recommender system** (`recommender1.Rmd`). A matrix factorisation model with `recosystem` on user–movie ratings (`train.csv`, `test.csv`).
  - The model is tuned with **5-fold cross-validation** over the latent dimension (5 or 10) and the learning rate, for 100 iterations.
  - The missing ratings are predicted and scored on a hold-out test set: **RMSE = 0.35** on a 1–5 scale. The data are simulated.

---

### 9. Bonus: data frames in Python

**Folder:** `Archivos_LMA_Intro_Data_Frames_python/`

An introduction to **pandas DataFrames** on the Iris dataset: loading, selecting, filtering, aggregating and merging (`iris.csv`, `iris_merge.csv`). It is the bridge between the R work in this repository and the Python stack.

---

## Summary of methods and results

| Case | Method | Key result |
|---|---|---|
| Fruitazia market test | Two-way ANOVA with interaction | R² 0.77 → 0.87 with the price × advertising interaction |
| Segmentation | Ward clustering, NbClust, K-means | Segments profiled by demographics and choice |
| Car perceptions | Factor analysis, perceptual map | Factor scores significantly drive preference |
| Purchase prediction | Logistic regression (RFM) | Accuracy 0.94 vs. 0.55 baseline |
| Transport mode choice | Multinomial logit | Accuracy 0.74 vs. 0.25 random |
| Tablet conjoint | Choice-based conjoint (MNL) | Accuracy 0.56 vs. 0.33 random; WTP per feature |
| Product line | Genetic algorithm | Optimal line: products 1, 2 and 5 |
| Price from WTP | Logistic WTP, `optim`, bootstrap | Optimal price 43.70, profit 262,560 |
| B2B bidding | Logit with reference prices | Realistic price per customer (vs. 7.09 with the naive model) |
| Recommender | Matrix factorisation | Test RMSE 0.35 |

---

## Tech stack

- **Language:** R (R Markdown notebooks), plus one Python/pandas notebook.
- **Modelling:** `stats` (`lm`, `glm`, `anova`, `optim`, `kmeans`, `hclust`), `mlogit`, `psych`, `nFactors`, `NbClust`, `mclust`, `GA`, `fitdistrplus`, `recosystem`.
- **Evaluation:** `caret` (confusion matrices), `pROC` (ROC/AUC), bootstrap.
- **Visualisation and reporting:** `ggplot2`, `ggthemes`, `ggpubr`, `ggrepel`, `corrplot`, `scatterplot3d`, `knitr`, `xtable`, `broom`, `gmodels`.

---

## How to run the notebooks

1. Install [R](https://cran.r-project.org/) (4.x) and [RStudio](https://posit.co/download/rstudio-desktop/).
2. Install the packages:

   ```r
   install.packages(c(
     "ggplot2", "ggthemes", "ggpubr", "ggrepel", "knitr", "xtable", "broom",
     "caret", "e1071", "pROC", "mlogit", "psych", "nFactors", "corrplot",
     "scatterplot3d", "NbClust", "mclust", "gmodels", "GA", "fitdistrplus",
     "recosystem", "readxl"
   ))
   ```

3. Open a `.Rmd` file in RStudio. Set the working directory to the folder of the notebook (**Session → Set Working Directory → To Source File Location**), because the notebooks read their CSV files with relative paths.
4. Run the chunks one by one, or click **Knit** to produce the HTML report.

To read the results without installing anything, open the `.html` reports in a browser: they already contain the code and all outputs.

---

## Notes

- Three notebooks read their data from absolute paths of the original course environment: `recommender1.Rmd`, `conjoint2.Rmd` and `PriceOptimizationLogisticWTP.Rmd`. To re-run them, change the `read.csv(...)` path to the file in the same folder (for example `read.csv("wtpData.csv")`).
- `LogisticReg.Rmd` reads `RFMData.csv`, but the file is named `RFMdata.csv`. This works on Windows and macOS; on Linux, which is case-sensitive, change the name in the code.
- The Fruitazia market test appears twice: in `Adverstising/` and at the root of the repository.
- The factor analysis and sales promotion folders contain the rendered reports, data and slides, but not the `.Rmd` source files.
- Course material: Columbia Business School, *Marketing Analytics* (ColumbiaX BAMM.104x, edX). The slides and original notebooks belong to their authors and are included for study purposes.

---

**Author:** Francisco Carlos García Fernández · [GitHub](https://github.com/aletheuin) · [LinkedIn](https://www.linkedin.com/in/fgarciafdz)
