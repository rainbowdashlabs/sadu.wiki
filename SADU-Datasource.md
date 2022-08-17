# Picking a SQL Type

In order to create a datasource you will need a sql type. These types are provided by our database implementations. Make sure to import the one you need.

Once you imported it you can use the type class which has the same name like your database.

# Creating a datasource

The DataSourceCreator can be used to build HikariDataScource with a builder pattern.

Choose the correct SqlType for your data source. The methods available in the configuration depend on the SqlType.

```java
class Main {

    public static void main(String[] args) {
        // Create a new datasource for a postgres database
        HikariDataSource dataSource = DataSourceCreator.create(Postgres.postgres())
                // We configure the usual stuff.
                .configure(config -> config.host("localhost")
                        .port(5432)
                        .user("root")
                        .password("passy")
                        .database("db")
                        // Additionally we set some postgres specific stuff.
                        // This is only possible because we chose the postgres database type.
                        // First we set the schema to use
                        .currentSchema("default")
                        // We also set an application name
                        .applicationName("SADU-Examples")
                )
                // We create the hikari data source
                .create()
                // We set a max of 3 parallel connections.
                .withMaximumPoolSize(3)
                // And define that we want to keep always at least one connecction.
                .withMinimumIdle(1)
                // in the end we build our datasource.
                .build();
    }
}

```

Every value which is not set will be the default value provided by the database driver.