# Presentation 1

### Quiz: Normalization

Normalize the following table:

| Student Name | Quest ID | Course | Description | Section |
|--------------|----------|--------|-------------|---------|
| | | | | |

### Quiz: Relational Algebra

__Q1:__ What kind of operation is performed on the following table?
<center>
![alt text](https://github.com/NormallySane/IntroSQL/blob/master/Images/quiz2a.png)
</center>

__Q2:__ What kind of operation is performed on the following table?
<center>
![alt text](https://github.com/NormallySane/IntroSQL/blob/master/Images/quiz2b.png)
</center>

__Q3:__ What kinds of joins can performed on tables?

### Quiz: SELECT Clause

Calculate the average of 2 random numbers.

__Q:__ What is the upper and lower case for the string __'UPPER or lower'__?

### Quiz: FROM Clause

__Q:__ Who are the execs for Stats Club, and what are their positions, and
emails?
- Projection of name, position, and email from the table exec


### Quiz: DISTINCT

__Q:__ What are the __distinct__ majors of Stats Club members?

__Q:__ How many __distinct__ majors of Stats Club members are there?
- DISTINCT can be within aggregate functions


###  Quiz: Aliases

Perform a query using a table alias, and use this table alias when referencing
the column i.e. `table_alias.column_name`
- This will be really important for bigger, more complicated queries


### Quiz: Filtering (WHERE Clause)

__Q:__ What events for Stats Club are introductory talks?
- Introductory talk names start with 'Intro'


__Q:__ What Stats Club members have their first name starting with a letter
__BETWEEN__ A and G?

### Quiz: Practice Questions

__Q:__ What events have dates specified?

__Q:__ What events don't have dates specified?

__Q:__ What Stats Club members are in Stats, Act Sci, or CS?
- Recall the `IN` predicate operator

__Q:__ What are the Stats Club exec positions?
- Avoid duplication of positions

__Q:__ How many different Stats Club exec positions are there?
- Note that we can use DISTINCT within aggregate functions

# Presentation 2

### Quiz: Aggregation (GROUP BY Clause)

__Q:__ What is the attendance for each Stats Club event?

### Quiz: Joining Tables

__Q:__ What are the email addresses and phone numbers of stats club execs who
are in change or organizing at least one event?
<center>
![alt text](https://github.com/NormallySane/IntroSQL/blob/master/Images/StatClubTables2.png)
</center>

### Quiz: Subqueries

__Q:__ Where can a Non-Correlated subquery can be placed?

__Q:__ Where can a Non-Correlated subquery can be placed?

__Q:__ Using a non-correlated subquery, what are the names, locations, and
descriptions of events that served pizza?  

1. Break the problem into smaller pieces: What are the events that served pizza?  
2. Only retrieve values from the table `event` that `event.name` matches those
values

### Quiz: WITH Clause (HARD)

__Q:__ MathSoc only provides a maximum cap on social events based on the formula
below. What is the max cap for social expenses and is Stats Club over this
limit?
- Membership fee for Stats Club is 2 dollars

<center>
Social expenses = max {250, (MathSoc Members) * (5 + (Member fee) )}  

Social expenses = max {250, (MathSoc Members) * 7}
</center>

## HINT
---
Break the problem into smaller problems:
- What are the total expenses for social events?
- What is the max budget for social events?

Smaller Problems:
- What are the total expenses for social events?
    - What events are social events?
- What is the max cap for social events?
    - What is the result of the formula
    <center>(MathSoc Members) * 7</center>
        - What are the number of Stats Club members who are in the Math Faculty
(aka MathSoc members)?
    - How do we find the max value between this number and 250?

### Think about how to solve this for 5 mins


### Quiz: CASE Expressions

__Q:__ Suppose we are interested in the healthiness of our food options at Stats
Club events. A score of various foods was given below. What is the average
'healthiness' of Stats Club events?  
- The average of the score values for all of the foods at Stats Club events.

| Food | Score |
|------|-------|
| donuts | -2 |
| pop | -2 |
| fries | -2 |
| pizza | -1 |
| cookies | -1 |
| coffee | 0 |
| water | 2 |
| meals | 2 |
| veggie platter | 3 |

### Quiz: ORDER BY and LIMIT Clause

__Q:__ What are the top 10 highest priced items in expenses?