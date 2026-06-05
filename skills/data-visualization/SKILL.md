# Data Visualization

Create publication-quality charts and visualizations using matplotlib, seaborn, and plotly.

## When to use

User asks to:
- Create a chart, graph, or plot
- Visualize data or trends
- Make a dashboard
- Generate a report with charts

## General rules

1. **Always save to a file** — users can't see terminal output of `plt.show()`
2. **Use Chinese-friendly fonts** on macOS (PingFang SC)
3. **Use appropriate chart type** for the data
4. **Label everything** — title, axes, legend, units

## Font setup (always include)

```python
import matplotlib
matplotlib.rcParams['font.sans-serif'] = ['PingFang SC', 'Arial Unicode MS', 'SimHei']
matplotlib.rcParams['axes.unicode_minus'] = False
```

## Chart type selection

| Data question | Chart type |
|---|---|
| Distribution of a variable | Histogram, KDE, Box plot, Violin plot |
| Compare categories | Bar chart, Horizontal bar chart |
| Trend over time | Line chart, Area chart |
| Relationship between two variables | Scatter plot, Bubble chart |
| Correlation matrix | Heatmap |
| Part of whole | Pie chart, Stacked bar chart |
| Geographic data | Choropleth |
| Categorical vs numeric | Box plot, Violin plot, Swarm plot |

## Examples

### Histogram

```python
import matplotlib.pyplot as plt
import seaborn as sns

fig, ax = plt.subplots(figsize=(10, 6))
sns.histplot(data=df, x='numeric_col', kde=True, bins=30, ax=ax, color='#4F46E5')
ax.set_title('Distribution of Numeric Column', fontsize=14)
ax.set_xlabel('Value')
ax.set_ylabel('Count')
plt.tight_layout()
plt.savefig('histogram.png', dpi=150, bbox_inches='tight')
plt.close()
```

### Bar chart

```python
fig, ax = plt.subplots(figsize=(10, 6))
counts = df['category_col'].value_counts().head(10)
ax.barh(counts.index[::-1], counts.values[::-1], color='#7C3AED')
ax.set_title('Top 10 Categories by Count', fontsize=14)
ax.set_xlabel('Count')
for i, v in enumerate(counts.values[::-1]):
    ax.text(v + 0.5, i, str(v), va='center', fontsize=10)
plt.tight_layout()
plt.savefig('bar_chart.png', dpi=150, bbox_inches='tight')
plt.close()
```

### Line chart (time series)

```python
fig, ax = plt.subplots(figsize=(12, 6))
df['date'] = pd.to_datetime(df['date'])
daily = df.groupby(df['date'].dt.date)['value'].mean()
ax.plot(daily.index, daily.values, linewidth=2, color='#2563EB', marker='o', markersize=3)
ax.set_title('Daily Average Value Over Time', fontsize=14)
ax.set_xlabel('Date')
ax.set_ylabel('Average Value')
ax.tick_params(axis='x', rotation=45)
plt.tight_layout()
plt.savefig('line_chart.png', dpi=150, bbox_inches='tight')
plt.close()
```

### Scatter plot

```python
fig, ax = plt.subplots(figsize=(10, 6))
sns.scatterplot(data=df, x='col_x', y='col_y', hue='category_col', 
                palette='Set1', alpha=0.7, s=60, ax=ax)
ax.set_title('Relationship Between X and Y', fontsize=14)
ax.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.savefig('scatter.png', dpi=150, bbox_inches='tight')
plt.close()
```

### Correlation heatmap

```python
fig, ax = plt.subplots(figsize=(10, 8))
corr = df.select_dtypes(include='number').corr()
sns.heatmap(corr, annot=True, cmap='RdBu_r', center=0, fmt='.2f', 
            square=True, linewidths=0.5, ax=ax, 
            annot_kws={'fontsize': 9})
ax.set_title('Correlation Matrix', fontsize=14)
plt.tight_layout()
plt.savefig('correlation_heatmap.png', dpi=150, bbox_inches='tight')
plt.close()
```

### Box plot

```python
fig, ax = plt.subplots(figsize=(10, 6))
sns.boxplot(data=df, x='category_col', y='numeric_col', 
            palette='Set2', ax=ax)
ax.set_title('Distribution by Category', fontsize=14)
ax.set_xticklabels(ax.get_xticklabels(), rotation=45, ha='right')
plt.tight_layout()
plt.savefig('box_plot.png', dpi=150, bbox_inches='tight')
plt.close()
```

### Multi-panel figure

```python
fig, axes = plt.subplots(2, 2, figsize=(14, 10))

# Panel 1: Histogram
sns.histplot(data=df, x='num_col', kde=True, ax=axes[0,0], color='#4F46E5')
axes[0,0].set_title('Distribution')

# Panel 2: Bar chart
counts = df['cat_col'].value_counts().head(5)
axes[0,1].barh(counts.index[::-1], counts.values[::-1], color='#7C3AED')
axes[0,1].set_title('Top 5 Categories')

# Panel 3: Scatter
sns.scatterplot(data=df, x='num_col1', y='num_col2', ax=axes[1,0], alpha=0.6)
axes[1,0].set_title('X vs Y')

# Panel 4: Heatmap
corr = df.select_dtypes(include='number').corr()
sns.heatmap(corr, annot=True, cmap='RdBu_r', center=0, ax=axes[1,1],
            annot_kws={'fontsize': 8}, square=True)
axes[1,1].set_title('Correlation')

plt.tight_layout()
plt.savefig('multi_panel.png', dpi=150, bbox_inches='tight')
plt.close()
```

## Interactive charts (Plotly)

For interactive visualizations when the user wants to explore:

```python
import plotly.express as px

# Scatter
fig = px.scatter(df, x='col_x', y='col_y', color='category_col',
                 title='Interactive Scatter Plot',
                 hover_data=['hover_col'])
fig.write_html('interactive_scatter.html')

# Bar
fig = px.bar(df, x='category', y='value', title='Interactive Bar Chart',
             color='category', hover_data=['extra_col'])
fig.write_html('interactive_bar.html')

# Line
fig = px.line(df, x='date', y='value', title='Interactive Time Series',
              markers=True)
fig.write_html('interactive_line.html')
```

## Color palette recommendations

- **General**: `Set1`, `Set2`, `Set3` (seaborn)
- **Sequential**: `Blues`, `Greens`, `Viridis`
- **Diverging**: `RdBu_r`, `coolwarm`
- **Categorical**: `tab10`, `Paired`
- **Custom**: Use hex codes like `#4F46E5`, `#7C3AED`, `#2563EB`
