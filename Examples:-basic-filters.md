 Let's take `repository` index from [getting started](https://www.pilosa.com/docs/latest/getting-started/) Pilosa tutorial:
```json
{
  "indexes": [
    {
      "name": "repository",
      "options": {
        "keys": false,
        "trackExistence": true
      },
      "fields": [
        {
          "name": "language",
          "options": {
            "type": "set",
            "cacheType": "ranked",
            "cacheSize": 50000,
            "keys": false
          }
        },
        {
          "name": "stargazer",
          "options": {
            "type": "time",
            "timeQuantum": "YMDH",
            "keys": false,
            "noStandardView": false
          }
        }
      ],
      "shardWidth": 1048576
    }
  ]
}
```
It is our "facts" table, and it has two columns `language` and `stargazer`. We assume they are text fields for this example.   
Corresponding SQL table will look like:
```sql
CREATE TABLE REPOSITORY 
(
    _ID INT PRIMARY KEY,
    LANGUAGE TEXT NOT NULL,
    STARGAZER TEXT NOT NULL
)
```
> Note that `DESCRIBE` is not implemented yet, we manually "create" the table which mirrors the fields from Pilosa index description. 
   
We always include synthetic `_id` field in the table, along with Pilosa index fields. The reasoning behind this is explained in Implementation details (TBD: ref).    

The generic SQL query for counting objects is.   
#### Count with filters
```sql
select count(distinct _id) as count
from pilosa.index
where
[field X]=[value]
and/or
[field Y]=[value]
```
In this example, `count(distinct _id)` has the same effect as `count(*)` and returns the number of Pilosa Rows satisfying the
criteria. 
>Translation rule of a thumb:    
SQL `AND` => Pilosa `Union`    
SQL `OR` => Pilosa `Intersect`

Now let us count the number of repositories `viewed by user 14 or user 19 both` and the number of repositories `viewed by user 14 and written in language 1`.

E.g.:

| SQL           | PQL           |
| ------------- |:-------------:| 
| `select count(*) from pilosa.repository where stargazer=14 or stargazer=19`      | `Count(Union(Row(stargazer=14),Row(stargazer=19)))` |
| `select count(distinct _id) from pilosa.repository where stargazer=14 and language=1`      | `Count(Intersect(Row(stargazer=14),Row(language=1)))`      |

Similarly:    
#### 'In' clause
```sql
select count(*) from pilosa.repository 
where stargazer in (14,15,18,19)
```
translates into:
```
Count(Union(Row(stargazer=14),Row(stargazer=15),Row(stargazer=18),Row(stargazer=19)))
```
>Note: there is a limitation to the number of items in the `IN` clause, so it is safer to use multiple `OR` statements.