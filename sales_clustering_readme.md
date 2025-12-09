# Sales Data Clustering Analysis Using K-Means

## Project Overview
This project analyzes weekly sales transaction data for 811 products over 52 weeks using K-Means clustering algorithm. The goal is to segment products into distinct groups based on their sales patterns to identify high and low performers.

## Dataset
- **File**: `Sales_Transactions_Dataset_Weekly.csv`
- **Records**: 811 products
- **Features**: 52 weeks of sales data (W0 to W51)
- **Time Period**: 1 year of weekly sales


## Methodology

### 1. Data Loading & Exploration
- Loaded sales transaction dataset with 811 products
- Inspected 107 columns (Product_Code + 52 weeks + normalized features)
- Verified no missing values

### 2. Data Preprocessing
- Extracted only weekly sales columns (W0-W51)
- Removed normalized columns to use raw sales data
- Final feature matrix: 811 products × 52 weeks

### 3. Feature Scaling
- Applied StandardScaler to normalize features
- Ensured mean=0 and std=1 for optimal clustering

### 4. K-Means Clustering
- **Number of Clusters**: 8
- **Random State**: 8
- **Algorithm**: K-Means
- **Iterations**: 8
- **Inertia**: 3359.04

### 5. Cluster Analysis
Performed aggregation using `groupby()` to calculate yearly average sales per cluster.

## Results

### Cluster Distribution

| Cluster | Products | Percentage | Avg Weekly Sales | Category |
|---------|----------|------------|------------------|----------|
| 0 | 303 | 37.4% | 0.41 units | Low Performer |
| 1 | 50 | 6.2% | 35.53 units | High Performer |
| 2 | 43 | 5.3% | 11.89 units | Low Performer |
| 3 | 12 | 1.5% | 21.11 units | High Performer |
| 4 | 113 | 13.9% | 9.19 units | Low Performer |
| 5 | 187 | 23.1% | 3.69 units | Low Performer |
| 6 | 33 | 4.1% | 17.03 units | High Performer |
| 7 | 70 | 8.6% | 32.31 units | High Performer |

### Key Insights
- **High Performers**: Clusters 1, 3, 6, and 7 (165 products, 20.3%)
- **Low Performers**: Clusters 0, 2, 4, and 5 (646 products, 79.7%)
- **Top Cluster**: Cluster 1 with 35.53 units/week average
- **Lowest Cluster**: Cluster 0 with 0.41 units/week average

## Visualizations
The notebook includes:
1. **Cluster Size Distribution** - Bar chart showing product count per cluster
2. **Average Weekly Sales by Cluster** - Performance comparison
3. **Sales Trends Over Time** - Weekly patterns for each cluster
4. **Sales Heatmap** - Cluster characteristics across weeks
5. **Elbow Method** - Optimal cluster number analysis
6. **Silhouette Score** - Clustering quality assessment

## Technologies Used
- **Python 3.x**
- **pandas** - Data manipulation
- **numpy** - Numerical operations
- **scikit-learn** - K-Means clustering, StandardScaler, metrics
- **matplotlib** - Visualization
- **seaborn** - Enhanced visualizations


### Running the Notebook
1. Clone this repository
2. Place the CSV file in the appropriate directory
3. Open the Jupyter notebook
4. Run all cells sequentially

## Key Findings
1. **Product Segmentation**: Successfully grouped 811 products into 8 distinct clusters
2. **Performance Gap**: Significant difference between high performers (35.53 units/week) and low performers (0.41 units/week)
3. **Cluster Concentration**: 60.5% of products fall into two large clusters (0 and 5), indicating many low-performing products
4. **Business Value**: Clusters can help prioritize inventory, marketing, and discontinuation decisions


