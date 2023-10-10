RIFE2 requires Java JDK and JRE 17.

No other dependencies are necessary except for specific situations:

* Running standalone without servlet container requires Jetty 11.x or Tomcat 10.1.x
* HTML parsing support for the out-of-container testing framework requires
  JSoup 1.15.x
* TIFF image support in the content management framework requires ImageJ v1.15.x
* Database connectivity requires an appropriate JDBC driver:
  * PostgreSQL : org.postgresql:postgresql:42.x
  * MariaDB : org.mariadb.jdbc:mariadb-java-client:3.1.x
  * MySQL : mysql:mysql-connector-java:8.x
  * Oracle : com.oracle.database.jdbc:ojdbc11:21.8.x
  * HSQLDB : org.hsqldb:hsqldb:2.7.x
  * H2 : com.h2database:h2:2.1.x
  * Derby : org.apache.derby:derby:10.16.x

---

*Next learn more about [Example RIFE2 Projects](Example-Projects)*