Small Migration guide:

- The name postgres changed to postgresql. Make sure to change your directory when using the updater.
- The `QueryFactoryHolder `was renamed to `QueryFactory`.
- The `QueryBuilderFactory `was removed and replaced by the `QueryFactory`.
- `paramBuilder() `should be replaced by `parameter()`
- `readRow() `no longer uses a `ResultSet`, but a `Row `object. They have the same signatures, so it shouldnt change much.
- The `LoggerAdapter `was removed. SADU uses slf4j everywhere now.
- `execute() `should be replaced by `send()`
- `SqlType `was replaced by `Database `and the constants were removed. Instead a class was added for each type. Instead of `SqlType.POSTGRES `you need to call `PostgreSql.get()`
- `setDriverClass ` in the JdbcBuilder was renamed to `driverClass()`. The String version of it was deprecated to discourage the general usage of it.
