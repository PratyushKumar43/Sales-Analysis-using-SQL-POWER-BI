# Sales Analysis with SQL and Power BI

## 📊 Project Overview

This project demonstrates a complete end-to-end business intelligence solution that transforms raw data from the AdventureWorks database into actionable insights using SQL Server and Power BI. The project follows a structured approach to data cleaning, transformation, and visualization to meet specific business requirements.

## 🎯 Business Objective

The primary goal is to improve internet sales reporting by transitioning from static reports to visual dashboards. This solution enables stakeholders to:
- Track sales performance over time
- Identify top-performing products and customers
- Monitor sales trends and patterns
- Make data-driven decisions based on comprehensive analytics

## 🏗️ Project Architecture

```
AdventureWorks Database → SQL Data Cleaning → CSV Exports → Power BI Dashboard
```

### Data Flow:
1. **Source Data**: AdventureWorks2019 database
2. **Data Transformation**: SQL scripts for cleaning and structuring
3. **Data Export**: Cleaned data exported as CSV files
4. **Visualization**: Power BI dashboard for interactive reporting

## 📁 Project Structure

```
├── Business Documents/
│   ├── Business Demand Overview & User Stories.docx
│   └── Example Business Request.docx
├── SQL Scripts/
│   ├── DIM_Calendar_Clean.sql
│   ├── DIM_Customer_Clean.sql
│   ├── DIM_Product_Clean.sql
│   └── FACT_InternetSales_Clean.sql
├── Data Exports/
│   ├── DIM_Calendar_Export.csv
│   ├── DIM_Customer_Export.csv
│   ├── DIM_Product_Export.csv
│   └── FACT_InternetSales_Export.csv
├── Power BI Files/
│   ├── Sales Report.pbix
│   └── Sales Report.pdf
├── External Data/
│   └── Sent Over Data - SalesBudget.xlsx
└── README.md
```

## 🗃️ Data Model

### Dimension Tables

#### 📅 DIM_Calendar
- **Purpose**: Date dimension for time-based analysis
- **Key Fields**: DateKey, Date, Day, Month, Quarter, Year
- **Date Range**: 2019 onwards
- **Features**: Includes month abbreviations for enhanced visualization

#### 👥 DIM_Customer
- **Purpose**: Customer demographic information
- **Key Fields**: CustomerKey, First Name, Last Name, Full Name, Gender
- **Features**: Gender values standardized (M→Male, F→Female)

#### 📦 DIM_Product
- **Purpose**: Product catalog and hierarchy
- **Key Fields**: ProductKey, Product Name, Sub Category, Product Category
- **Features**: Includes product details like color, size, model, and description
- **Hierarchy**: Product Category → Sub Category → Product

### Fact Table

#### 💰 FACT_InternetSales
- **Purpose**: Core sales transaction data
- **Key Fields**: ProductKey, CustomerKey, OrderDateKey, SalesAmount
- **Features**: Filtered for relevant date ranges and sales metrics

## 🔧 SQL Data Transformation

### Key Transformations Applied:

1. **Data Cleaning**:
   - Removed unnecessary columns (commented out with --)
   - Standardized data formats
   - Applied consistent naming conventions

2. **Business Logic**:
   - Gender code translation (M/F to Male/Female)
   - Full name concatenation
   - Date filtering (2019 onwards)
   - Month abbreviation creation

3. **Performance Optimization**:
   - Selected only required columns
   - Applied appropriate filters
   - Maintained referential integrity

## 📊 Power BI Dashboard Features

The Power BI report (`Sales Report.pbix`) includes:

- **Sales Overview**: High-level KPIs and metrics
- **Time Analysis**: Sales trends over time
- **Product Performance**: Top products and categories
- **Customer Analysis**: Customer segmentation and behavior
- **Geographic Analysis**: Sales by location
- **Budget vs Actual**: Comparison with budget data

### Key Visualizations:
- Line charts for trend analysis
- Bar charts for comparative analysis
- Maps for geographic insights
- KPI cards for key metrics
- Tables for detailed data

## 🚀 Getting Started

### Prerequisites:
- SQL Server Management Studio (SSMS)
- AdventureWorks2019 database
- Power BI Desktop
- Basic knowledge of SQL and Power BI

### Setup Instructions:

1. **Database Setup**:
   ```sql
   -- Ensure AdventureWorks2019 database is installed and accessible
   USE AdventureWorksDW2019;
   ```

2. **Run SQL Scripts**:
   - Execute each SQL script in order:
     - `DIM_Calendar_Clean.sql`
     - `DIM_Customer_Clean.sql`
     - `DIM_Product_Clean.sql`
     - `FACT_InternetSales_Clean.sql`

3. **Export Data**:
   - Export query results to CSV files
   - Save in the project directory

4. **Power BI Setup**:
   - Open `Sales Report.pbix`
   - Refresh data connections
   - Update file paths if necessary

## 📈 Business Impact

### Expected Outcomes:
- **Improved Decision Making**: Real-time access to sales data
- **Enhanced Visibility**: Clear view of performance metrics
- **Time Savings**: Automated reporting vs manual processes
- **Better Customer Insights**: Understanding customer behavior patterns
- **Product Optimization**: Identifying top-performing products

### KPIs Tracked:
- Total Sales Amount
- Sales Growth Rate
- Top Products by Revenue
- Customer Acquisition Trends
- Seasonal Sales Patterns

## 🛠️ Technical Specifications

- **Database**: SQL Server (AdventureWorks2019)
- **ETL Tool**: SQL Server Management Studio
- **Visualization**: Power BI Desktop
- **Data Format**: CSV exports for data transfer
- **File Formats**: .sql, .csv, .pbix, .pdf

## 📋 Future Enhancements

- **Real-time Data**: Implement direct database connections
- **Advanced Analytics**: Add predictive modeling
- **Mobile Optimization**: Ensure mobile-friendly dashboards
- **Automated Refresh**: Schedule regular data updates
- **Additional Metrics**: Expand KPI library

## 🤝 Contributing

To contribute to this project:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Review the business requirement documents
- Check SQL script comments for logic explanations
- Refer to Power BI documentation for visualization help

## 📝 License

This project is for educational and demonstration purposes. Please respect the AdventureWorks database licensing terms.

---

**Last Updated**: August 2025  
**Version**: 1.0  
**Maintainer**: Project Team