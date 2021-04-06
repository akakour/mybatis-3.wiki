### pom引入依赖

```xml
<dependency>
    <groupId>org.mybatis</groupId>
    <artifactId>mybatis</artifactId>
    <version>${mybatis.version}</version>
</dependency>
```

### 创建mybatis xml配置文件

`mybatis-config.xml`

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <properties resource="db.properties"/>
    <settings>
        <!--全局全局地开启或关闭配置文件中的所有映射器已经配置的任何缓存，默认为true-->
        <setting name="cacheEnabled" value="false"/>
        <!--当返回行的所有列都是空时，MyBatis默认返回null。 当开启这个设置时，MyBatis会返回一个空实例。 请注意，它也适用于嵌套的
            结果集 (i.e. collectioin and association)。（从3.4.2开始-->
        <setting name="returnInstanceForEmptyRow" value="false"/>
    </settings>
    <typeAliases>
        <typeAlias type="cn.enjoy.pojo.ConsultConfigArea" alias="Area"/>
        <package name="cn.enjoy"/>
    </typeAliases>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="${mybatis.druid.driver-class-name}"/>
                <property name="url" value="${mybatis.druid.url}"/>
                <property name="username" value="${mybatis.druid.username}"/>
                <property name="password" value="${mybatis.druid.password}"/>
            </dataSource>
        </environment>
        <environment id="test">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="${mybatis.druid.driver-class-name}"/>
                <property name="url" value="${mybatis.druid.url}"/>
                <property name="username" value="${mybatis.druid.username}"/>
                <property name="password" value="${mybatis.druid.password}"/>
            </dataSource>
        </environment>
    </environments>
    <databaseIdProvider type="DB_VENDOR">
        <property name="SQL Server" value="sqlserver"/>
        <property name="DB2" value="db2"/>
        <property name="Oracle" value="oracle"/>
        <property name="MySQL" value="mysql"/>
    </databaseIdProvider>
    <mappers>
        <mapper resource="xml/CommomMapper.xml"/>
        <mapper resource="xml/TUser1Mapper.xml"/>
    </mappers>
</configuration>
```

### 配置DB

`db.properties`

```properties
mybatis.druid.url=jdbc:mysql://192.168.11.101:3306/consult
mybatis.druid.username=root
mybatis.druid.password=root
mybatis.druid.driver-class-name=org.gjt.mm.mysql.Driver
mybatis.druid.initialSize=2
mybatis.druid.minIdle=2
mybatis.druid.maxActive=2
mybatis.druid.maxWait=60000
mybatis.druid.timeBetweenEvictionRunsMillis=60000
mybatis.druid.minEvictableIdleTimeMillis=300000
mybatis.druid.validationQuery=SELECT 1 FROM DUAL
mybatis.druid.testWhileIdle=true
mybatis.druid.testOnBorrow=false
mybatis.druid.testOnReturn=false
mybatis.druid.poolPreparedStatements=true
mybatis.druid.maxPoolPreparedStatementPerConnectionSize=20
mybatis.druid.filters=stat,wall
mybatis.druid.connectionProperties=druid.stat.mergeSql=true;druid.stat.slowSqlMillis=5000
```

### 编写mapper接口

### 编写xml映射文件

### Java调用

```java
String resource = "mybatis-config.xml";
InputStream inputStream = null;
try {
    inputStream = Resources.getResourceAsStream(resource);
} catch (IOException e) {
    e.printStackTrace();
}
// 创建sqlsessionfactory
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
// 创建sqlsession
SqlSession sqlSession = sqlSessionFactory.openSession();
// 创建mapper代理 
CommonMapper mapper = sqlSession.getMapper(CommonMapper.class);
Map map = new HashMap();
map.put("areaCode","HN20");
map.put("areaName","HN20");
// 代理对象调用
List<ConsultConfigArea> consultConfigAreas = mapper.queryAreaByAreaCode(map);
System.out.println(consultConfigAreas);
```

## 