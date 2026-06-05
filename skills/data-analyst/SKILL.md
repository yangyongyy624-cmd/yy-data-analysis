# Data Analyst

Analyze, clean, and explore tabular data using pandas.

## When to use

User asks to:
- Read a CSV, Excel, JSON, or database file
- Explore or summarize a dataset
- Clean or transform data
- Find patterns, correlations, or anomalies
- Answer questions about data

## Workflow

### 1. Load data

Always start by reading the file to understand its shape and structure:

```python
import pandas as pd
import numpy as np

# CSV
df = pd.read_csv("path/to/file.csv")

# Excel (specify sheet if needed)
df = pd.read_excel("path/to/file.xlsx", sheet_name=0)

# JSON
df = pd.read_json("path/to/file.json")

# SQLite
import sqlite3
conn = sqlite3.connect("path/to/file.db")
df = pd.read_sql("SELECT * FROM table", conn)
```

### 2. Initial inspection

Always run these after loading to understand the data:

```python
# Shape and basic info
print(df.shape)
print(df.dtypes)
print(df.head())
print(df.info())

# Missing values
print(df.isnull().sum())
print(df.isnull().sum() / len(df) * 100)  # percentage

# Basic statistics
print(df.describe())

# For categorical columns
for col in df.select_dtypes(include='object').columns:
    print(f"\n{col} (n={df[col].nunique()}):")
    print(df[col].value_counts().head(10))
```

### 3. Data cleaning

Apply cleaning steps as needed:

```python
# Remove duplicates
df = df.drop_duplicates()

# Handle missing values
# Option 1: Drop rows with missing values
df = df.dropna()

# Option 2: Fill missing values
df['column'] = df['column'].fillna(df['column'].median())  # numeric
df['column'] = df['column'].fillna(df['column'].mode()[0])  # categorical
df['column'] = df['column'].fillna(0)

# Option 3: Forward/backward fill (time series)
df['column'] = df['column'].ffill()

# Fix data types
df['date_column'] = pd.to_datetime(df['date_column'])
df['numeric_column'] = pd.to_numeric(df['numeric_column'], errors='coerce')

# Strip whitespace from strings
df['text_column'] = df['text_column'].str.strip()

# Rename columns
df = df.rename(columns={'old_name': 'new_name'})

# Remove outliers (IQR method)
Q1 = df['column'].quantile(0.25)
Q3 = df['column'].quantile(0.75)
IQR = Q3 - Q1
df = df[(df['column'] >= Q1 - 1.5 * IQR) & (df['column'] <= Q3 + 1.5 * IQR)]
```

### 4. Exploratory analysis

```python
# Group by and aggregate
summary = df.groupby('category_column').agg({
    'numeric_col1': ['mean', 'median', 'std', 'count'],
    'numeric_col2': ['sum', 'mean']
}).round(2)

# Pivot table
pivot = df.pivot_table(
    values='numeric_col',
    index='row_col',
    columns='col_col',
    aggfunc='mean',
    margins=True
)

# Correlation matrix
corr = df.select_dtypes(include='number').corr()

# Cross-tabulation
ct = pd.crosstab(df['col1'], df['col2'], margins=True)

# Time series resampling (if date column exists)
df['date'] = pd.to_datetime(df['date'])
monthly = df.set_index('date').resample('M').mean()
```

### 5. Output results

Use `tabulate` for formatted output:

```python
from tabulate import tabulate
print(tabulate(summary, headers='keys', tablefmt='grid'))
```

Always save cleaned data if modifications were significant:
```python
df_clean = df.copy()  # after cleaning
df_clean.to_csv("cleaned_data.csv", index=False)
```

## Key principles

1. **Show your work**: Print intermediate results so the user can see what's happening
2. **Don't drop data silently**: Always report what was dropped or modified
3. **Use vectorized operations**: Prefer pandas built-in methods over loops
4. **Handle encoding issues**: If CSV reading fails, try `encoding='utf-8-sig'` or `encoding='latin1'`
5. **Large files**: For files >100MB, use `chunksize` parameter in `read_csv` or `polars`
