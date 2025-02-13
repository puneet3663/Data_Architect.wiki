AnalysisException: [DATATYPE_MISMATCH.UNEXPECTED_INPUT_TYPE] Cannot resolve "explode(name)" due to data type mismatch: Parameter 1 requires the ("ARRAY" or "MAP") type, however "name" has the type "STRING".

**Above error means that explode function works only on array or map data types and not on string data types.**

***

Here are some common functions used in PySpark DataFrames, along with their descriptions:

Basic Functions:

**select:** Selects specific columns from a DataFrame.

**filter:** Filters rows based on a given condition.

**where:** An alias for filter.

**orderBy:** Sorts the DataFrame by one or more columns.

**limit:** Limits the number of rows returned.

**distinct:** Removes duplicate rows.

**dropDuplicates**: Removes duplicate rows based on specified columns.

**withColumn**: Adds a new column to a DataFrame.

**withColumnRenamed**: Renames an existing column.

**drop**: Drops one or more columns from a DataFrame.

_**Aggregation Functions**_:

**count**: Counts the number of rows.

**sum**: Calculates the sum of a numeric column.

**avg**: Calculates the average of a numeric column.

min: Finds the minimum value in a column.

max: Finds the maximum value in a column.

mean: Calculates the mean of a numeric column.

stddev: Calculates the standard deviation of a numeric column.

var: Calculates the variance of a numeric column.

collect_list: Collects all values of a column into a list.

collect_set: Collects all unique values of a column into a set.

Window Functions:

**row_number**: Assigns a row number to each row within a window.

**rank**: Ranks rows within a window, assigning the same rank to ties.

**dense_rank**: Ranks rows within a window, assigning consecutive ranks without gaps.

**lag**: Accesses a previous row's value within a window.

**lead**: Accesses a next row's value within a window.

**first**: Gets the first value within a window.

**last**: Gets the last value within a window.

String Functions:

length: Calculates the length of a string column.
lower: Converts a string to lowercase.
upper: Converts a string to uppercase.
trim: Removes leading and trailing whitespace from a string.
split: Splits a string into an array of substrings.
concat: Concatenates multiple strings.
regexp_replace: Replaces substrings using regular expressions.
Date and Timestamp Functions:

to_date: Converts a string to a date.
to_timestamp: Converts a string to a timestamp.
year: Extracts the year from a date or timestamp.
month: Extracts the month from a date or timestamp.
day: Extracts the day from a date or timestamp.
hour: Extracts the hour from a timestamp.
minute: Extracts the minute from a timestamp.
second: Extracts the second from a timestamp.
datediff: Calculates the difference between two dates.
date_add: Adds a number of days to a date.
date_sub: Subtracts a number of days from a date.

_**Below example code cannot be implemented in SQL. This is possible only and only in python:-**_

<img width="434" alt="image" src="https://github.com/user-attachments/assets/98b91cd5-c46d-470b-91c2-1f3d4088477f">
<img width="477" alt="image" src="https://github.com/user-attachments/assets/e7420961-601f-4e41-9582-dda1ba44d251">
<img width="230" alt="image" src="https://github.com/user-attachments/assets/8cbf1d12-2807-47d1-b539-4de56372f3a4">


Windows Function in Snowflake
---


