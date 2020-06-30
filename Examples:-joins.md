As you noticed, we have been using numeric identifiers for `stargazer` and `language` columns. It is precisely how the "facts" analytical table works. For Pilosa, having sequential digital identifiers is an essential technical requirement. We need an extra step to map identifiers to user profiles and language details to provide human-friendly results, like "number of Java repositories starred by users from Italy." This data is stored externally, and in our case, let's use RDBMS for that.    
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
<sup>* - this is slightly contrived example, in real life both 'execution strategy' and 'type system' will be stored in separate tables</sup> 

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


The approach we just described is an essential application of the Calcite Pilosa adapter. It is the main reason we started this project. So let me give you several ideas about why that is so important. 
- It allows you to build search conditions dynamically. You may not know in advance all the terms you want to check. It may appear that "dynamically typed JIT languages" is a significant slice of data. But it was not known at the moment the index was built, or we need to inspect the index with historical data. In this case, someone needs to filter out identifiers relevant to the new criteria, before sending the query to Pilosa. Looking at the data from different angles is what business analysts do. With Calcite Pilosa Adapter, they can perform such analysis without involving the technical specialist.
- It decouples properties from facts. You can add new fields into the `languages` table, e.g., `paradigm` column (OOP, functional, etc.), alter only SQL table, without the need to rebuild the whole Pilosa index.
- Since results aggregated from both sources have some meaningful context, we can now plug this directly into the dashboards and UI (e.g., Tableau)