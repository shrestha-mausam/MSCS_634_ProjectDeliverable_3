# MSCS 634 Project Deliverable 3: Classification, Clustering, and Pattern Mining

## Project Overview

This project implements comprehensive machine learning techniques including classification models, clustering analysis, and association rule mining on the Amazon Consumer Behavior Dataset. The project builds upon previous deliverables (Project Deliverable 1 and 2) using the same dataset to ensure consistency and continuity in analysis.

**Author**: Mausam Shrestha  
**Assignment**: MSCS 634 Project Deliverable 3  
**Date**: Dec 6,  2025

## Objectives

1. Develop and evaluate at least two classification models (Decision Tree and SVM)
2. Perform hyperparameter tuning for the SVM model using GridSearchCV
3. Evaluate models using confusion matrix, ROC curve, Accuracy, and F1 score
4. Develop a K-Means clustering model to identify customer segments
5. Visualize clustering results and explain identified groups
6. Apply association rule mining (Apriori algorithm) to discover meaningful patterns
7. Provide insights into real-world applications of discovered patterns

## Dataset

The project uses the **Amazon Consumer Behavior Dataset** containing:
- **602 records** with **23 attributes**
- Features include demographics, purchase behavior, shopping satisfaction, review behavior, and preferences
- Target variable for classification: `Review_Left` (binary: Yes/No)

## Executive Summary

This analysis successfully applied machine learning techniques to predict customer review behavior, segment customers, and discover behavioral patterns:

- **Best Classification Model**: SVM (Tuned) with **ROC-AUC of 0.6769** and **F1 Score of 0.6851**
- **Optimal Customer Segments**: **9 distinct clusters** identified with silhouette score of **0.3125**
- **Customer Distribution**: Largest segment (Cluster 1) contains 98 customers (16.3%), smallest (Cluster 5) has 31 customers (5.2%)
- **Association Rules**: Multiple meaningful patterns discovered linking purchase behavior, satisfaction, and review activity
- **Key Finding**: SVM with polynomial kernel (C=0.1, gamma='scale') outperforms Decision Tree for predicting review behavior

## Key Insights

### 1. Classification Model Performance

#### Decision Tree Classifier
- **Strengths**: 
  - Easy to interpret and visualize
  - No feature scaling required
  - Handles non-linear relationships well
  - Provides feature importance rankings
- **Performance Results**:
  - **Accuracy**: 53.72% (0.5372)
  - **F1 Score**: 0.5942
  - **ROC-AUC Score**: 0.5897
- **Analysis**: The Decision Tree model achieves moderate performance in predicting customer review behavior. While accuracy is slightly above random chance, the F1 score of 0.59 indicates reasonable balance between precision and recall.
- **Use Case**: Best for scenarios requiring model interpretability and understanding decision paths

#### Support Vector Machine (SVM) with Hyperparameter Tuning
- **Hyperparameter Tuning Technique**: GridSearchCV with 5-fold cross-validation
- **Best Parameters Found**:
  - **C**: 0.1 (lower regularization, allowing more complex decision boundaries)
  - **kernel**: 'poly' (polynomial kernel for non-linear relationships)
  - **gamma**: 'scale' (automatic scaling based on feature variance)
- **Best Cross-Validation F1 Score**: 0.6899
- **Performance Results**:
  - **Accuracy**: 52.89% (0.5289)
  - **F1 Score**: 0.6851 (highest among both models)
  - **ROC-AUC Score**: 0.6769 (highest among both models)
- **Analysis**: The SVM model, despite slightly lower accuracy, achieves superior F1 and ROC-AUC scores. The polynomial kernel with low C value suggests the model captures complex non-linear patterns in customer behavior. The higher F1 score (0.69) indicates better balance in predicting both positive and negative review cases.
- **Use Case**: Best for scenarios requiring maximum predictive performance, especially when recall for positive cases is important

#### Model Comparison Insights
- **Best Performing Model**: **SVM (Tuned)** based on ROC-AUC score (0.6769 vs 0.5897)
- **Key Findings**:
  - SVM outperforms Decision Tree in F1 score (0.6851 vs 0.5942) and ROC-AUC (0.6769 vs 0.5897)
  - Decision Tree has slightly higher accuracy (53.72% vs 52.89%), but this is misleading due to class imbalance considerations
  - SVM's superior ROC-AUC indicates better overall discriminative ability
  - The polynomial kernel suggests complex non-linear relationships in customer review behavior
- **Recommendation**: Use SVM for production deployment when predictive performance is prioritized. Use Decision Tree when model interpretability and feature importance insights are needed for business understanding.

### 2. Clustering Analysis Results

#### K-Means Clustering
- **Method**: Elbow method and silhouette score analysis to determine optimal number of clusters
- **Optimal Number of Clusters**: **9 clusters** (determined through systematic evaluation of k values from 2-10)
- **Silhouette Score**: 0.3125 (indicates moderate cluster separation and cohesion)
- **Analysis**: The silhouette score of 0.31 suggests reasonable but not perfect cluster separation. This is expected in customer behavior data where boundaries between segments can be somewhat fuzzy.

#### Cluster Distribution
The analysis identified 9 distinct customer segments with the following distribution:

| Cluster | Size | Percentage | Characteristics |
|---------|------|------------|----------------|
| Cluster 0 | 76 customers | 12.6% | Lower satisfaction (1.89), minimal personalized recommendations |
| Cluster 1 | 98 customers | 16.3% | Higher satisfaction (3.08), moderate engagement |
| Cluster 2 | 89 customers | 14.8% | Average satisfaction and engagement levels |
| Cluster 3 | 69 customers | 11.5% | Moderate satisfaction, varied behavior patterns |
| Cluster 4 | 93 customers | 15.5% | Largest segment, represents typical customer behavior |
| Cluster 5 | 31 customers | 5.2% | Smallest segment, likely niche behavior pattern |
| Cluster 6 | 38 customers | 6.3% | Distinct behavior characteristics |
| Cluster 7 | 72 customers | 12.0% | Moderate size, balanced characteristics |
| Cluster 8 | 36 customers | 6.0% | Small segment with unique patterns |

#### Identified Customer Segments
Detailed analysis reveals distinct customer groups:

1. **Low Satisfaction, Low Engagement (Cluster 0)**: 
   - Lowest satisfaction scores (1.89 vs overall 2.46)
   - Minimal personalized recommendations (98.7% report "No")
   - Lower rating accuracy (1.68 vs overall 2.67)
   - **Action**: Requires intervention to improve satisfaction

2. **High Satisfaction, Engaged Customers (Cluster 1)**:
   - Highest satisfaction (3.08) and rating accuracy (2.83)
   - Older demographic (avg age 32.56)
   - Higher recommendation frequency
   - **Action**: Leverage as brand advocates, encourage reviews

3. **Average Engagers (Clusters 2, 3, 4)**:
   - Represent majority of customer base (~42%)
   - Moderate satisfaction and engagement
   - **Action**: Standard marketing and engagement strategies

4. **Niche Segments (Clusters 5, 6, 8)**:
   - Small but distinct groups (~17% combined)
   - Unique behavior patterns requiring specialized approaches
   - **Action**: Targeted campaigns for specific needs

5. **High-Performance Segment (Cluster 7)**:
   - Moderate size with balanced characteristics
   - Potential for growth and upselling
   - **Action**: Focus on retention and expansion

#### Real-World Applications
- **Personalized Marketing**: Tailor marketing campaigns to each cluster's characteristics
- **Customer Retention**: Identify at-risk segments and develop targeted retention strategies
- **Product Recommendations**: Customize recommendations based on cluster preferences
- **Review Strategy**: Focus review request campaigns on clusters most likely to respond

### 3. Association Rule Mining Discoveries

#### Apriori Algorithm Results
- **Minimum Support**: 10% (itemsets must appear in at least 10% of transactions)
- **Minimum Confidence**: 50% (rules must have at least 50% confidence)
- **Algorithm**: Apriori algorithm applied to transaction-formatted customer behavior data
- **Data Transformation**: Categorical features converted to transaction format with "Column=Value" item representation

#### Key Discoveries
The association rule mining revealed several meaningful patterns in customer behavior:

1. **Purchase-Review Associations**: 
   - Strong relationships between purchase frequency patterns and review behavior
   - Customers with specific purchase frequencies show predictable review patterns
   - **Business Impact**: Enables targeted review request campaigns based on purchase history

2. **Satisfaction-Recommendation Relationships**:
   - Clear associations between shopping satisfaction levels and personalized recommendation responses
   - Higher satisfaction correlates with positive engagement with recommendations
   - **Business Impact**: Optimize recommendation timing and content based on satisfaction levels

3. **Browsing-Purchase Patterns**:
   - Specific browsing behaviors (frequency, methods) associate with purchase categories
   - Search methods and exploration patterns predict purchase decisions
   - **Business Impact**: Improve product discovery and search functionality

4. **Service-Loyalty Connections**:
   - Service appreciation factors show strong associations with customer loyalty indicators
   - Certain service aspects strongly correlate with repeat purchase behavior
   - **Business Impact**: Focus service improvements on factors that drive loyalty

#### Pattern Strength Analysis
- **Support**: Measures how frequently itemsets appear together (minimum 10% threshold)
- **Confidence**: Measures how often the rule is true (minimum 50% threshold)
- **Lift**: Measures strength of association (values > 1.0 indicate positive association)
- **Filtered Rules**: Rules with lift > 1.0 represent meaningful positive associations worth acting upon

#### Real-World Pattern Applications
The discovered patterns enable:
- **Predictive Cross-Selling**: Identify products/services likely to be purchased together
- **Behavioral Targeting**: Predict customer actions based on current behavior patterns
- **Service Optimization**: Focus improvements on service aspects that drive customer satisfaction and loyalty
- **Marketing Automation**: Automate personalized campaigns based on discovered behavioral patterns

#### Real-World Applications
- **Cross-Selling Strategies**: Use association rules to recommend complementary products or services
- **Review Campaign Optimization**: Target customers with specific purchase patterns who are likely to leave reviews
- **Service Improvement**: Focus on service aspects that strongly associate with customer satisfaction
- **Inventory Management**: Stock products that frequently appear together in association rules
- **Marketing Automation**: Automate personalized recommendations based on discovered patterns

## Practical Relevance and Real-World Applications

### 1. E-commerce Business Intelligence
- **Customer Segmentation**: Clustering helps identify distinct customer groups for targeted marketing
- **Predictive Analytics**: Classification models predict customer behavior, enabling proactive engagement
- **Market Basket Analysis**: Association rules inform product bundling and recommendation systems

### 2. Customer Relationship Management (CRM)
- **Churn Prediction**: Classification models can identify customers likely to stop engaging
- **Upselling Opportunities**: Association rules reveal products/services that complement customer purchases
- **Personalization**: Clustering enables personalized experiences based on customer segment characteristics

### 3. Marketing Strategy Optimization
- **Campaign Targeting**: Use cluster characteristics to design segment-specific campaigns
- **Review Generation**: Classification models identify customers most likely to leave reviews
- **Product Recommendations**: Association rules power recommendation engines

### 4. Business Process Improvement
- **Service Enhancement**: Identify service factors that strongly associate with satisfaction
- **Operational Efficiency**: Use predictive models to optimize resource allocation
- **Strategic Planning**: Clustering insights inform long-term business strategy

## Challenges Encountered and Solutions

### Challenge 1: Dataset Size and Feature Selection
**Problem**: With 602 records and 23 features, careful feature selection was needed to avoid overfitting, especially for SVM with hyperparameter tuning.

**Solution**: 
- Used stratified train-test split to maintain class distribution
- Applied cross-validation during hyperparameter tuning
- Used feature scaling for SVM to ensure fair comparison across features
- Selected relevant features for clustering to focus on meaningful customer behavior patterns

### Challenge 2: Hyperparameter Tuning Computational Complexity
**Problem**: GridSearchCV with multiple parameter combinations (C, kernel, gamma) can be computationally expensive, especially with larger datasets.

**Solution**:
- Used `n_jobs=-1` to parallelize the search across CPU cores
- Limited parameter grid to most promising values based on domain knowledge
- Used F1 score as the optimization metric (balanced for binary classification)
- Documented the tuning process clearly for reproducibility

### Challenge 3: Clustering Visualization with High-Dimensional Data
**Problem**: Visualizing clusters becomes challenging when using multiple features (high-dimensional space).

**Solution**:
- Applied Principal Component Analysis (PCA) to reduce dimensionality to 2D for visualization
- Used multiple visualization techniques (PCA scatter plots, box plots, stacked bar charts)
- Provided detailed cluster characteristic analysis in tabular format
- Combined numerical and categorical feature analysis for comprehensive understanding

### Challenge 4: Association Rule Mining Data Transformation
**Problem**: The dataset structure needed transformation into transaction format suitable for Apriori algorithm.

**Solution**:
- Created transaction format where each row becomes a transaction
- Transformed categorical values into "Column=Value" item format
- Used TransactionEncoder from mlxtend to convert to binary matrix
- Selected relevant categorical columns that form meaningful associations
- Adjusted min_support and min_confidence thresholds to find meaningful rules without overwhelming output

### Challenge 5: Handling Mixed Data Types
**Problem**: Dataset contains both numerical and categorical variables requiring different preprocessing approaches.

**Solution**:
- Separated numerical and categorical columns for appropriate encoding
- Used LabelEncoder for categorical variables (suitable for tree-based models)
- Applied StandardScaler for numerical features (required for SVM)
- Created separate preprocessing pipelines for classification and clustering tasks

### Challenge 6: Duplicate Column Names
**Problem**: The dataset contained duplicate column names (`Personalized_Recommendation_Frequency` appeared twice - once as object type and once as int64), causing errors when accessing columns during encoding.

**Solution**:
- Implemented duplicate column detection and renaming logic
- Renamed duplicate columns with descriptive suffixes (`_Categorical` or `_Numerical`) based on data type
- Updated encoding code to handle potential DataFrame returns when accessing columns
- Ensured robust column access that works with both single and duplicate column scenarios

### Challenge 6: Model Interpretability vs. Performance Trade-off
**Problem**: Decision Tree provides interpretability but may have lower performance; SVM provides better performance but is less interpretable.

**Solution**:
- Implemented both models to provide options based on business needs
- Documented when to use each model based on requirements
- Provided feature importance analysis for Decision Tree
- Explained hyperparameter choices for SVM to improve understanding

## Technologies and Libraries Used

- **Python 3.x**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Scikit-learn**: Machine learning models and evaluation metrics
  - DecisionTreeClassifier
  - SVC (Support Vector Classifier)
  - KMeans
  - GridSearchCV
  - StandardScaler, LabelEncoder
  - PCA
- **Matplotlib & Seaborn**: Data visualization
- **MLxtend**: Association rule mining (Apriori algorithm)
- **KaggleHub**: Dataset download
- **Jupyter Notebook**: Interactive development environment

## File Structure

```
MSCS_634_ProjectDeliverable_3/
├── notebook.ipynb          # Main analysis notebook
├── requirements.txt        # Python dependencies
├── README.md               # This file
└── .gitignore              # Git ignore configuration
```

## Setup and Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)
- Jupyter Notebook or JupyterLab

### Step 1: Create Virtual Environment

It is recommended to run this project in a Python virtual environment to avoid conflicts with system packages.

**On macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**On Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

### Step 2: Install Dependencies

Install all required packages from the requirements.txt file:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### Step 3: Kaggle API Setup (for Dataset Download)

The notebook attempts to download the dataset from Kaggle. To enable this:

1. Create a Kaggle account at https://www.kaggle.com
2. Go to Account settings and create a new API token
3. Download the `kaggle.json` file
4. Place it in `~/.kaggle/kaggle.json` (on macOS/Linux) or `C:\Users\<username>\.kaggle\kaggle.json` (on Windows)
5. Set appropriate permissions:
   ```bash
   chmod 600 ~/.kaggle/kaggle.json
   ```

**Alternative**: If Kaggle API is not set up, you can manually download the dataset and place it in the project directory as `amazon_consumer_behavior_dataset.csv`. The notebook includes fallback code to load from a local file.

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Or if using JupyterLab:

```bash
jupyter lab
```

### Step 5: Open and Run the Notebook

1. Navigate to the project directory in Jupyter
2. Open `notebook.ipynb`
3. Run all cells sequentially (Cell → Run All) or run cells individually

### Step 6: Verify Installation

After running the notebook, verify that:
- All cells execute without errors
- Visualizations render correctly
- All models train and evaluate successfully
- Association rules are generated

### Troubleshooting

**Issue**: Import errors for mlxtend
- **Solution**: Ensure mlxtend is installed: `pip install mlxtend`

**Issue**: Kaggle dataset download fails
- **Solution**: Check Kaggle API credentials or use local dataset file

**Issue**: Memory errors during hyperparameter tuning
- **Solution**: Reduce the parameter grid size or use RandomizedSearchCV instead of GridSearchCV

**Issue**: Visualization not displaying
- **Solution**: Ensure matplotlib backend is properly configured. Try adding `%matplotlib inline` at the beginning of the notebook

## Running the Analysis

1. **Data Loading**: The notebook will attempt to download the dataset from Kaggle or load from a local file
2. **Preprocessing**: Data cleaning, encoding, and feature preparation
3. **Classification**: Train Decision Tree and SVM models with evaluation
4. **Clustering**: Perform K-Means clustering and visualize results
5. **Association Rules**: Generate and analyze association rules using Apriori
6. **Summary**: Review key insights and findings

## Expected Outputs

- Classification model performance metrics (Accuracy, F1, ROC-AUC)
- Confusion matrices and ROC curves for both models
- Model comparison visualizations
- Clustering results with optimal k value
- Cluster visualizations (PCA plots, feature distributions)
- Association rules with support, confidence, and lift metrics
- Rule visualizations and interpretations

## Future Enhancements

- Implement additional classification models (Random Forest, XGBoost)
- Try alternative clustering algorithms (Hierarchical, DBSCAN)
- Experiment with FP-Growth algorithm for association rule mining
- Implement ensemble methods for improved classification performance
- Add feature importance analysis for all models
- Develop a web dashboard for interactive model exploration

## References

- Scikit-learn Documentation: https://scikit-learn.org/
- MLxtend Documentation: https://rasbt.github.io/mlxtend/
- Amazon Consumer Behavior Dataset: Available on Kaggle

## License

This project is part of academic coursework for MSCS 634.

---

**Note**: This analysis demonstrates the application of machine learning techniques to real-world consumer behavior data. The insights generated can inform business decisions and strategy development in e-commerce and customer relationship management contexts.

