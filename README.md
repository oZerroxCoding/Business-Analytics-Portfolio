#Business Analytics Portfolio

Hi, I'm Sebastián Castro Duarte. I'm pursuing an M.S. in Business Analytics at the
University of Houston (C.T. Bauer College of Business), expected May 2028. I earned my
B.B.A. in Finance and Marketing** from UH in May 2026, graduating Summa Cum Laude.

This repository collects the analytics projects I've built in R. Each one starts from a
business problem, such as what credit card clients will default, which inspections will fail,
or what customers say in reviews, and ends with findings and recommendations a decision-maker
could act on.

**Tools:** R (tidyverse, tidymodels, tm, syuzhet), R Markdown, Python, Excel, PowerPoint, Canva

**Connect:** [LinkedIn](www.linkedin.com/in/sebastián-castro-duarte-scd)

---

## Projects

| # | Project | Business question | Methods | Data | Key takeaway |
|---|---------|-------------------|---------|------|--------------|
| 1 | [Credit Card Default (Final Project)](./Project-2-Default-Final-Project) | Which clients will miss their next payment, and who should the bank contact first? | KNN, logistic regression (stepwise), decision tree, random forest | Taiwan credit card clients, 30,000 records | Random forest performed best (AUC 0.767). Payment history was the strongest predictor, and the default rate doubles from 34% to 69% when a delay goes from 1 to 2 months. |
| 2 | [Credit Risk and Lending (Capital One case)](./Project-Capital-One) | Can a lender predict bad credit risk and weigh the cost of mistakes? | Logistic regression (full and stepwise), decision tree, cost-sensitive cut-off, bias check | Statlog German Credit, 1,000 applicants | Logistic regression beat the tree (AUC 0.84 vs 0.74). Setting the cut-off from the cost of mistakes cut expected cost by about 45%. |
| 3 | [Breast Tumor Classification (Healthcare)](./Project-Healthcare) | Can cell measurements from biopsy images help prioritize samples for pathologist review? | Logistic regression (full and stepwise), random forest, cut-off analysis | Breast Cancer Wisconsin (Diagnostic), 569 patients | All models reached AUC of about 0.99. A 0.35 cut-off found every malignant tumor in the test set with only a few extra reviews. |
| 4 | [Food Inspection Risk (Government)](./Project-Government) | Which scheduled inspections are most likely to fail, so limited inspectors go there first? | Logistic regression, random forest, history features built per license | Chicago Food Inspections, about 118,000 inspections (2018-2025) | Predictive power was modest (AUC about 0.65). Inspection type and a place's past fail rate mattered most, and the city's risk category added little. |
| 5 | [Bank Marketing](./Project-Marketing-Banking) | Which customer and campaign characteristics are linked to subscribing to a term deposit? | Logistic regression (single-variable to full models, compared by AIC) | Portuguese bank marketing campaign, 2008-2010 | Previous campaign success was linked to higher subscription, and housing and personal loans to lower. |
| 6 | [Automobile Price Analysis](./Project-Automobiles) | Which vehicle characteristics drive price? | Multiple linear regression, dummy variables, correlation and residual diagnostics | UCI Automobile, 193 vehicles after cleaning | Engine size alone explains about 79% of price variation. The final multi-variable model reaches adjusted R² of 0.86. |
| 7 | [Yelp Review Text Mining](./Project-Sequence-Mining) | What do customers praise or complain about, and can sentiment scores match review labels? | Text mining, word clouds, sentiment lexicons (syuzhet, Bing, AFINN), NRC emotions | 996 labeled Yelp reviews | Bing was the most accurate on the reviews it scored (84%). Positive and negative reviews share some words but differ in most of their vocabulary. |
| 8 | [Wholesale Customer Segmentation](./Project-Wholesales-Clustering) | How can a distributor group its business customers by what they buy, so each group gets the right service? | K-means clustering, elbow and silhouette analysis, segment profiling | UCI Wholesale Customers, 440 customers | Three segments emerged. The two high-spend segments are 22% of customers but 44% of total spending, so they are worth protecting with account management and tailored offers. |
| 9 | [Wine Quality Association Analysis](./Project-Wine-Quality-Association-Analysis) | Which wine measurements are related, and can 11 lab measurements be summarized into a few indicators to cut testing time and cost? | Correlation analysis, Principal Component Analysis (PCA) | UCI Wine Quality (red and white Vinho Verde) | Three components keep about 64% of the information. The first separates red from white, and the second (alcohol vs. density) is the one most related to quality. |

Each project folder contains the R Markdown source (`.Rmd`), the knitted report (`.pdf`), and the dataset used (Thelink to it is on the references).

---

## How each project is structured

1. **Define objectives:** the business problem, the questions, and a baseline to beat
2. **Data understanding and cleaning:** missing values, duplicates, and feature engineering
3. **Exploratory data analysis:** visuals that connect the data to the question
4. **Modeling:** the models are compared using metrics suited to the problem (AUC, precision, recall, F1, AIC, cost)
5. **Insights and recommendations:** what to do with the results, plus limitations

---

## Reproducing the analyses

1. Clone the repo and open the `.Rmd` file from inside its project folder in RStudio.
2. Install the packages loaded at the top of the file (for example `install.packages("tidymodels")`).
3. Knit to PDF or HTML.

---

## About the data

All datasets come from public sources (UCI Machine Learning Repository, Chicago Data Portal) and are used for educational purposes. They stay under their original licenses and terms. See the notes inside each project for the source and citation.

*Projects completed for coursework in the M.S. in Business Analytics program at the University of Houston, Fall 2026.*
