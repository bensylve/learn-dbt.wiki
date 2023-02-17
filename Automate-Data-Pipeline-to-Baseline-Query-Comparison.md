It is common to have an a query that serves as a baseline for the results of a data pipeline. That query may come from an existing report, dashboard, or analysis effort. The full result set of that query, or a subset of the results, can be used as a point of comparison. Some columns, or all columns, may be included for comparison.

The goal of the functionality is to allow for a configurable way to:

1. Automatically compare all or a subset of rows that result from a data pipeline to a baseline query.
2. Include all or a subset of columns in that comparison.
3. Summarize the results in a meaningful way.

Notes:

* Need to be able to reference an 'actual' model
* Need to be able to reference an 'expected' model
* Need to be able to input a list of columns for comparison
* Need to be able to input a filter expression
* Need a baseline query for the comparison