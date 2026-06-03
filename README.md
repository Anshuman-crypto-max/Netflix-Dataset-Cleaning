# Netflix Data Cleaning and Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on cleaning and analyzing the Netflix Titles dataset using Python libraries such as Pandas, Matplotlib, and Seaborn.

The goal of this project is to:

* Handle missing values
* Remove duplicates
* Correct inconsistent data
* Convert data types
* Detect outliers
* Perform exploratory data analysis (EDA)
* Visualize insights from the dataset

---

## Dataset

Dataset used: Netflix Titles Dataset

The dataset contains information about Netflix movies and TV shows including:

* Title
* Type
* Director
* Cast
* Country
* Release Year
* Rating
* Duration
* Genres
* Date Added

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Data Cleaning Operations Performed

### 1. Handling Missing Values

* Filled missing values in important columns
* Removed rows where necessary

### 2. Removing Duplicates

* Checked and removed duplicate records

### 3. Date Conversion

* Converted `date_added` column to datetime format

```python
df['date_added'] = pd.to_datetime(
    df['date_added'].str.strip(),
    errors='coerce'
)
```

### 4. Cleaning Duration Column

Extracted numeric duration values for movies:

```python
movies['duration_num'] = pd.to_numeric(
    movies['duration']
    .str.strip()
    .str.replace(' min', '', regex=False),
    errors='coerce'
)
```

### 5. Cleaning TV Show Seasons

Extracted number of seasons for TV shows:

```python
shows['seasons'] = (
    shows['duration']
    .str.replace(' Seasons', '', regex=False)
    .str.replace(' Season', '', regex=False)
    .astype(int)
)
```

### 6. Fixed Incorrect Ratings

Detected invalid rating values such as:

* `66 min`
* `74 min`
* `84 min`

These values were incorrectly stored in the `rating` column and were moved back to the `duration` column.

### 7. Outlier Detection

Used boxplots and IQR method to identify outliers in movie durations.

---

## Exploratory Data Analysis (EDA)

### Visualizations Created

* Boxplot of movie durations
* Rating distribution
* Content type distribution
* Release year trends
* Country-wise content analysis

---

## Sample Visualization

### Movie Duration Boxplot

The boxplot below shows the distribution of movie durations and highlights potential outliers.

---

## Key Insights

* Most Netflix movies are around 90–120 minutes long.
* TV-MA is the most common content rating.
* Netflix contains significantly more movies than TV shows.
* Several data inconsistencies were identified and corrected during cleaning.

---

## Project Structure

```bash
Netflix-Data-Cleaning/
│
├── netflix_data_cleaning.ipynb
├── netflix_cleaned.csv
├── movie_duration_boxplot.png
├── README.md
└── dataset/
```

---

## How to Run the Project

1. Clone the repository

```bash
git clone <your-repository-link>
```

2. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the Jupyter Notebook

```bash
jupyter notebook
```

---

## Future Improvements

* Build an interactive dashboard
* Perform sentiment analysis on descriptions
* Create recommendation models
* Deploy analysis using Streamlit

---

## Author

Anshuman Singh
