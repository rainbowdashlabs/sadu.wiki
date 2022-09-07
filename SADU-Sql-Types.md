[![Sonatype Nexus (Releases)](https://img.shields.io/nexus/maven-releases/de.chojo.sadu/sadu?label=Release&logo=Release&server=https%3A%2F%2Feldonexus.de&style=for-the-badge)][nexus_releases]

[nexus_releases]: https://eldonexus.de/#browse/browse:maven-releases:de%2Fchojo%2Fsadu%2Fsadu

SADU has implementations for four different sql types. Simply import the artifact you need into your project.

```kts
repositories {
    maven("https://eldonexus.de/repository/maven-public")
}

dependencies {
    implementation("de.chojo.sadu", "sadu-postgresql", "<version>")
    implementation("de.chojo.sadu", "sadu-mariadb", "<version>")
    implementation("de.chojo.sadu", "sadu-mysql", "<version>")
    implementation("de.chojo.sadu", "sadu-sqlite", "<version>")
}
```

The type itself can be retrieved from the type class. Each typeclass provides one general getter via `Type.get()` 
and one by its name via `Type.type()`.

# PostgreSQL

Adds support for PostgreSQL database

```kts
implementation("de.chojo.sadu", "sadu-postgresql", "<version>")
```

Type Class: `Postgres`

# MariaDB

Adds support for MariaDB database

```kts
implementation("de.chojo.sadu", "sadu-mariadb", "<version>")
```

Type Class: `PostgreSql`

# MySQL

Adds support for MySQL database

```kts
implementation("de.chojo.sadu", "sadu-mysql", "<version>")
```

Type Class: `MySql`

# SqLite

Adds support for SqLite database

```kts
implementation("de.chojo.sadu", "sadu-sqlite", "<version>")
```

Type Class: `SqLite`
