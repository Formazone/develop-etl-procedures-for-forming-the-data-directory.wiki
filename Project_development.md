### Construction of the process of filling the dimension tables.
For the dimension tables DW that will not change over time, in the development of ETL process first main task is to select the primary key of the table. Key selection is carried out by the designer DW based on the analysis of data sources.
#
The second main task is to check for the measurement of the relationship "one to one" and "one to many". Typically, such a check is used sorting.
#
Then should consider changing the measurement to determine the type of change and describe the procedures for working with such measurements.
#
Loading dimension tables is carried out either by overwriting dimension table (for small-volume tables) or loaded only changes in data dimension tables.
#
### Construction of the filling process fact tables.
The process of loading fact tables can be of two types: initial loading and periodic load change.
#
The problems associated with the initial load, consist in the fact that with high probability you will not get the correct historical data because of the large amounts of data. It is therefore important to evaluate what type of boot for a fact table fits well.
#
Note that in the process of ETL dimension table must be updated to update the tables of facts because the relevant rows dimension tables should be placed for downloadable new facts.
#
When designing the filling process fact tables, designer decides main tasks:
* Constructed to analyze the fact table;
* Consider the process of loading the tables of facts;
* Review and analyze the constructed aggregates;
* Сonsider the process of loading aggregates.

#
**_References:_**
#
< Data Warehouse (a course of lectures)