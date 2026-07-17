# 🎬 Movie Data Analysis Using Python

## 📌 Project Overview
This project performs exploratory data analysis (EDA) on a movie dataset to understand trends and patterns related to movie popularity, ratings, genres, and release years.

The project demonstrates the complete data analysis process, including data loading, data cleaning, transformation, exploratory analysis, and data visualization using Python.

## 🎯 Project Objectives
- Clean and preprocess the movie dataset
- Handle missing and duplicate values
- Convert and transform data types
- Analyze movie ratings and popularity
- Categorize movies based on vote averages
- Analyze trends across different movie genres
- Explore movie release trends over the years
- Create visualizations to communicate key insights

## 🛠️ Technologies & Libraries Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 📂 Dataset
The dataset contains information about movies, including:

- Release Date
- Movie Title
- Popularity
- Vote Count
- Vote Average
- Genre

## 🧹 Data Cleaning & Preprocessing
The following data preparation steps were performed:

- Checked dataset structure and data types
- Identified and handled missing values
- Checked for duplicate records
- Converted the Release_Date column to datetime format
- Extracted the release year for analysis
- Categorized Vote_Average into groups:
  - Not Popular
  - Below Average
  - Average
  - Popular
- Split movies containing multiple genres
- Used `explode()` to create individual rows for each genre

## 📊 Exploratory Data Analysis (EDA)
The analysis focuses on answering questions such as:

- Which movie genres are the most common?
- Which movies have the highest popularity?
- How are movies distributed based on their ratings?
- Which genres receive better ratings?
- How has movie production changed over the years?
- What trends can be observed in movie popularity?

## 📈 Visualizations
The project uses Matplotlib and Seaborn to visualize important trends and patterns in the movie dataset.

Examples include:

- Genre distribution
- Movie popularity analysis
- Vote average distribution
- Movies released by year
- Popularity trends across genres

## 💡 Key Insights
Some of the key findings from the analysis include:

- [Add your first actual finding here]
- [Add your second actual finding here]
- [Add your third actual finding here]
- [Add your fourth actual finding here]

> Note: Replace these placeholders with insights obtained from your actual analysis.

## 📁 Project Structure

Movie-Data-Analysis/
│
├── Movie_Data_Analysis.ipynb
├── mymoviedb.csv
├── README.md
└── requirements.txt

## 🚀 How to Run the Project

1. Clone the repository
2. Install the required Python libraries
3. Open the Jupyter Notebook
4. Run all cells sequentially to reproduce the analysis

## 📌 Conclusion
This project demonstrates an end-to-end exploratory data analysis workflow using Python. It covers data cleaning, data transformation, feature engineering, analysis, and visualization to extract meaningful insights from movie data.

## 👤 Author
Yasharth Singh
