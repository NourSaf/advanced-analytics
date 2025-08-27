# RECAP: REFLECTION QUESTIONS

## Pandas
##### 1. What are pros and cons of using pandas over Excel?

>**Pandas**
>- powerful when dealing with a very **large size of data** 
>- exceptional abilities to work with dates and times.
>- data cleaning/wrangling is a winner!  For example, you can deal with missing data in thousands of data points by writing just a simple line of code.
>- options for higher level data analysis techniques, lots of python libraries (like scikit-learn) (Machine Learning)
>
> **Excel** 
>- good for light analytics
>- great for callaboration as Excel skills are more common
>- some of the great features of Excel include pivot tables (not that easy to implement in python!).

##### 2. What options can you use when loading a .csv file into pandas? (name 4-6+ options)

>- define row index
>- define column index (existing or adding new col names )
>- define separator
>- which columns to use
>- assign dtypes
>- skiprows

##### 3. How can you check quickly what a DataFrame contains?

> df.head()  
> df.info()

##### 4. What is the difference between a pd.DataFrames and a pd.Series?

>Dataframe is a collection of Series (Columns)

##### 5. What are advantages of pandas over Python lists and dictionaries?

> - pandas is way quicker (computer memory allocation)
> - visual representation
> - nummeric row and column index
> - lots of predefined functions for data selection, filtration, aggregation and transformation
> - no more loops :(
> - everything is an object


<div style="page-break-after: always;"></div>
## Editing Columns

##### 1. What command(s) can be used to investigate data types of columns in a dataframe?

> - df.info()  
> - df.dtypes

##### 2. Name 3 reasons to change the data-type of a column.

>- column is not imported correctly when a datasource is first opened
>- in order to perform some specific operation or transformation of the data
>- Transformed data is automatically stored in the wrong data type

>- numeric variables as string and need calculation
>- categorical variables are numbers
>- when a method can be applied to one particular data type


##### 3. What is the difference between the data-types int16 and int64?

|           | **bits** | **memory size** | **value range**                                   |   |
|-----------|----------|-----------------|:--------------------------------------------------|---|
| **int16** | 16-bit   | 2-bytes         | from -32768 to +32767                             |   |
| **int64** | 64-bit   | 8-bytes         | from -9223372036854775808 to +9223372036854775807 |   |
|           |          |                 |                                                   |   |

<div style="page-break-after: always;"></div>
## Data Cleansing
##### 1. Name two examples of a messy dataset!

>**dirty structure**
>
>    - wrong dtypes
>    - missing or wrong column names
>    - wide format (columns should actualy be values)
>
>**dirty content**
>
>    - free-form text entry
>    - lots of nan values, missing data
>    - messed up timestamps


##### 2. Name an example for missing data imputation!  

    - For categorical data?

>```python
>df[<column_name>].fillna(df[<column_name>].mode(), inplace=True)
>```

    - For numeric data?  

>```python
>df[<column_name>].fillna(df[<column_name>].mean(), inplace=True)
>df[<column_name>].fillna(df[<column_name>].median(), inplace=True)
>df[<column_name>].fillna(0, inplace=True)
>```

<div style="page-break-after: always;"></div>
## Merging DataFrames

##### 1. Which problems can we solve by merging Data Frames?

> - chronically pulling data from different sources -> organizing an all-in-one solution
> - small number of traits -> enriching data with more characteristics (e.g. adding 'continent' to 'countries')
> - can help identifying missing information (e.g. missing population for certain years)

##### 2. What is the difference between an inner and outer merge?

> - An inner join will discard rows that don’t have a common key in both tables
> - An outer join will keep all rows from both tables

##### 3. What is the requirements for merging two or more tables together?

> - join key - a common set of values to merge ``on`` (columns or index)  
> - the join key must have the same data type in both dataframes  
> - type of join - how to merge the datasets (inner, outer, left, right)  

<div style="page-break-after: always;"></div>
## Visualization

##### 1. What distinguishes a professional looking plot from a bad plot?

> - important information on first glance  
> - split graphs if to complicated  
> - keep colors meaningfull  
> - ästetically acceptable  

##### 2. What role does color play in data visualization?

>- Colors highlight certain pieces of information and promote information recall
>
>- Different colors help quickly to identify differences or similarities in values
>
>- Common color associations can reinforce the memorability of presented data
>
>- Colors can influence positive or negative perception

##### 3. Are there any plotting mistakes everyone should avoid?

>- missing axis ticks, tick lables or axis labels
>- using pie charts
>- small fonts
>- no legend when required for interpretation
>- unnecessary vertical orientation of texts

<div style="page-break-after: always;"></div>
## Descriptive Statistics
##### 1. What is the difference between the level of measurement and the dtype of a variable/ column in a data frame?

>- Level of Measurement represents the nature of the variables used for statistical analysis.
> categorical variables (nominal), ordinal variables (ordinal) and metric variables (continuos, descrete) 

>- The dtype in DataFrames defines the current technical state of the values in a series. Dtypes limit the options of operations >which can be performed on the data of that data type. (float, integer, string, boolean)

##### 2. What is the difference between Python variables and variables in statistics?

> * “Variables” are terms that hold a given piece of data, whether from the user or hard coded in the program.
>  
>  
> * A variable is any characteristics, number, or quantity that can be measured or counted. It is an attribute that describes a person, place, thing, or idea. The value of the variable can "vary" from one entity to another.

##### 3. What is the difference between an observation and a variable?

> - **observations are rows** - unique nature sets of records (e.g. transactions, events)
> - **variables are columns** - the split in characteristics, features for each observation/row (e.g. timestamp, amount, name, product group)