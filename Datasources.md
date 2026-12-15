RIFE2 provides a rich convenience layer on top of JDBC that eliminates most
boilerplate code while still providing direct access to fundamental RDBMS
features and functions.

SQL queries are still the principal element of database interaction in RIFE2,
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

### `bld`

- Edit `src/bld/java/hello/AppBuild.java` and add the H2 dependency:

```java
scope(runtime)
    .include(dependency("com.h2database", "h2", version(2,2,224)))
```

### Gradle

- Edit `app/build.gradle.kts` and add the H2 dependency:

```kotlin
dependencies {
    // ...
    runtimeOnly("com.h2database:h2:2.2.224")
    // ...
}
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
`connection URL`, `user`, `password`, and `poolSize` (which can be `0`).

The initial database connection will only be made and the pool will only be
initialized when a connection is obtained for the first time. The `Datasource`
instantiation only stores the connection parameters.

## How the pool hands out connections

Each operation of a `DbQueryManager` keeps a connection of the pool for its
thread until it's done with it, including the time that its row processor or
result set handler takes. A transaction keeps its connection until it's
committed or rolled back. When every connection is in use, the other threads
wait for one.

A thread waits 30 seconds at most for each connection it needs, and then gets a
`ConnectionWaitTimeoutException`. That shows a pool that's too small for the
load, or threads that wait for each other while they hold a connection. You
can change the time with `setPoolWaitTimeout`, in milliseconds, where `0`
waits for as long as it takes:

```java
var datasource = new Datasource("org.h2.Driver", "jdbc:h2:./embedded_dbs/h2/hello", "sa", "", 5);
datasource.setPoolWaitTimeout(10_000);
```

A row processor or a result set handler holds its connection while it runs,
so it doesn't wait for work of another thread that needs a connection of the
same pool, and doesn't take a lock that such a thread can hold. When it uses
a second datasource, every thread uses them in the same order.

The pool opens its connections as threads need them, up to its size. When a
connection breaks, for instance because the database restarted, only that
connection is closed, and a new one takes its place when a thread next needs
it. The other connections keep working. When the database refuses a new
connection, a thread waits for one of the connections that still work and
tries to connect again every second while the pool has room. When none of the
connections works, it gets the error at once.

A broken connection can still be closing while its replacement opens, so the
database can briefly count one more connection for each broken one. Keep the
pool's size below the database's own connection limit.

The pool can't help a thread whose database stops answering in the middle of
a statement. Set the connect and socket timeouts of the JDBC driver for that,
in the URL. The MariaDB, MySQL and PostgreSQL drivers call them
`connectTimeout` and `socketTimeout`, in seconds for PostgreSQL and in
milliseconds for the others:

```java
var datasource = new Datasource("org.postgresql.Driver", "jdbc:postgresql://localhost:5432/hello?connectTimeout=10&socketTimeout=60", "user", "password", 5);
```

On JDK 21 to 23, a virtual thread that waits for a connection keeps its
carrier thread. When a great many wait at once, the other virtual threads
stall until those waits end, so keep a time limit there, and don't have a
virtual thread try again right after a `ConnectionWaitTimeoutException`.

On JDK 22 and 23 on Linux, virtual threads that run queries inside
`synchronized` blocks can stop for good, whatever the pool does, once as many
of them as there are carrier threads do so at the same time. That's the case
for one block that they all enter and for blocks of their own alike, since a
thread inside a block can't let go of its carrier while it waits for the
database. Use a `ReentrantLock` there instead, or start Java with
`-Djdk.pollerMode=1`.

> **NOTE:** connections are kept for each operation, with a time limit on
> the wait, and opened and replaced one at a time as of RIFE2 v1.11.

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
    <res-ref-name>jdbc/myJdbc</res-ref-name>
    <res-type>javax.sql.DataSource</res-type>
    <res-auth>Container</res-auth>
</resource-ref>
```


## Supported databases

RIFE2 supports several databases. Here's an overview of them with their
dependency and datasource details:

* **PostgreSQL** ([Website](https://www.postgresql.org))  
  Dependency:  
  `runtimeOnly("org.postgresql:postgresql:42.7.3")`  
  Datasource:  
  `("org.postgresql.Driver", "jdbc:postgresql://localhost:5432/db", "user", "pw", 5)`


* **MariaDB** ([Website](https://mariadb.org))  
  Dependency:  
  `runtimeOnly("org.mariadb.jdbc:mariadb-java-client:3.4.0")`  
  Datasource:  
  `("org.mariadb.jdbc.Driver", "jdbc:mariadb://localhost:3306/db", "user", "pw", 5)`


* **MySQL** ([Website](https://www.mysql.com))  
  Dependency:  
  `runtimeOnly("com.mysql:mysql-connector-j:9.0.0")`  
  Datasource:  
  `("com.mysql.cj.jdbc.Driver", "jdbc:mysql://localhost:3306/db", "user", "pw", 5)`


* **Oracle** ([Website](https://www.oracle.com/database/technologies/))  
  Dependency:  
  `runtimeOnly("com.oracle.database.jdbc:ojdbc11:23.4.0.24.05")`  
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
  `runtimeOnly("org.hsqldb:hsqldb:2.7.3")`  
  Datasource:  
  `("org.hsqldb.jdbcDriver", "jdbc:hsqldb:.", "sa", "", 5)`

---

*Next learn more about [Query Builders](Query-Builders)*