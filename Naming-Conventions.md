# 1. Introduction
This is an overview of all the naming conventions at AirQo. In case you want to contribute to this naming convention Wiki, please do not hesitate to reach out accordingly.

# 2. Naming Conventions

## 2.1 Databases
The convention is:
`[source]-[state]-[description]`

Each section of the naming convention is explained in the subsections below:

### 2.1.1 Source
The source can either be **_external_** or **_internal_**

### 2.1.2 State
The state can either be **_raw_** or **_processed_**.

### 2.1.3 description
This is more information to help in the easy identification of the data it contains. The name can be separated by underscores.

### 2.1.4 Examples
* Example One

You are requested to store weather forecast data from an external site. This data contains rainfall and humidity measurements. According to the AirQo naming convention, the name can be:` external-raw-weather_forecast_wakiwi`

### 2.1.5 More considerations
* Temporary Names

> Because we are continually learning new things which require us to create temporary tables, this requires us to have a convention for temporary tables so that teammates can easily identify them.
> We shall prefix these ones with (#) and limit them in length to 10 characters. 
> Never use spaces, embedded characters or reserved names because they can confuse scripts and procedures.

* Permanent Names
> 1. When naming a table, try to use a collective name or object class term for the entity if one exists (such as sensor, device, notification or user). But use the singular rather than the plural form where possible. If the name proves inadequate, then the team can build on it. If a data model has been created as part of the design phase, it should be an end product of the work.
> 1. Do not give a table name the same name as one of its columns.
> 1. Avoid concatenating two table names together to create a relationship table when there is already a word in the language to describe the relationship. Example: you can user actor instead of EmployeeCustomer.
> 1. Keep table names short
> 1. Be consistent in the casing of the names and the use of underscore. Example. Starting a table name with upper case is kind of standard procedure.
> 1. Avoid redundancy in the names. Example: User_name. Just naming a table as User should be enough. So that calling a column from the table would be something like: User.name and NOT User.User_name NOR User_name.name.


## 2.2 Git Branches
Create a new topic branch from `master` using the naming convention `[type]-[issue/task-number/name]`
to help us keep track of your contribution scope. The names should not exceed three words for easy readability. Make sure you use git merge instead of git rebase while updating your feature branch with the master - we just want to ensure that the integration of changes into the master branch is as simple as possible. We shall also have short lived branches.

### 2.2.1 Examples
* Example One

```
git checkout -b issue-23
git checkout -b feature-adding-users
```