# 1. Introduction

## 1.1 Temporary Table Names
Because we are continually learning new things which require us to create temporary tables, this requires us to have a convention for temporary tables so that teammates can easily identify them.
We shall prefix these ones with (#) and limit them in length to 10 characters. 
Never use spaces, embedded characters or reserved names because they can confuse scripts and procedures.

## 1.2 Permanent Table Names
* When naming a table, try to use a collective name or object class term for the entity if one exists (such as sensor, device, notification or user). But use the singular rather than the plural form where possible. If the name proves inadequate, then the team can build on it. If a data model has been created as part of the design phase, it should be an end product of the work.
* Do not give a table name the same name as one of its columns.
* Avoid concatenating two table names together to create a relationship table when there is already a word in the language to describe the relationship. Example: you can user actor instead of EmployeeCustomer.
* Keep table names short
* Be consistent in the casing of the names and the use of underscore. Example. Starting a table name with upper case is kind of standard procedure.
* Avoid redundancy in the names. Example: User_name. Just naming a table as User should be enough. So that calling a column from the table would be something like: User.name and NOT User.User_name NOR User_name.name.

# 2. Naming Convention
[source]-[state]-[description]

## 2.1 Source
The source can either be **_external_** or **_internal_**

## 2.2 State
The state can either be **_raw_** or **_processed_**.

## 2.3 description
This is more information to help in the easy identification of the data it contains. The name can be separated by underscores.

## 2.4 Examples
### 2.4.1 Example One
You are requested to store weather forecast data from an external site. This data contains rainfall and humidity measurements. According to the AirQo naming convention, the name can be: **_external-raw-weather_forecast_wakiwi_**