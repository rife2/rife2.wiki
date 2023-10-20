RIFE2 requires Java JDK and JRE 17.

No other dependencies are necessary except for specific situations:

* Running standalone without servlet container requires Jetty 12.x or Tomcat 10.1.x
* HTML parsing support for the out-of-container testing framework requires
  JSoup 1.16.x
* TIFF image support in the content management framework requires ImageJ v1.54.x
* Database connectivity requires an appropriate JDBC driver:
  * PostgreSQL : org.postgresql:postgresql:42.6.x
  * MariaDB : org.mariadb.jdbc:mariadb-java-client:3.2.x
  * MySQL : mysql:mysql-connector-java:8.1.x
  * Oracle : com.oracle.database.jdbc:ojdbc11:23.3.x
  * HSQLDB : org.hsqldb:hsqldb:2.7.x
  * H2 : com.h2database:h2:2.2.x
  * Derby : org.apache.derby:derby:10.16.x

---

*Next learn more about [Example RIFE2 Projects](Example-Projects)*