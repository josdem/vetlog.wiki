In order to configure our local environment you have to create a file called **application-development.groovy**
in path $HOME/.vetlog where:

development is the environment to execute

$HOME/.vetlog is the properties name file: /home/"user"/.vetlog

Propertie's example:

```groovy
dataSource {
  pooled = true
  dbCreate = "create-drop"
  driverClassName = "com.mysql.jdbc.Driver"
  username = "username"
  password = "password"
  url = "jdbc:mysql://localhost/vetlog"
  properties {
    jmxEnabled = true
    initialSize = 5
    maxActive = 50
    minIdle = 5
    maxIdle = 25
    maxWait = 10000
    maxAge = 10 * 60000
    timeBetweenEvictionRunsMillis = 5000
    minEvictableIdleTimeMillis = 60000
    validationQuery = "SELECT 1"
    validationQueryTimeout = 3
    validationInterval = 15000
    testOnBorrow = true
    testWhileIdle = true
    testOnReturn = false
    jdbcInterceptors = "ConnectionState"
    defaultTransactionIsolation = java.sql.Connection.TRANSACTION_READ_COMMITTED
  }
}

```