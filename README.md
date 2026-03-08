# Titanic Survival Analysis (Matplotlib Project)

This project is part of my journey into **data analysis and data visualization with Python**.  
I used the well-known Titanic dataset to explore how different passenger attributes such as **gender, age, ticket fare, and passenger class** influenced survival.

Instead of relying on higher-level visualization libraries, I built all the charts using **Matplotlib** to strengthen my understanding of how visualizations work at a deeper level.

The goal of this project was not just to plot graphs, but to practice **exploratory data analysis (EDA)** and communicate insights through clear visual storytelling.

---

# Why I Built This Project

While learning data analysis, I realized that simply knowing libraries is not enough.  
Being able to **explore a dataset, ask meaningful questions, and communicate patterns visually** is a key skill for any data analyst.

This project helped me practice:

- Exploring a real dataset
- Identifying meaningful relationships in the data
- Building multiple visualizations
- Combining plots into a dashboard
- Presenting findings clearly

---

# Dataset

The dataset used in this project is the **Titanic passenger dataset**, which contains information about passengers aboard the Titanic.

Key features in the dataset include:

- Passenger Age
- Gender
- Passenger Class
- Ticket Fare
- Number of siblings/spouses aboard
- Number of parents/children aboard
- Survival status

Using these variables, we can explore which factors may have influenced survival during the disaster.

---

# Project Structure

matplotlib-titanic-analysis/
│
├── plots/
│ ├── age_distribution_histogram.png
│ ├── age_distribution_overlay_histogram.png
│ ├── age_vs_fare_scatter.png
│ ├── fare_boxplot_survival.png
│ ├── survival_by_class_barplot.png
│ ├── survival_by_gender_barplot.png
│ ├── survival_by_gender_class.png
│ ├── survival_count_barplot.png
│ ├── survival_distribution_by_class.png
│ ├── survival_rate_by_class.png
│ ├── survival_rate_by_gender.png
│ └── titanic_dashboard.png
│
├── matplotlib_titanic_project.ipynb
└── README.md

---

# Visualizations

Below are the visualizations created during the analysis.

## Overall Survival Count

This chart shows how many passengers survived versus those who did not.

![Survival Count](plots/survival_count_barplot.png)

---

## Survival by Gender

One of the most noticeable patterns in the dataset is the survival difference between male and female passengers.

![Survival by Gender](plots/survival_by_gender_barplot.png)

---

## Survival Rate by Gender

Looking at survival rates highlights how dramatically survival probability differed between genders.

![Survival Rate by Gender](plots/survival_rate_by_gender.png)

---

## Survival by Passenger Class

Passenger class had a major influence on survival outcomes.

![Survival by Class](plots/survival_by_class_barplot.png)

---

## Survival Rate by Class

This visualization compares survival probabilities across passenger classes.

![Survival Rate by Class](plots/survival_rate_by_class.png)

---

## Survival Distribution by Class

A stacked view of survival across different classes.

![Survival Distribution](plots/survival_distribution_by_class.png)

---

## Survival by Gender and Class

This plot combines two important factors — gender and passenger class.

![Gender Class](plots/survival_by_gender_class.png)

---

## Age Distribution

Understanding how passenger ages were distributed on the ship.

![Age Histogram](plots/age_distribution_histogram.png)

---

## Age Distribution Comparison

An overlay histogram that provides a clearer view of age distribution patterns.

![Age Overlay](plots/age_distribution_overlay_histogram.png)

---

## Age vs Fare

A scatter plot exploring whether there is any relationship between passenger age and ticket fare.

![Age Fare](plots/age_vs_fare_scatter.png)

---

## Fare Distribution by Survival

This box plot compares ticket fares between survivors and non-survivors.

![Fare Boxplot](plots/fare_boxplot_survival.png)

---

# Final Dashboard

To summarize the analysis, multiple visualizations were combined into a single dashboard.

![Dashboard](plots/titanic_dashboard.png)

---

# Key Observations

Some interesting patterns emerged during the analysis:

- Female passengers had significantly higher survival rates than male passengers
- First-class passengers were far more likely to survive
- Higher ticket fares often corresponded with better survival outcomes
- Age alone did not appear to strongly determine survival chances

These observations reflect historical accounts that **women and higher-class passengers were given priority during evacuation**.

---

# Tools Used

- Python
- Pandas
- Matplotlib
- Google Colab

---

# What I Learned

Working on this project helped me become more comfortable with:

- Performing exploratory data analysis
- Creating different types of plots using Matplotlib
- Customizing visualizations
- Combining multiple plots into a dashboard
- Communicating insights through visuals

---

# Next Steps

Some improvements I plan to explore in the future:

- Adding **Seaborn visualizations**
- Creating **interactive dashboards**
- Performing deeper statistical analysis
- Applying machine learning models to predict survival

---

# About Me

I am currently learning **data analysis with Python** and building projects to strengthen my understanding of real-world datasets and data visualization.


