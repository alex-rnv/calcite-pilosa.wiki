As you noticed, we have been using numeric identifiers for `stargazer` and `language` columns. This is exactly how the "facts" analytical table works. For Pilosa, having sequential numeric identifiers is an important technical requirement. We need an extra step to map identifiers to user profiles and language details to provide human-friendly results, like "number of Java repositories starred by users from Italy". This data is stored externally, and in our case, let's use RDBMS for that.    
Let's assume we have the data in the `languages` table in Postgres:    
<table>
<tr>
<th> id </th>
<th> name </th>
<th> execution_strategy </th>
<th> type_system </th>
</tr>
<tr>
<td> 0 </td>
<td> Java </td>
<td> JIT </td>
<td> static </td>
</tr>
<tr>
<td> 1 </td>
<td> C++ </td>
<td> compiled </td>
<td> static </td>
</tr>
<tr>
<td> 2 </td>
<td> Python </td>
<td> interpreted </td>
<td> dynamic </td>
</tr>
</table>

Now Calcite Pilosa Adapter can combine different sources and view them as virtual "tables" in one database:
```sql
select 
count(distinct facts._id)
from 
pilosa.repository repo
join
postgres.languages lang
on lang.id = repo.language
where 
lang.type_system = 'static'
```

> Pilosa has the notion of attributes in its [data model](https://www.pilosa.com/docs/latest/data-model/), but we can't use them as a search condition. You can use attributes to attach extra values to the numeric identifiers.     

This is a very powerful approach. It allows you to dynamically build search conditions.