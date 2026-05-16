# Titanic EDA Analysis 🚢

## Project Overview
Exploratory Data Analysis (EDA) on the famous Titanic dataset to identify 
factors that influenced passenger survival.

## Dataset
- **Source:** Titanic dataset (891 passengers, 12 columns)
- **Key columns:** Survived, Pclass, Sex, Age, Fare, Embarked

## Tools & Libraries Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab

## Key Questions Answered
1. What was the overall survival rate?
2. Did gender affect survival chances?
3. Did passenger class affect survival?
4. Did age group affect survival?
5. Is there a relation between fare paid and survival?

## Key Insights Found
1. **61% passengers did not survive** — only 342 out of 891 survived
2. **74% women survived vs only 19% men** — "Women first" policy clearly visible in data
3. **1st class passengers had 63% survival rate** vs only 24% in 3rd class
4. **Children (0-12 age) had 58% survival rate** — highest among all age groups
5. **Fare and survival are positively correlated** — higher fare = better survival chances

## Data Cleaning Steps
- Checked missing values — Age (177), Cabin (687), Embarked (2)
- Filled Age missing values with median
- Created new columns — Family_Size, Age_Group

## Visualizations
- Survival Count — countplot
- Survival by Gender — countplot with hue
- Age Distribution — histplot
- Age vs Survival — histplot with hue
- Survival by Class — countplot
- Average Fare by Class — barplot
- Age vs Fare — scatterplot
- Correlation Heatmap — heatmap

## What I Learned
- How to perform end-to-end EDA on a real dataset
- How to handle missing values smartly
- How to choose the right graph for the right question
- How to convert numbers into meaningful business insights

## Author
Kalyani Meshram  
[LinkedIn](https://linkedin.com/in/kalyani-meshram-ab6096276) | 
[GitHub](https://github.com/kalyanimeshram151091-max)
