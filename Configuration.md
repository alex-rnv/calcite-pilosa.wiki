Configuration file follows [Apache Calcite](https://calcite.apache.org/docs/tutorial.html) guidelines. Here is the template of the relevant Calcite Pilosa Model, which also uses Postgres as an additional dimension table. Any other relational databases(s) will work exactly the same.

```json
{
  "version": "1.0",
  "defaultSchema": "pilosa",
  "schemas": [
    {
      "name": "pilosa",
      "type": "custom",
      "factory": "com.alexrnv.calcite.adapter.pilosa.model.PilosaSchemaFactory",
      "operand": {
        "url": "http://<pilosa_host>>:10101"
      }
    }
  ,
    {
      "name": "postgres",
      "type": "custom",
      "factory": "org.apache.calcite.adapter.jdbc.JdbcSchema$Factory",
      "operand": {
        "jdbcDriver": "org.postgresql.Driver",
        "jdbcUser": "<login>",
        "jdbcPassword": "<password>",
        "jdbcUrl": "jdbc:postgresql://<postgres_host>:5432/<db_name>"
      }
    }
  ]
}
```

> Note, with SQL schema, the adapter will read table details from the database. The same is not yet supported by Pilosa Adapter. That means a user need to know index names. `DESCRIBE` feature will be supported in future.