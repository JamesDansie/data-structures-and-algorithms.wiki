# SQL Join
### Author James Dansie
A key challenge for data bases is that your data often comes from many different sources. So how do we use data from many sources? In SQL we will use the JOIN method to bring together different sources. JOIN allows to join (shocker) together two different tables into one table. The tricky part is that you need to have a common index between them. For example;  

SELECT <select_list>  
FROM Table_A A  
INNER JOIN Table_B B  
ON A.Key = B.Key  

Will join table A and table B, and will use A.key to match up A with B using B.key. There are more options for joining tables together. Most of these options relate to how to join missing pieces. The image from [here](https://www.codeproject.com/Articles/33052/Visual-Representation-of-SQL-Joins) is very helpful;
![](https://www.codeproject.com/KB/database/Visual_SQL_Joins/Visual_SQL_JOINS_V2.png)

And a handy cheat sheet from [here;](https://jrebel.com/rebellabs/sql-cheat-sheet/)
![](http://files.zeroturnaround.com/pdf/zt_sql_cheat_sheet.pdf?_ga=2.80939799.166113439.1566425672-999842188.1566425672)