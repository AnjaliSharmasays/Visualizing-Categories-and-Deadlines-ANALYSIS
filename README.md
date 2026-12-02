# Task 1: Visualizing Categories and Deadlines

For this task I took a small CSV file (`breed2.csv`) of about 100 records and turned it into three simple charts. The goal was to get comfortable with loading data using pandas, cleaning it up, and plotting it with matplotlib.

## What the data looks like

Each row in the file is one record with these columns:

- `id`: a unique number for the record
- `date`: when the record was created
- `deadline_date`: when it was due
- `deadline_length_days`: how many days the deadline ran
- `category`: the type of record (services, supplies, constructions, other)
- `sid`: a secondary identifier

Some rows are missing deadline information, so the first thing the notebook does is drop any row that has an empty value in these columns. That leaves a clean set to work with.

## What the notebook does

1. Loads `breed2.csv` and removes incomplete rows.
2. Counts how many records fall into each category and draws a bar graph (`Bargraph.png`).
3. Uses the same counts to draw a pie chart showing each category's share (`Piechart.png`).
4. Plots `id` against `deadline_length_days` as a green line with markers (`image3.png`).

## What I found

- Services is the biggest category by a wide margin, at roughly 54% of the records.
- Supplies comes second at about 25%, followed by constructions (about 11%) and other (about 10%).
- The line plot is quite jumpy. Most deadlines are short, somewhere around 10 to 30 days, with a few long outliers that stretch past 100 days. Because the points are joined by a line in the order they appear in the file, the chart is better for spotting those outliers than for reading any trend.

## How to run it

You need Python 3 and two libraries:

```
pip install pandas matplotlib
```

Put `breed2.csv` in the same folder as `Task_1.ipynb`, open the notebook in Jupyter or Google Colab, and run the cells from top to bottom. The three images are saved next to the notebook.

## Files

- `Task_1.ipynb`: the notebook with all the code
- `breed2.csv`: the input data
- `Bargraph.png`, `Piechart.png`, `image3.png`: the charts it produces

## Things I would improve

- The bar chart only has two colors specified, so they repeat across four bars. Using one color per category, or a single color, would look cleaner.
- The line plot would read better as a scatter plot, since the records are not really a time series.
- The chart titles have a couple of spelling slips ("represantion") that I would fix.
