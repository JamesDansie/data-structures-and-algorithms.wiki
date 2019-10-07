# SQL Basics
### Author: James Dansie

SQL is short for structured query language. It is a language for databases. The underlying data is a 2-D table just like an excel spread sheet.
`html
<div class="datatable">
    <table class="table table-striped table-condensed">
        <tbody><tr>
            <td class="column_name">Id</td>
            <td class="column_name">Make/Model</td>
            <td class="column_name"># Wheels</td>
            <td class="column_name">#Doors</td>
            <td class="column_name">Type</td>
        </tr>
        <tr>
            <td>1</td>
            <td>Ford Focus</td>
            <td>4</td>
            <td>4</td>
            <td>Sedan</td>
        </tr>
        <tr>
            <td>2</td>
            <td>Tesla Roadster</td>
            <td>4</td>
            <td>2</td>
            <td>Sports</td>
        </tr>
        <tr>
            <td>3</td>
            <td>Kawakasi Ninja</td>
            <td>2</td>
            <td>0</td>
            <td>Motorcycle</td>
        </tr>
        <tr>
            <td>4</td>
            <td>McLaren Formula 1</td>
            <td>4</td>
            <td>0</td>
            <td>Race</td>
        </tr>
        <tr>
            <td>5</td>
            <td>Tesla S</td>
            <td>4</td>
            <td>4</td>
            <td>Sedan</td>
        </tr>
    </tbody></table>
</div>

Copied from [1]
There are a bunch of different ways to access a table. For example if I wanted to select all elements from with no doors, then it would be
```SQL SELECT * FROM mytable WHERE #Doors = 0```. Lets break it down. SELECT * means select all the elemenets, FROM tells use where to look for those elements, and WHERE is the test for what to include. In this case WHERE #Doors = 0 is a test for where the number of doors equals 0.

To add to heroku;
1. add the heroku addon on the heroku page.
2. heroku pg:push city_explorer DATABASE_URL --app <your-heroku-app-name-here>
2.1 What that does is push local database (city_explorer), to the remote database. It will find the db url because we told it the app name, and the the DATABASE_URL variable will hunt down the remote url.
---
References
[1] - https://sqlbolt.com/lesson/select_queries_review