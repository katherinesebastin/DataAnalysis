# DataAnalysis

## Overview
This project analyzes and compares open purchase invoice data from two Finnish municipalities:  
**Kauhajoki** and **Hämeenlinna** for the year 2023.  

The purpose of this project is to:  
- Learn how to use Jupyter Notebook for data analysis
- Clean and process CSV data using Python
- Compare municipal spending between two cities
- Visualize financial data using graphs and charts

The project focuses on analyzing account categories (Tilin nimi) and comparing how much money each municipality spent on similar services.  

## Project Files
1. `data_analysis_task.ipynb`  
Main notebook contains:  
- Data loading
- Data cleaning
- Data analysis
- Visualizations
- Comparisons between municipalities

2. `material.ipynb`  
Workshop material and example solutions for guidance.  

3. `exercise.ipynb`  
Instructions for the workshop task.  

4. `CSV Files`  
- `kauhajoen-kaupunki_ostolaskut_2023.csv`  
- `Ostolaskut_2023_julkaisu_hämeenlinna.csv`  
These files contain open purchase invoice data from the municipalities.  

5. `requirements.txt`  
Contains all required Python libraries for running the project.

## What This Project Does
The notebook performs the following tasks:  
### 1. Load the Data  
The CSV files are loaded into Pandas DataFrames.  

### 2. Clean and Process the Data  
The datasets use different formats, so preprocessing is required for:  
- Date formatting
- Converting values into numeric format
- Removing unnecessary values
- Creating a month column for analysis

### 3. Analyze Spending  
The project groups invoice data by account name (Tilin nimi) and calculates:  
- Total spending per category
- Top 5 expense categories
- Spending comparisons between municipalities

### 4. Compare Similar Accounts  
Accounts with similar names are compared between the municipalities.  
**Example:**  
- Kuljetuspalvelut (Transportation services)
- Asiakaspalvelujen ostot (Customer service purchases)

### 5. Create Visualizations  
The project uses Matplotlib to create:  
- Bar charts for top expenses
- Comparison charts between municipalities

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run the Project
### 1. Clone or Download the Project  
Place all project files in the same folder.  

### 2. Install Required Libraries
Open the terminal in the project folder and run:  
```bash
pip install -r requirements.txt
```

### 3. Start Jupyter Notebook
Run:  
```bash
jupyter notebook
```

### 4. Open the Notebook
Open:  
`data_analysis_task.ipynb`

### 5. Run the Cells
Run the notebook cells step by step from top to bottom.  

## Important Notes

### CSV Encoding
The CSV files use `encoding='windows-1252'`  
This is important because the datasets contain Finnish characters such as:  
- ä
- ö

### CSV Separator
The files use semicolon separators `sep=';'`

### Hämeenlinna Data
The Hämeenlinna dataset contains negative values for expenses.  
The project converts these values into positive numbers for easier analysis.  

## Example Analysis
The project identifies the largest spending categories for both municipalities.  
**Examples:**  
- Transportation services
- Building maintenance
- Expert services
- Rental costs

The notebook also compares how much each municipality spent on selected service categories.  

## Visualizations
The notebook creates bar charts to make the analysis easier to understand.  
**Examples:**  
- Top 5 spending categories
- Municipality comparison charts

These visualizations help show differences in spending patterns between the municipalities.  

## Learning Purpose
This project was created as part of a data analysis workshop.  
The main goal was to practice:  
- Working with real-world open data
- Cleaning and processing datasets
- Performing basic financial analysis
- Creating visualizations with Python
- Recreating the Project

If someone wants to recreate this project:  
- Download similar open municipal invoice datasets
- Load the data using Pandas
- Clean and standardize the data
- Group spending by categories
- Compare results between datasets
- Visualize the results using Matplotlib

The same workflow can also be used for:  
- Other municipalities
- Budget analysis
- Expense tracking
- Public spending analysis

## Conclusion
The analysis shows how spending differs between municipalities and which service categories use the most resources.  
This project also demonstrates how Python and Jupyter Notebook can be used for practical data analysis and visualization using real open data.  
