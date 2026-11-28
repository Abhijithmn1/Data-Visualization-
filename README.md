Data Visualization using Matplotlib and Seaborn - Step-by-Step Procedures
1. Load the Taxis Dataset
Import the required data manipulation and visualization libraries into your Python environment.

Load the built-in taxis dataset into a DataFrame.

Inspect the initial rows and overall dimensions of the dataset to understand its columns and structure.

2. Handle Missing Values
Check the count of missing values across every column in the dataset to identify incomplete fields.

Remove rows where critical location identifiers (such as pickup or dropoff zones and boroughs) are missing, as geographic locations cannot be reliably estimated without coordinates.

Fill missing values in the categorical payment column using its most frequent category (mode).

Fill any remaining missing values in numerical columns using the median value of each respective column.

Verify that all missing values have been resolved before creating visualizations.

3. Create Visualizations using Matplotlib and Pandas Plot
Line Chart (Fare Over Time)

Convert the pickup column into a standard datetime format and sort the dataset chronologically by pickup time.

Plot a line chart with pickup timestamps on the horizontal axis and fare amounts on the vertical axis.

Add a clear title, axis labels, and rotated date ticks for readability.

Bar Chart (Total Fare by Pickup Borough)

Group the dataset by pickup borough and calculate the sum of fares for each borough.

Plot a vertical bar chart displaying each borough on the horizontal axis and its total fare on the vertical axis.

Pie Chart (Trip Distribution by Payment Method)

Count the total number of trips for each payment method.

Plot a pie chart where each slice represents a payment category along with its percentage share of total trips.

Histogram (Distribution of Trip Distance)

Plot a histogram of the distance column using an appropriate number of bins (such as thirty) to show the spread and skewness of trip lengths.

Label the horizontal axis as distance and the vertical axis as trip frequency.

Box Plot (Tip Amounts by Pickup Borough)

Create a box plot comparing tip amounts across each pickup borough to inspect medians, quartiles, and outliers.

Place pickup boroughs on the horizontal axis and tip amounts on the vertical axis.

4. Create Visualizations using Seaborn
Count Plot (Trips per Pickup Borough)

Generate a count plot displaying each pickup borough on the horizontal axis and the total number of trips on the vertical axis.

Scatter Plot (Distance vs. Fare by Pickup Borough)

Plot trip distance on the horizontal axis against fare amount on the vertical axis to examine their linear relationship.

Color the data points by pickup borough to compare fare patterns across different locations.

Heatmap (Correlation Matrix of Numerical Variables)

Compute a correlation matrix for the numerical columns: distance, fare, tip, tolls, and total.

Plot a heatmap displaying the correlation coefficients inside each cell with a diverging color palette.

Pair Plot (Pairwise Relationships by Pickup Zone)

Generate a pair plot across distance, fare, tip, and total to inspect all pairwise scatter relationships and single-variable distributions simultaneously.

Color the data points according to pickup zone while hiding the oversized legend so the grid remains clear.

Violin Plot (Fare Distribution by Payment Method)

Plot a violin plot with payment method on the horizontal axis and fare amount on the vertical axis to compare both summary statistics and probability density across payment types.
