# Power-BI-Assignment-2-DAX-Data-Visualization
### Calculated Columns in Power BI

Created the following calculated columns in the **Order Details** and **List of Orders** table using DAX:

1. **Category Type:** Combined the Category and Sub-Category columns into one new column called Category Type.

2. **Revenue per Order:** Created a new column called Revenue per Order.
  Calculated revenue by multiplying the Amount by Quantity for each order

3. **Sales Category:** Created a new column called Sales Category.
   Compared each order's Amount with the average Amount.
   If the Amount is greater than or equal to the average, it is categorized as Above Average.
   If the Amount is less than the average, it is categorized as Below Average.

   ### Calculated Measures

**Created the following measures using DAX in Power BI:**
  1. Calculate Order Count
   - Created a measure called Order Count to calculate the total number of orders in the Order Details table.
   - Used the DISTINCTCOUNT function to count unique Order IDs.
  2. Calculate Average Profit in Delhi
   - Created a measure called Average Profit in Delhi to calculate the average profit for orders from Delhi.
   - Used the AVERAGE function to calculate the average profit.
   - Used the FILTER function to consider only orders from Delhi.
  3. Calculate Year-to-Date (YTD) Sales
   - Created a measure called YTD Sales to calculate the total sales accumulated over time.
   - It starts from the earliest order date and adds sales up to the selected order date.


   ### Data Visualization in Power BI

Created the following charts and visuals to analyze e-commerce sales data:

### Sales Target Achievement by Category: 
 Used a clustered column chart to compare actual sales with sales targets for each product category and identify how well each category performed.
### Max Profit Margin by Sub-Category:
Created a Donut Chart to display the maximum profit margin for each product sub-category.
This helps to identify the sub-categories with higher profit margins

### Monthly Sales Trend: 
Used a line chart to display monthly sales over time and understand how sales increase or decrease each month.

### Comparison of Profit and Quantity by Sub-Category: 
Created a Scatter Chart to compare profit and quantity sold for different sub-categories.
This helps to understand the relationship between profit and quantity sold.

### Comparison of Total Sales Amount and Target: 
Created Multi-Row Card to display total sales amount and sales target and  minimum sales target for each category.

### Sales Performance Matrix: 
Created a matrix to compare actual sales with sales targets across different product categories and months.

### Geographic Sales Analysis:
Used a map to display total sales by city, created a new column named full Location for finding the cities or states easily and identify areas with higher and lower sales.

### Sales Distribution by Sub-Category: 
Created a Treemap to represent sales distribution across different product sub-categories

### Order Count Analysis by State: 
Used a funnel chart to display the number of orders in each state and compare order distribution across states.
