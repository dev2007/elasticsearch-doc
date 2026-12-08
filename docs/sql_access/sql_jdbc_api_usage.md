# JDBC API 使用（API usage）

可以通过官方的 `java.sql` 和 `javax.sql` 包使用 JDBC：

## `java.sql`

通过 `java.sql.Driver` 和 `DriverManager` 使用：

```java
String address = "jdbc:es://" + elasticsearchAddress;
Properties connectionProperties = connectionProperties();
Connection connection =
    DriverManager.getConnection(address, connectionProperties);
```

1. Elasticsearch 监听 HTTP 流量的服务器和端口。端口默认为 9200。
2. 用于连接 Elasticsearch 的属性。对于未启用安全的 Elasticsearch，空的 `Properties` 实例即可。

## `javax.sql`

通过 `javax.sql.DataSource` API 使用：

```java
EsDataSource dataSource = new EsDataSource();
String address = "jdbc:es://" + elasticsearchAddress;
dataSource.setUrl(address);
Properties connectionProperties = connectionProperties();
dataSource.setProperties(connectionProperties);
Connection connection = dataSource.getConnection();
```

1. Elasticsearch 监听 HTTP 流量的服务器和端口，默认为 9200。
2. 用于连接 Elasticsearch 的属性。对于未启用安全的 Elasticsearch，空的 `Properties` 实例即可。

选择哪一种？通常，在 URL 中提供大部分配置属性的客户端应用倾向于使用 `DriverManager` 风格；而当连接对象需要被**传递**时更推荐 `DataSource`，因为它可以在一处配置，使用者只需调用 `getConnection`，无需关心其他属性。

要连接受保护的 Elasticsearch 服务器，`Properties` 应类似：

```java
Properties properties = new Properties();
properties.put("user", "test_admin");
properties.put("password", "x-pack-test-password");
```

获得连接后，可以像使用其他 JDBC 连接一样使用它。例如：

```java
try (Statement statement = connection.createStatement();
     ResultSet results = statement.executeQuery(" SELECT name, page_count" +
         "    FROM library" +
         " ORDER BY page_count DESC" +
         " LIMIT 1")) {
    assertTrue(results.next());
    assertEquals("Don Quixote", results.getString(1));
    assertEquals(1072, results.getInt(2));

    SQLException e = expectThrows(SQLException.class, () ->
        results.getInt(1));
    assertThat(e.getMessage(), containsString("Unable to convert " +
        "value [Don Quixote] of type [TEXT] to [Integer]"));
    assertFalse(results.next());
}
```

Elasticsearch SQL 不提供连接池机制，因此 JDBC 驱动创建的连接不是池化的。要实现连接池，需要第三方连接池机制。第三方提供程序的配置与设置不在本文档范围内。

> [原文链接](https://www.elastic.co/guide/en/elasticsearch/reference/8.18/_api_usage.html)
