

## Data Cleaning and Preparation Using Python

This project was completed as part of the **SkillCraft Technology Data Science Internship – Task 2**.

The objective of this task is to load a Superstore dataset using **Python and Pandas**, inspect the data, identify and handle missing values, remove duplicate records, convert date columns into the appropriate data type, and export the cleaned dataset as a CSV file.

## Dataset

**Dataset:** Superstore Dataset (2015–2018)

For this task, a shortened version containing **1,000 rows and 21 columns** was used for efficient processing.

### Main Columns

* Row ID
* Order ID
* Order Date
* Ship Date
* Ship Mode
* Customer ID
* Customer Name
* Segment
* Country
* City
* State
* Postal Code
* Region
* Product ID
* Category
* Sub-Category
* Product Name
* Sales
* Quantity
* Discount
* Profit

## Technologies Used

* Python
* Pandas
* Google Colab
* GitHub

## Data Cleaning Process

### 1. Load Dataset

The dataset was loaded into Python using Pandas:

```python
import pandas as pd

df = pd.read_csv('Global_Superstore_Short_1000_Rows.csv')
```

### 2. Check Missing Values

Missing values were checked using:

```python
df.isnull().sum()
```

**Result:** No missing values were found in the dataset.

### 3. Check and Remove Duplicates

Duplicate records were identified using:

```python
df.duplicated().sum()
```

**Result:** 0 duplicate rows were found.

The duplicate removal operation was also performed:

```python
df = df.drop_duplicates()
```

### 4. Convert Date Columns

The `Order Date` and `Ship Date` columns were converted into proper datetime format:

```python
df['Order Date'] = pd.to_datetime(df['Order Date'], errors='coerce')
df['Ship Date'] = pd.to_datetime(df['Ship Date'], errors='coerce')
```

Both columns were successfully converted to:

```text
datetime64[ns]
```

### 5. Export Cleaned Dataset

The cleaned dataset was exported as:

```python
df.to_csv('Global_Superstore_Cleaned.csv', index=False)
```

## Final Results

| Data Cleaning Check  | Result |
| -------------------- | -----: |
| Rows                 |  1,000 |
| Columns              |     21 |
| Missing Values       |      0 |
| Duplicate Rows       |      0 |
| Order Date Converted |    Yes |
| Ship Date Converted  |    Yes |
| Cleaned CSV Exported |    Yes |

## Project Files

* **SCT_DS_2_Data_Cleaning.ipynb** – Google Colab notebook containing the complete Python data-cleaning process.
* **Global_Superstore_Cleaned.csv** – Final cleaned dataset.

## Conclusion

The Superstore dataset was successfully loaded and prepared using Pandas. Missing values and duplicate records were checked, date columns were converted into the correct datetime format, and the cleaned dataset was successfully exported to a CSV file.

This task demonstrates fundamental **data cleaning and preparation techniques using Python and Pandas**.
