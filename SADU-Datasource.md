[![Sonatype Nexus (Releases)](https://img.shields.io/nexus/maven-releases/de.chojo.sadu/sadu?label=Release&logo=Release&server=https%3A%2F%2Feldonexus.de&style=for-the-badge)][nexus_releases]

[nexus_releases]: https://eldonexus.de/#browse/browse:maven-releases:de%2Fchojo%2Fsadu%2Fsadu

SADU has implementations to easily create datasources for different rdms. Import into your project to use it.

```kts
repositories {
    maven("https://eldonexus.de/repository/maven-public")
}

dependencies {
    implementation("de.chojo.sadu", "sadu-datasource", "<version>")
}
```


# Picking a SQL Type

In order to create a datasource you will need a [sql type](SADU-Sql-Types.md). These types are provided by our database 
implementations. Make sure to import the one you need.

Once you imported it you can use the type class which has the same name like your database.

# HikariCP

SADU provides a datasource creator to create a datasource using [HikariCP](https://github.com/brettwooldridge/HikariCP).

> Fast, simple, reliable. HikariCP is a "zero-overhead" production ready JDBC connection pool. At roughly 130Kb, the library is very light.

# Creating a datasource

The DataSourceCreator can be used to build a HikariDataScource with a builder pattern.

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

# Using relocation

When using relocation you need to call `#driverClass` in the configure call and provide your driver class. This will 
avoid issues caused by the relocation which might block loading of the driver class.

```java
class Main {
    public static void main(String[] args) {
        HikariDataSource dataSource = DataSourceCreator.create(Postgres.postgres())
                .configure(config -> config
                        ...
                        // provide the driver class.
                        .driverClass(Driver.class)
                )
                ...
                .build();
    }
}

```
