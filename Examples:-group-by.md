So far we were only using `count()` aggregate to determine the number of elements satisfying specific criteria. We plan to support other aggregates as well. But if we want to plugin our SQL query resolver into automatic dashboards, we may need to return something more than just one record. We need `group by`.    
Let's add `stargazers` table this time.    
<table>
<tr>
<th> id </th>
<th> name </th>
<th> nationality </th>
<th> joined_in </th>
</tr>
<tr>
<td> 0 </td>
<td> Alice </td>
<td> MX </td>
<td> 2017 </td>
</tr>
<tr>
<td> 1 </td>
<td> Bob </td>
<td> MX </td>
<td> 2015 </td>
</tr>
<tr>
<td> 2 </td>
<td> Dwayne </td>
<td> AG </td>
<td> 2020 </td>
</tr>
</table>

Now we are interested in the number of stars from users from different countries. Let us return counts by country:
```sql
select 
users.country, count(distinct repo._id)
from 
pilosa.repository repo
join
postgres.stargazers users
on users.id = repo.stargazer
group by users.country
```
Expected result is
<table>
<tr>
<td> MX </td>
<td> 2 </thtd
</tr>
<tr>
<td> AG </td>
<td> 1 </td>
</tr>
</table>