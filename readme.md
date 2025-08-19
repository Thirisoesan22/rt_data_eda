## 📊 EDA Analyzing and Visualizing 3 Months Ticket Data (April, May, June, 2025)

### 🔹 `Dataset`
- Original 3 months data are under `dataset` directory.
- In this repo, the original dataset is not included in this GitHub repository due to
company privacy restrictions.


### 🔹 `filter_dataset.ipynb`

- Filters out irrelevant or incorrect tickets before any data preparation begins.
- Removes:
  - Infrastructure-related tickets  
  - Insurance-related tickets  
  - Cancelled tickets
  - Wrong tickets  
  - Duplicate tickets
- Then, the filtered data are saved under `filtered_dataset` directory.

### 🔹 `analyzing_1.ipynb`
- Categorizing tickets problems
- visualize townships that have experienced a significant increase—over 40%—in 'Connection Issue' ticket counts over the three-month period

### 🔹 `analyzing_2.ipynb`
- Analyze each tk problem category
- Analyze life time distribution of each tk problem category
- Analyze reopened tickets within 3 months
- Analyze 'Repeated Outages' via 'Townships'

### 🔹 `olt_visualization.ipynb`
- Visualize increase, decrease, unstable trend of fiber olt across townships within 3 months.

### 📝 april-june-2025-rt-data-analysis.pdf
This pdf file contains an analysis report of RT data from April to June 2025.

