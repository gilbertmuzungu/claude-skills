# 🧠 Claude Skills by Gilbert Karani Muzungu

A collection of custom Claude AI skills built for data professionals. Each skill is a plug-and-play instruction set that supercharges Claude with specialized expertise — no coding required to install.

> **Portfolio:** [gilbert-karani-muzungu.netlify.app](https://gilbert-karani-muzungu.netlify.app)  
> **GitHub:** [github.com/gilbertmuzungu](https://github.com/gilbertmuzungu)

---

## 📦 What Is a Claude Skill?

A Claude Skill is a custom instruction file (`.skill`) that you install into Claude AI to give it a specific, expert-level capability. Think of it like installing an app — once installed, Claude automatically activates the skill whenever your request matches its purpose.

**Skills are built with:**
- A trigger description (tells Claude *when* to use the skill)
- Step-by-step operational instructions (tells Claude *how* to behave)
- Output requirements (defines exactly what Claude should produce)

---

## 🗂️ Skills in This Repository

| Skill | Description | Best For |
|-------|-------------|----------|
| [Data Cleaning Specialist](./skills/data-cleaning-specialist/) | Full audit + automated cleaning of messy datasets | Analysts, Data Engineers |

---

## 🧹 Skill 1: Data Cleaning Specialist

### What It Does
Transforms messy, raw datasets into clean, analysis-ready files. Give it a dirty CSV or Excel file and it will:

1. **Audit** the dataset — missing values, duplicates, type errors, outliers
2. **Clean** it systematically — 8-step workflow covering every common data quality issue
3. **Report** exactly what was changed — rows removed, nulls filled, transformations applied

### How to Install

**Step 1:** Download the skill file:  
👉 [`data-cleaning-specialist.skill`](./skills/data-cleaning-specialist/data-cleaning-specialist.skill)

**Step 2:** In Claude.ai, go to:  
`Settings → Skills → Install Skill → Upload File`

**Step 3:** Upload the `.skill` file. Done.

### How to Use It
Once installed, simply upload any messy CSV or Excel file and say:

```
Perform a full audit and clean this dataset for analysis.
```

Claude will automatically activate the skill and return:
- ✅ A complete Python/Pandas cleaning script
- ✅ A Cleanliness Report table

### What Gets Cleaned

| Issue | How It's Handled |
|-------|-----------------|
| Missing values | Mean/median/mode or forward-fill (context-aware) |
| Duplicate rows | Exact + primary-key deduplication |
| Wrong data types | Auto-cast (strings → dates, numerics, booleans) |
| Inconsistent labels | Normalized (e.g. "NY", "new york" → "New York") |
| Outliers | IQR + Z-score detection, Winsorization by default |
| Logical errors | Domain-aware checks (negative ages, inverted dates, etc.) |
| Messy column names | Standardized to `snake_case` |

### Cleaning Workflow (8 Steps)
```
Step 1 → Structural Repair      (whitespace, snake_case, empty drops)
Step 2 → Schema Enforcement     (type casting)
Step 3 → Deduplication          (exact + key-based)
Step 4 → Format Standardization (categorical normalization)
Step 5 → Missing Value Imputation
Step 6 → Outlier Detection & Treatment
Step 7 → Logical Consistency Checks
Step 8 → Statistical Validation
```

### Sample Output

**Python Script (auto-generated):**
```python
import pandas as pd
import numpy as np

df = pd.read_csv("your_file.csv")

# Structural repair
df.columns = df.columns.str.strip().str.lower().str.replace(' ', '_')
df.dropna(how='all', inplace=True)

# Deduplication
df.drop_duplicates(inplace=True)

# Type casting
df['order_date'] = pd.to_datetime(df['order_date'], errors='coerce')
df['revenue'] = pd.to_numeric(df['revenue'], errors='coerce')

# Outlier capping (IQR)
Q1 = df['revenue'].quantile(0.25)
Q3 = df['revenue'].quantile(0.75)
IQR = Q3 - Q1
df['revenue'] = df['revenue'].clip(Q1 - 1.5*IQR, Q3 + 1.5*IQR)

df.to_csv("your_file_cleaned.csv", index=False)
```

**Cleanliness Report (auto-generated):**
| Metric | Value |
|--------|-------|
| Original row count | 1,200 |
| Rows removed (duplicates) | 34 |
| Rows removed (outliers) | 0 (capped) |
| Nulls filled | 87 |
| Columns type-cast | order_date, revenue, quantity |
| Labels normalized | region, status |
| Final row count | 1,166 |

---

## 🔧 Skill File Structure

```
skills/
└── data-cleaning-specialist/
    ├── SKILL.md                        ← Full skill instructions (human-readable)
    └── data-cleaning-specialist.skill  ← Installable skill file for Claude.ai
```

---

## 🚀 More Skills Coming

Skills in development:
- **SQL Query Optimizer** — Rewrite slow queries with performance explanations
- **Power BI Report Auditor** — Audit DAX measures and report structure
- **KPI Dashboard Builder** — Generate business metric dashboards from raw data
- **EDA Specialist** — Full exploratory data analysis with visualizations

---

## 📬 Connect

**Gilbert Karani Muzungu** — Data & Business Analyst  
📍 Nakuru, Kenya  
🔗 [LinkedIn](https://www.linkedin.com/in/gilbert-karani) | [Portfolio](https://gilbert-karani-muzungu.netlify.app) | [Upwork](https://www.upwork.com)
