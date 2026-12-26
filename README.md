# Excel tasks

My Excel tasks and exercises from when I started in data analysis, kept as a record of the groundwork rather than as finished projects.

## Files

### `employee-lookup-practice.xlsx`

A practice HR dataset of 690 rows and 22 columns (689 employee records plus a header row): department, country, monthly and annual salary, job rate, overtime hours, sick and unpaid leaves, plus calculated columns for overtime status, salary category, experience level and attendance warnings.

Three exercise sheets sit alongside it, one each for VLOOKUP, XLOOKUP and INDEX/MATCH, with the answers worked out for every row: salary, job rate, country, centre and leave counts pulled by employee number.

### `ecommerce-data-practice.xlsx`

9,995 order lines with order and ship dates, ship mode, customer segment, country, city, state and region, product category and sub-category, unit price, quantity, discount, profit and the sales value per line.

I used this file to practise Excel tables, named ranges (`Ecommerce_Sales`, `Sales_Amount`), sorting and filtering.

### `call-center-practice.xlsx`

1,000 call records: call number, customer ID, call duration in seconds, the representative who took it (R01 to R05), date of call, purchase amount, satisfaction rating, financial year, day of week, a duration bucket and a rounded rating.

The pivot sheets answer specific questions: which representative handled the most calls, which month is busiest, whether the workload is spread evenly, which call-duration range is most common, and which day has the best satisfaction. There is also an insights sheet, and a dashboard sheet I have not finished.

This is the strongest of the four. It is where I answered questions with pivot tables and charts instead of practising a function.

### `normalization-exercise.xlsx`

A database normalisation exercise worked by hand on a property-rentals dataset: the flat rentals table I started from, then the same data in 1NF, 2NF and 3NF, with customers, properties, owners and rentals split into separate relations.

This is the groundwork under the star and snowflake schemas in my dashboard projects.

## What I took from these

- Looking a value up across a large table and getting the same answer with three different functions.
- Structured references, and why a table beats a plain range once rows start being added.
- The habit of checking a lookup against a second method before trusting the result.

These are practice files, not analysis projects. My five finished projects are on [my profile](https://github.com/mahmoud-gamal-data).
