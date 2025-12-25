# Amazon Sales & Customer Performance Analysis

A data analysis project exploring Amazon product sales data, focusing on discounts, ratings, and customer reviews.

## 📁 Project Structure

```
Amazon_sales/
├── README.md
├── Sales_&_Customer_Performance.ipynb   # Main Jupyter notebook
├── top_discounted_products.csv          # Analysis output
└── Datasets/
    ├── amazon.csv                       # Main dataset (1,467 products)
    ├── category_discount_analysis.csv   # Discount analysis by category
    ├── category_rating_analysis.csv     # Rating analysis by category
    └── top_discounted_products.csv      # Top discounted products
```

## 📊 Dataset Overview

The main dataset (`amazon.csv`) contains **1,467 Amazon product records** with the following fields:

| Column | Description |
|--------|-------------|
| `product_id` | Unique product identifier |
| `product_name` | Product title |
| `category` | Product category hierarchy |
| `discounted_price` | Sale price (₹) |
| `actual_price` | Original price (₹) |
| `discount_percentage` | Discount percentage |
| `rating` | Average customer rating (1-5) |
| `rating_count` | Number of customer ratings |
| `about_product` | Product features and description |
| `user_id` | Reviewer user IDs |
| `user_name` | Reviewer names |
| `review_id` | Review identifiers |
| `review_title` | Review titles |
| `review_content` | Review text content |
| `img_link` | Product image URL |
| `product_link` | Amazon product page URL |

**Product Categories**: Primarily electronics and accessories including USB cables, WiFi adapters, HDMI cables, Smart TVs, and more.

## 🔍 Analysis Performed

The Jupyter notebook performs the following analyses:

### 1. Data Cleaning
- Removing duplicate records
- Converting price columns from string (₹) to numeric
- Converting discount percentage to numeric
- Handling missing values

### 2. Discount Analysis
- **Top 10 Discounted Products**: Products with highest discount percentages
- **Category-wise Discount**: Average discount percentage by product category
- **Price Difference**: Actual vs discounted price comparison

### 3. Rating Analysis
- **Top Rated Products**: Products with highest ratings and rating counts
- **Rating Distribution**: Scatter plot of rating vs rating count

### 4. Visualizations
- Bar chart: Average discount percentage by category
- Scatter plot: Rating vs Rating Count relationship

## 🛠️ Requirements

```
pandas
matplotlib
```

## 🚀 Getting Started

1. **Clone or download** this repository

2. **Install dependencies**:
   ```bash
   pip install pandas matplotlib
   ```

3. **Open the notebook**:
   ```bash
   jupyter notebook Sales_&_Customer_Performance.ipynb
   ```

4. **Run all cells** to execute the analysis

## 📈 Output Files

The analysis generates the following CSV files:

| File | Description |
|------|-------------|
| `top_discounted_products.csv` | Top 10 products by discount percentage |
| `category_discount_analysis.csv` | Average discount per category |
| `category_rating_analysis.csv` | Rating statistics by category |

## 📝 Key Insights

- Products in this dataset have discounts ranging from **13% to 90%**
- Electronics accessories (USB cables, adapters) dominate the catalog
- Average product ratings range from **3.9 to 4.4 stars**
- Some products have over **400,000+ customer ratings**

## 📄 License

This project is for educational and analytical purposes.

---

*Dataset Source: Amazon India Product Data*
