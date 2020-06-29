Let's check another scenario with the `repository` index, defined in the [previous example](https://github.com/alex-rnv/calcite-pilosa/wiki/Examples:-basic-filters).    
Our table looks like this:    
```sql
CREATE TABLE REPOSITORY 
(
    _ID INT PRIMARY KEY,
    LANGUAGE TEXT NOT NULL,
    STARGAZER TEXT NOT NULL
)
```

The general scheme for counting with the set operations is:    
```sql
select count(distinct _id) 
from
(
select _id
from pilosa.index_name 
where
[field X]=[value]
 
intersect/except
 
select _id
from pilosa.index_name 
where
[field X]=[value]
)
```
This is where the `_id` field becomes important, to generate expressive SQL for Calcite.
  
> Set operations translation rule:    
`Intersect` => `Intersect`    
`Except` => `Difference`

Now let's count the number of repositories starred by both users `1` and `2`.

<table>
<tr>
<th> SQL </th>
<th> PQL </th>
</tr>
<tr>
<td>

```sql
select count(distinct _id) 
from 
(
select _id from pilosa.repository where stargazer = '1'    
intersect    
select _id from pilosa.repository where stargazer = '2'
)
``` 

</td>
<td>

```
Count(Intersect(Row(stargazer=1),Row(stargazer=2)))
```

</td>
</tr>
</table>


Similar to the previous one, a query to get the number of repositories starred by user `1`, but not user `2`:    

<table>
<tr>
<th> SQL </th>
<th> PQL </th>
</tr>
<tr>
<td>

```sql
select count(distinct _id) 
from 
(
select _id from pilosa.repository where stargazer = '1'    
except    
select _id from pilosa.repository where stargazer = '2'
)
``` 

</td>
<td>

```
Count(Difference(Row(stargazer=1),Row(stargazer=2)))
```

</td>
</tr>
</table>

