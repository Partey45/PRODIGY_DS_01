# PRODIGY_DS_01 - Population Data Visualization

## Task Description
Create a bar chart or histogram to visualize the distribution of a categorical or continuous variable, such as the distribution of ages or genders in a population.

## Dataset
World Bank Population Data (1960-2024)
- Source: [Prodigy InfoTech Data Science Datasets](https://github.com/Prodigy-InfoTech/data-science-datasets)
- Dataset contains population data for 266 countries and regions across 64 years

## Visualizations Created

### 1. Bar Chart: Top 10 Most Populous Countries (2019)
A bar chart displaying the 10 countries with the largest populations in 2019. This visualization uses a **continuous variable** (population numbers) to compare individual countries.

**Key Findings:**
- The chart shows significant population differences between countries
- Demonstrates the scale of population distribution globally

### 2. Bar Chart: Population Distribution by World Region (2019)
A bar chart comparing total population across different world regions. This visualization uses a **categorical variable** (geographic regions) to show population distribution.

**Key Findings:**
- East Asia & Pacific has the highest population (~2.4 billion)
- South Asia is second with approximately 1.8 billion people
- Sub-Saharan Africa has about 1.1 billion people
- Europe & Central Asia has approximately 920 million people
- Latin America & Caribbean has about 640 million people
- North America has the smallest population among major regions (~370 million)

## Key Insights
- East Asia & Pacific region dominates global population distribution
- There is significant variation in population sizes across world regions
- Regional population patterns reflect both geographic size and population density
- The visualizations demonstrate both categorical (regions) and continuous (population values) data analysis

## Technologies Used
- **Python 3** - Programming language
- **pandas** - Data manipulation and analysis
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization
- **Jupyter Notebook** - Interactive development environment

## Files in This Repository
- `task01_population_analysis.ipynb` - Main Jupyter notebook with analysis and visualizations
- `API_SP.POP.TOTL_DS2_en_csv_v2_174326.csv` - Population dataset
- `README.md` - Project documentation

## How to Run
1. Clone this repository:
```bash
   git clone https://github.com/Partey45/PRODIGY_DS_01.git
   cd PRODIGY_DS_01
```

2. Install required packages:
```bash
   pip install pandas matplotlib seaborn jupyter
```

3. Launch Jupyter Notebook:
```bash
   jupyter notebook
```

4. Open `task01_population_analysis.ipynb` and run all cells

## Author
Prodigy InfoTech Data Science Intern - Task 01

## Acknowledgments
- Dataset provided by Prodigy InfoTech
- World Bank for the original population data