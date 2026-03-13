## Dataset Used
A sample sales dataset was created and used for this lab. The dataset includes information 
such as:
- Date
- Region
- Product
- Units Sold
- Unit Price
- Revenue
- Profit

## Data Visualization Insights
Several visualizations were created to better understand the dataset:
- A scatter plot showed a positive relationship between Units Sold and Revenue.
- A histogram helped visualize the distribution of product sales.
- A bar chart compared revenue across different products.
- A box plot helped identify potential outliers in revenue values.
- A pie chart illustrated the proportion of different product categories.

These visualizations helped identify patterns in sales performance and relationships between 
variables.

## Data Preprocessing Steps
Several preprocessing techniques were applied:
- Missing values were detected and handled using mean replacement.
- Outliers were identified using the Interquartile Range (IQR) method.
- Data reduction techniques such as sampling and column elimination were performed.
- Min-Max scaling was applied to normalize numeric variables.
- Discretization was used to categorize revenue values into Low, Medium, and High groups.

## Statistical Analysis
Statistical analysis was performed to understand the dataset characteristics:
- `.info()` and `.describe()` provided an overview of the dataset.
- Central tendency measures such as mean, median, mode, minimum, and maximum were calculated.
- Dispersion measures including range, variance, quartiles, and standard deviation were 
computed.
- A correlation matrix was generated to analyze relationships between numerical variables.

## Challenges and Decisions
One challenge encountered during the lab was working with a small dataset. This required 
intentionally introducing missing values to demonstrate preprocessing techniques. Decisions 
were made to normalize and categorize the data to better demonstrate data mining preparation 
techniques.

## Repository Contents
This repository includes:
- Jupyter Notebook file (.ipynb)
- Dataset file (.csv)
- Screenshots of required outputs
- README documentation explaining the lab work
