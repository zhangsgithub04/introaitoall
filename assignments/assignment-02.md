# Assignment 2: Data Analysis and Visualization

**Due Date**: [To be set by instructor]  
**Points**: 150  
**Estimated Time**: 4-5 hours  
**Prerequisites**: Basic Python knowledge, familiarity with data handling

## Overview

This assignment focuses on the data analysis skills essential for AI and machine learning projects. You'll work with a real-world dataset to practice data exploration, cleaning, visualization, and drawing insights from data.

## Learning Objectives

By completing this assignment, you will:
- Gain hands-on experience with data preprocessing
- Learn to identify patterns and relationships in data
- Practice creating effective visualizations
- Develop skills in statistical analysis
- Understand the importance of data quality in AI systems

## Dataset Options

Choose **one** of the following datasets:

### Option A: California Housing Dataset
- **Description**: Housing prices in California districts
- **Features**: Location, house age, rooms, population, income
- **Task**: Predict median house values
- **Size**: ~20,000 samples, 8 features

### Option B: Wine Quality Dataset
- **Description**: Physicochemical properties and quality ratings
- **Features**: Acidity, sugar, alcohol content, pH, etc.
- **Task**: Analyze factors affecting wine quality
- **Size**: ~6,000 samples, 11 features

### Option C: Student Performance Dataset
- **Description**: Student achievement in secondary education
- **Features**: Demographics, family background, study habits
- **Task**: Identify factors influencing academic performance
- **Size**: ~1,000 samples, 30 features

## Assignment Components

### Part 1: Data Loading and Initial Exploration (30 points)

1. **Load the dataset** using pandas
2. **Examine the structure**:
   - Dataset shape (rows, columns)
   - Data types of each column
   - First few rows and basic statistics
3. **Identify missing values** and their patterns
4. **Document your findings** with clear explanations

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Load your chosen dataset
df = pd.read_csv('your_dataset.csv')

# Basic exploration
print("Dataset shape:", df.shape)
print("\nData types:")
print(df.dtypes)
print("\nBasic statistics:")
print(df.describe())
```

### Part 2: Data Cleaning and Preprocessing (40 points)

1. **Handle missing values**:
   - Identify missing data patterns
   - Choose appropriate handling strategies
   - Implement your chosen approach
   - Justify your decisions

2. **Detect and handle outliers**:
   - Use statistical methods (IQR, Z-score)
   - Create visualizations to identify outliers
   - Decide whether to remove, transform, or keep outliers

3. **Data type corrections**:
   - Ensure appropriate data types
   - Handle categorical variables
   - Create new features if beneficial

### Part 3: Exploratory Data Analysis (50 points)

1. **Univariate Analysis** (15 points):
   - Distribution of each numerical variable
   - Frequency of categorical variables
   - Summary statistics and interpretations

2. **Bivariate Analysis** (20 points):
   - Relationships between pairs of variables
   - Correlation analysis for numerical variables
   - Cross-tabulations for categorical variables

3. **Multivariate Analysis** (15 points):
   - Correlation matrix and heatmap
   - Identify feature interactions
   - Group-based analysis

### Part 4: Advanced Visualizations (30 points)

Create at least 6 different types of visualizations:

1. **Distribution plots**: Histograms, box plots, violin plots
2. **Relationship plots**: Scatter plots, correlation heatmaps
3. **Categorical plots**: Bar charts, count plots, pie charts
4. **Time series plots** (if applicable): Line plots, seasonal decomposition
5. **Comparative plots**: Side-by-side comparisons, subplots
6. **Advanced plots**: Pair plots, parallel coordinates, or interactive plots

### Requirements for Visualizations:
- Appropriate titles and axis labels
- Clear legends when needed
- Consistent color schemes
- Meaningful insights in captions

## Deliverables

Submit a Jupyter notebook containing:

### 1. Executive Summary (5 pages max)
- Dataset overview and selection rationale
- Key findings and insights
- Recommendations based on analysis
- Limitations and potential improvements

### 2. Technical Analysis (Jupyter Notebook)
- Well-commented code for all analysis steps
- Clear markdown explanations between code cells
- All visualizations with interpretations
- Statistical tests and their results

### 3. Reflection Report (2 pages)
- What surprised you about the data?
- Which analysis techniques were most useful?
- How could this analysis be improved?
- What would you do differently next time?

## Grading Rubric

| Component | Excellent (A) | Good (B) | Satisfactory (C) | Needs Improvement (D/F) |
|-----------|---------------|----------|------------------|-------------------------|
| **Data Exploration** (30 pts) | Comprehensive analysis with insights | Good exploration | Basic analysis | Incomplete or superficial |
| **Data Cleaning** (40 pts) | Systematic, well-justified approach | Good cleaning process | Basic cleaning | Poor or inadequate |
| **Statistical Analysis** (50 pts) | Deep insights, appropriate methods | Good analysis | Basic statistics | Weak or incorrect |
| **Visualizations** (30 pts) | Professional, insightful charts | Good visualizations | Adequate plots | Poor or misleading |
| **Code Quality** (20 pts) | Clean, commented, organized | Well-structured | Functional | Messy or unclear |
| **Documentation** (20 pts) | Clear, professional writing | Good explanations | Adequate | Poor communication |

## Technical Requirements

### Required Libraries
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats
import plotly.express as px  # Optional for interactive plots
from sklearn.preprocessing import StandardScaler
```

### Code Standards
- Use meaningful variable names
- Comment complex operations
- Follow PEP 8 style guidelines
- Handle errors gracefully
- Include docstrings for functions

### Notebook Organization
1. **Introduction**: Dataset description and objectives
2. **Data Loading**: Import and initial examination
3. **Data Cleaning**: Preprocessing steps
4. **Exploratory Analysis**: Statistical analysis and insights
5. **Visualizations**: Charts and interpretations
6. **Conclusions**: Summary of findings

## Sample Analysis Structure

```python
# 1. Data Loading and Overview
def load_and_explore_data(filepath):
    """Load dataset and provide basic overview"""
    df = pd.read_csv(filepath)
    print(f"Dataset shape: {df.shape}")
    print(f"Columns: {list(df.columns)}")
    return df

# 2. Missing Value Analysis
def analyze_missing_values(df):
    """Analyze patterns in missing data"""
    missing = df.isnull().sum()
    missing_percent = (missing / len(df)) * 100
    missing_df = pd.DataFrame({
        'Missing_Count': missing,
        'Missing_Percent': missing_percent
    })
    return missing_df[missing_df.Missing_Count > 0]

# 3. Outlier Detection
def detect_outliers(df, column):
    """Detect outliers using IQR method"""
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    outliers = df[(df[column] < lower_bound) | (df[column] > upper_bound)]
    return outliers
```

## Tips for Success

### Data Exploration
1. **Start simple**: Basic statistics before complex analysis
2. **Ask questions**: What patterns do you expect to find?
3. **Be systematic**: Follow a consistent approach
4. **Document everything**: Explain your reasoning

### Visualization Best Practices
1. **Choose appropriate chart types** for your data
2. **Use color meaningfully** to highlight insights
3. **Keep it simple** - avoid cluttered visualizations
4. **Tell a story** with your charts

### Common Pitfalls to Avoid
- Ignoring data quality issues
- Over-interpreting correlation as causation
- Creating misleading visualizations
- Not validating assumptions
- Insufficient documentation

## Extension Opportunities (Bonus Points)

### Advanced Analysis (+10 points)
- Principal Component Analysis (PCA)
- Clustering analysis
- Statistical hypothesis testing
- Time series decomposition (if applicable)

### Interactive Visualizations (+5 points)
- Plotly interactive charts
- Dashboard creation with Dash
- Geographic visualizations (if location data available)

### Machine Learning Preview (+10 points)
- Simple prediction model
- Feature importance analysis
- Model performance visualization

## Resources

### Documentation
- [Pandas User Guide](https://pandas.pydata.org/docs/user_guide/)
- [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/index.html)
- [Seaborn Gallery](https://seaborn.pydata.org/examples/index.html)

### Statistical Methods
- Descriptive vs. Inferential Statistics
- Correlation vs. Causation
- Statistical Significance Testing
- Data Distribution Types

### Best Practices
- Data Visualization Principles
- Exploratory Data Analysis Workflow
- Statistical Analysis Guidelines
- Python Coding Standards

## Submission Guidelines

### File Naming
- Notebook: `lastname_firstname_assignment2.ipynb`
- Data file: Include if using custom dataset
- README: Setup instructions if needed

### Submission Checklist
- [ ] All code cells run without errors
- [ ] Visualizations display correctly
- [ ] Markdown cells provide clear explanations
- [ ] Executive summary is complete
- [ ] All requirements addressed
- [ ] Code is well-commented
- [ ] Professional presentation

Good luck with your data analysis adventure!
