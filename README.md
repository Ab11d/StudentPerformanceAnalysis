# Student Performance Analysis using Pandas & Matplotlib

## Project Overview

This project analyzes student performance data using Python, Pandas, and Matplotlib. The goal is to work like a data analyst by loading a dataset, exploring the data, creating calculated columns, answering analytical questions, filtering and sorting records, and visualizing key insights with charts.

The dataset used in this project is `students.csv`.

## Dataset Description

The dataset contains student academic performance and attendance information.

| Column     | Description                   |
| ---------- | ----------------------------- |
| Name       | Student name                  |
| Maths      | Marks scored in Maths         |
| Science    | Marks scored in Science       |
| English    | Marks scored in English       |
| Attendance | Student attendance percentage |

## Tools and Libraries Used

* Python
* Google Colab
* Pandas
* Matplotlib

## Project Tasks

### Part 1: Load the Dataset

The project begins by importing the required libraries and loading the `students.csv` file into a Pandas DataFrame.

Tasks completed:

* Imported Pandas and Matplotlib
* Loaded the CSV file
* Displayed the first 5 rows
* Displayed the last 5 rows

### Part 2: Explore the Dataset

The dataset was explored to understand its structure.

Tasks completed:

* Found the number of students
* Found the number of columns
* Displayed the column names
* Checked the data types of each column
* Checked for missing values

### Part 3: Create New Columns

Two new calculated columns were added to the dataset.

New columns created:

* `Total`: Total marks from Maths, Science, and English
* `Average`: Average marks across the three subjects

Formula used:

```python
Total = Maths + Science + English
Average = Total / 3
```

### Part 4: Data Analysis

Several questions were answered using Pandas.

Questions answered:

1. Who scored the highest total marks?
2. Who scored the lowest total marks?
3. What is the average attendance of the class?
4. What is the highest Maths mark?
5. What is the highest Science mark?
6. What is the highest English mark?
7. Which student has the highest attendance?

### Part 5: Filtering

The dataset was filtered based on specific conditions.

Filters applied:

* Students with average marks greater than 85
* Students with attendance greater than 95%
* Students with Maths marks less than 75

### Part 6: Sorting

The dataset was sorted to identify rankings and attendance patterns.

Sorting completed:

* Sorted by highest average marks
* Sorted by lowest attendance

### Part 7: Data Visualization

Several charts were created using Matplotlib to visualize student performance.

Charts created:

1. Bar chart showing average marks of all students
2. Pie chart showing student average mark categories
3. Line chart showing attendance of each student
4. Histogram showing the distribution of average marks
5. Bar chart showing the top 5 students based on average marks

### Part 8: Grade Column

A new `Grade` column was created using the students' average marks.

| Average Marks | Grade |
| ------------- | ----- |
| 90 and above  | A+    |
| 80–89         | A     |
| 70–79         | B     |
| 60–69         | C     |
| Below 60      | D     |

After creating the grade column, the number of students in each grade was counted and a bar chart was created to show the grade distribution.

## How to Run the Project

1. Open the notebook in Google Colab.
2. Upload the `students.csv` file.
3. Run each code cell from top to bottom.
4. View the analysis results and charts.

## Files in This Repository

```text
students.csv
student-performance-analysis.ipynb
README.md
```

## Key Skills Practiced

* Loading CSV files using Pandas
* Exploring DataFrames
* Checking missing values
* Creating calculated columns
* Filtering data
* Sorting data
* Performing basic data analysis
* Creating charts using Matplotlib
* Presenting insights from data

## Conclusion

This project demonstrates how Python can be used to analyze student performance data. By using Pandas, the dataset was cleaned, explored, filtered, sorted, and analyzed. Matplotlib was then used to create visual charts that make the results easier to understand.
