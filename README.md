# DA5401 Assignment 5: Visualizing Data Veracity Challenges in Multi-Label Classification


- **Name**: Rishabh Gupta  
- **Roll Number**: DA25M024  

---

## Project Overview

This assignment explores **manifold learning** techniques for high-dimensional data visualization using the **Yeast gene expression dataset**.  
The primary goal is to identify and analyze **data veracity challenges** — such as **noisy labels**, **outliers**, and **hard-to-learn regions** — by leveraging **t-SNE** and **Isomap** visualizations.

---

## Dataset

- **Dataset Name**: Yeast Dataset (Converted from `.arff` to `.csv`)
- **Description**: Contains gene expression features and their corresponding functional categories.
- **Preprocessing Steps**:
  - Conversion from ARFF to CSV format  
  - Label simplification into broader functional categories  
  - Feature normalization and scaling  
  - Removal of irrelevant or missing entries  

---

## Essential Files for Evaluation

1. **assignment_5.ipynb**  
   – Main Jupyter Notebook containing:
     - Data preprocessing steps  
     - Implementation of t-SNE and Isomap  
     - Annotated visualizations  
     - Comprehensive markdown explanations for each task  

2. **README.md**  
   – This documentation file.

3. **yeast.csv**  
   – Dataset used for all visualizations and analyses.   

---

## Implementation Details

### Key Libraries Used
- **pandas**, **numpy** → Data loading and manipulation  
- **matplotlib**, **seaborn** → Plotting and annotation  
- **scikit-learn** → t-SNE and Isomap implementations  
- **StandardScaler** → Data normalization  

---

### Approach

1. **Data Preparation**
   - Load and clean the dataset.  
   - Normalize features and simplify labels.  

2. **t-SNE Visualization (Part B)**
   - Perform dimensionality reduction using t-SNE with different perplexities.  
   - Choose the optimal perplexity (≈30) based on visual separation.  
   - Identify and annotate:
     - **Noisy/Ambiguous Labels** (points mixed within other clusters)
     - **Outliers** (isolated samples near edges)
     - **Hard-to-Learn Regions** (zones of overlapping colors)

3. **Isomap Visualization (Part C)**
   - Apply Isomap to reveal the **global manifold structure**.  
   - Compare t-SNE (local relationships) with Isomap (global geometry).  
   - Discuss curvature and nonlinear separability.

  

---

## How to Run the Code

1. Ensure you have all required Python libraries installed:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
