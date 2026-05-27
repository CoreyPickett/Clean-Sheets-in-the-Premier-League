# 🧤 Clean Sheets in the Premier League

A statistical modelling project analysing ten seasons of Premier League match data to understand the key factors that influence a team’s likelihood of keeping a clean sheet. The project includes data preparation, exploratory analysis, and generalised linear modelling. The project was completed for a third-year University statistics course "Generalised Linear Models".

## 🤖 Technologies

- R
- R Markdown
- Tidyverse
- ggplot2
- faraway
- kableExtra

## 🚀 Features

- Data cleaning and processing
- Exploratory analysis with accompanying visualisations
- Binomial Generalised Linear model predicts clean sheet probability
- Interpretation of coefficient and interaction effects

## 📋 The Process

Using my love of football and experience as a goalkeeper I was interested to find what kind of match stats influence a chance of a team keeping a clean sheet. I gathered the past 10 complete seasons of Premier League match data, cleaned, then compiled into one large dataset. From there I split each match into a home and away observation, from which I then explore the influences each relevant statistic has upon a clean sheet outcome. I explored offensive, defensive, and disciplinary metrics, with an additional metric for whether a team is home or away.

I then used the match data to create a Binomial Generalised Linear Model to predict a clean sheet outcome based upon the collection of match statistics, which is then broken down and interpreted in my report. 

The model is then evaluated for any violations of assumptions, outliers, and general fit. 

The final report presents the modelling approach, results, and insights into how different match events contribute to defensive success.

## 🧠 What I Learned

- Experience structuring a statistical report so that it is easy to read and understand with little background knowledge
- Practical experience cleaning and transforming real-world data
- Building and interpreting a binomial GLM in R
- Diagnosing model assumptions, outliers, and goodness‑of‑fit
- Creating visually appealing tables with **ggplot2** and **kableExtra**
- Handling LaTeX rendering issues and exporting figures/tables safely 

## 📊 Key Results

- Shots on target faced is the strongest negative predictor of keeping a clean sheet
- Red cards dramatically reduce clean sheet probability
- Home teams have a higher likelihood of keeping a clean sheet
- Interaction effects show that facing both high shot volume and high shot accuracy compounds defensive risk

## 📈 Future Improvements

- Incorporate XG (Expected Goals) or Shot mapping metrics
- Apply similar formula to other leagues for comparison (Germany, France, Italy)
- Explore Tree-based models
