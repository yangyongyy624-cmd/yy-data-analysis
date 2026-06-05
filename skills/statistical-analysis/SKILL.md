# Statistical Analysis

Run statistical tests and analysis using pandas and scipy.

## When to use

User asks to:
- Test if groups are different
- Check if variables are correlated
- Find statistical significance
- Run regression analysis
- Perform hypothesis testing

## Test selection guide

| Question | Variables | Test |
|---|---|---|
| Is the mean different from a value? | 1 numeric | One-sample t-test |
| Are two group means different? | 1 numeric + 1 binary (2 groups) | Independent t-test |
| Before vs after same subjects? | 1 numeric + paired | Paired t-test |
| Are 3+ group means different? | 1 numeric + 1 categorical (3+ groups) | ANOVA |
| Is there a relationship between two numeric variables? | 2 numeric | Pearson/Spearman correlation |
| Are categorical variables related? | 2 categorical | Chi-square test |
| Is the distribution normal? | 1 numeric | Shapiro-Wilk / KS test |
| Predict a numeric outcome? | Multiple predictors | Linear regression |

## Normality check (always do first)

```python
from scipy import stats

# Shapiro-Wilk test (for n < 5000)
stat, p_value = stats.shapiro(df['column'].dropna())
print(f"Shapiro-Wilk: statistic={stat:.4f}, p={p_value:.4f}")
if p_value < 0.05:
    print("Data is NOT normally distributed")
else:
    print("Data appears normally distributed")

# If not normal, use non-parametric tests (Mann-Whitney, Kruskal-Wallis)
```

## Independent t-test (2 groups)

```python
from scipy import stats

group_a = df[df['group'] == 'A']['value']
group_b = df[df['group'] == 'B']['value']

# Check equal variance first
_, levene_p = stats.levene(group_a, group_b)
equal_var = levene_p > 0.05

t_stat, p_value = stats.ttest_ind(group_a, group_b, equal_var=equal_var)
print(f"t = {t_stat:.3f}, p = {p_value:.4f}")

# Effect size (Cohen's d)
pooled_std = np.sqrt((group_a.std()**2 + group_b.std()**2) / 2)
cohens_d = (group_a.mean() - group_b.mean()) / pooled_std
print(f"Cohen's d = {cohens_d:.3f}")
# Interpretation: 0.2 = small, 0.5 = medium, 0.8 = large
```

## Paired t-test (before/after)

```python
before = df['before_col']
after = df['after_col']

t_stat, p_value = stats.ttest_rel(before, after)
print(f"t = {t_stat:.3f}, p = {p_value:.4f}")

# Effect size
mean_diff = (after - before).mean()
std_diff = (after - before).std()
cohens_d = mean_diff / std_diff
print(f"Cohen's d (paired) = {cohens_d:.3f}")
```

## ANOVA (3+ groups)

```python
from scipy import stats

groups = [df[df['group'] == g]['value'].dropna() for g in df['group'].unique()]
f_stat, p_value = stats.f_oneway(*groups)
print(f"F = {f_stat:.3f}, p = {p_value:.4f}")

# Post-hoc test (Tukey HSD)
import statsmodels.stats.multicomp as mc
comp = mc.MultiComparison(df['value'], df['group'])
result = comp.tukeyhsd()
print(result.summary())
```

## Correlation

```python
# Pearson (both variables normal)
r, p = stats.pearsonr(df['col_x'], df['col_y'])
print(f"Pearson r = {r:.3f}, p = {p:.4f}")

# Spearman (non-parametric, always safe)
r, p = stats.spearmanr(df['col_x'], df['col_y'])
print(f"Spearman rho = {r:.3f}, p = {p:.4f}")

# Correlation matrix with significance
corr_matrix = df.select_dtypes(include='number').corr()
```

## Chi-square test

```python
from scipy import stats
import pandas as pd

ct = pd.crosstab(df['cat_col1'], df['cat_col2'])
chi2, p, dof, expected = stats.chi2_contingency(ct)
print(f"Chi2 = {chi2:.3f}, p = {p:.4f}, df = {dof}")
print(f"Expected frequencies:\n{expected}")

# Cramer's V (effect size)
n = ct.sum().sum()
min_dim = min(ct.shape) - 1
cramers_v = np.sqrt(chi2 / (n * min_dim))
print(f"Cramer's V = {cramers_v:.3f}")
```

## Linear regression

```python
from scipy import stats

# Simple linear regression
slope, intercept, r_value, p_value, std_err = stats.linregress(df['x'], df['y'])
print(f"y = {intercept:.3f} + {slope:.3f}x")
print(f"R-squared = {r_value**2:.3f}, p = {p_value:.4f}")

# Or use statsmodels for detailed output
import statsmodels.api as sm

X = sm.add_constant(df[['predictor1', 'predictor2']])
model = sm.OLS(df['outcome'], X).fit()
print(model.summary())
```

## Effect size interpretation

| Measure | Small | Medium | Large |
|---|---|---|---|
| Cohen's d | 0.2 | 0.5 | 0.8 |
| Pearson r | 0.1 | 0.3 | 0.5 |
| Cramer's V | 0.1 | 0.3 | 0.5 |

## Reporting format

Always report:
1. **Test name** and why it was chosen
2. **Test statistic** (t, F, chi2, r) with degrees of freedom
3. **p-value** (exact value, not just "p < 0.05")
4. **Effect size** with interpretation
5. **Practical significance** — what does this mean in plain language?
