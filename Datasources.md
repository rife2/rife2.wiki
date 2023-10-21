RIFE2 provides a rich convenience layer on top of JDBC that eliminates most
boilerplate code while still providing direct access to fundamental RDBMS
features and functions.

SQL queries are still the principle element of database interaction in RIFE2,
using them however becomes much more concise, type-safe, convenient and 
powerful. RIFE2 does not provide any object-relational mapping features but
other mature solutions can be used for that and integrated into your RIFE2
application.

## Create a new example structure

In order to walk through these features step-by-step, let's create a new RIFE2
application as detailed in the [getting started](Getting-Started) section.

The example we're going to create uses an embedded H2 database with a database
table that stores names, and four web pages that allow you to:

* Install the database structure
* Remove the database structure
* Add new names
* List the stored names

## Register a database driver

Java's JDBC API requires each database to be accessed through a dedicated driver.

The H2 Database is convenient in that the database itself is also written in
Java and that a single dependency provides both the database and the driver.

### Gradle

- Edit `app/build.gradle.kts` and add the H2 dependency:

```kotlin
dependencies {
    // ...
    runtimeOnly("com.h2database:h2:2.2.220")
    // ...
}
```

### [bld](https://rife2.com/bld)

- Edit `src/bld/java/hello/AppBuild.java` and add the HD dependency:

```java
scope(provided)
    .include(dependency("com.h2database", "h2", version(2,2,220)))
```

Now edit `src/main/java/hello/AppSite.java` and create a RIFE2 `Datasource` to
access the H2 database which will be started in an embedded fashion:

```java
package hello;

import rife.database.*;
import rife.engine.*;

public class AppSite extends Site {
    Datasource datasource = new Datasource(
        "org.h2.Driver", "jdbc:h2:./embedded_dbs/h2/hello", "sa", "", 5);

    public static void main(String[] args) {
        new Server().start(new AppSite());
    }
}
```

A RIFE2 `Datasource` contains all the information required to connect to a
database and centralizes the creation of the database connections.
These connections can optionally be pooled.

A `Datasource` also defines the type of database that is used for all RIFE2
database-independent logic such as SQL to Java and Java to SQL type mappings,
query builders, database-based authentication, ...

The `Datasource` construction parameters are: `driver class name`,
`connection URL`, `user`, `password`, and `poolSize` (which can be `0`);

The initial database connection will only be made and the pool will only be
initialized when a connection is obtained for the first time. The `Datasource`
instantiation only stores the connection parameters.

## Using a JNDI Datasource

Using JNDI, a RIFE2 web application can access a JDBC connection pool.

For example, to access a JNDI global resource in [Tomcat](https://tomcat.apache.org/tomcat-10.1-doc/jndi-resources-howto.html), add the following to `src/main/java/hello/AppSite.java`:

```java
var initContext = new InitialContext();
var envContext = (javax.naming.Context) initContext.lookup("java:/comp/env");
var ds = (javax.sql.DataSource) envContext.lookup("jdbc/myJdbc");
Datasource datasource = new Datasource(ds, 0);
```

Then add the following to: `src/main/webapp/WEB-INF/web.xml`

```xml
<resource-ref>
    <description>JDBC Connection Pool</description>
    <res-ref-name>jdbc/nyJdbc</res-ref-name>
    <res-type>javax.sql.DataSource</res-type>
    <res-auth>Container</res-auth>
</resource-ref>
```


## Supported databases

RIFE2 supports several databases. Here's an overview of them with their
dependency and datasource details:

* **PostgreSQL** ([Website](https://www.postgresql.org))  
  Dependency:  
  `runtimeOnly("org.postgresql:postgresql:42.6.0")`  
  Datasource:  
  `("org.postgresql.Driver", "jdbc:postgresql://localhost:5432/db", "user", "pw", 5)`


* **MariaDB** ([Website](https://mariadb.org))  
  Dependency:  
  `runtimeOnly("org.mariadb.jdbc:mariadb-java-client:3.2.0")`  
  Datasource:  
  `(org.mariadb.jdbc.Driver", "jdbc:mariadb://localhost:3306/db", "user", "pw"", 5)`


* **MySQL** ([Website](https://www.mysql.com))  
  Dependency:  
  `runtimeOnly("mysql:mysql-connector-java:8.1.0")`  
  Datasource:  
  `(com.mysql.cj.jdbc.Driver", "jdbc:mysql://localhost:3306/db", "user", "pw"", 5)`


* **Oracle** ([Website](https://www.oracle.com/database/technologies/))  
  Dependency:  
  `runtimeOnly("com.oracle.database.jdbc:ojdbc11:23.3.0.23.09")`  
  Datasource:  
  `("oracle.jdbc.OracleDriver", "jdbc:oracle:thin:@localhost:1521/XEPDB1", "user", "pw", 5)`


* **Apache Derby** ([Website](https://db.apache.org/derby/))  
  Dependencies:  
  `runtimeOnly("org.apache.derby:derby:10.16.1.1")`  
  `runtimeOnly("org.apache.derby:derbytools:10.16.1.1")`  
  Datasource:  
  `("org.apache.derby.jdbc.EmbeddedDriver", "jdbc:derby:./embedded_dbs/db;create=true", "", "", 5)`


* **H2 Database** ([Website](http://h2database.com/html/main.html))  
  Dependency:  
  `runtimeOnly("com.h2database:h2:2.2.224")`  
  Datasource:  
  `("org.h2.Driver", "jdbc:h2:./embedded_dbs/h2/hello", "sa", "", 5)`


* **HSQLDB** ([Website](http://hsqldb.org))  
  Dependency:  
  `runtimeOnly("org.hsqldb:hsqldb:2.7.2")`  
  Datasource:  
  `("org.hsqldb.jdbcDriver", "jdbc:hsqldb:.", "sa", "", 5)`

---

*Next learn more about [Query Builders](Query-Builders)*