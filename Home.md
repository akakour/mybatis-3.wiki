Welcome to the mybatis-3 wiki!
# Mybatis

## Mybatis的简单使用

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

## 深入源码

### 解析配置文件

万物起源：`new SqlSessionFactoryBuilder().build(inputStream)`，从mybatis配置文件到SqlsessionFactory工厂。

`org.apache.ibatis.session.SqlSessionFactoryBuilder#build`

```java
  public SqlSessionFactory build(InputStream inputStream, String environment, Properties properties) {
    try {
      // 建立一个xml解析器
      XMLConfigBuilder parser = new XMLConfigBuilder(inputStream, environment, properties);
      //parse创建一个大管家 Configuration对象。
      return build(parser.parse());
    } catch (Exception e) {
    } 
  }
```

在mybatis的使用中，SqlsessionFactory作为SqlSession的工厂类，其创建时序是最早的，其具体实现是`DefaultSqlSessionFactory`，`DefaultSqlSessionFactory`的构造方法需要一个`Configuration`的入参。这就引出了Mybatis中，贯穿始末的一锅大对象`Configuration`，顾名思义`配置类`。mybatis在设计层面，相比于其他的流行框架来说，差了点味道，这一点在`配置`封装上可以体现出来。Mybatis的`Configuration`，可以说是一锅大杂烩，里面啥都有齐活了~。

那就先来看看这活怎么个整法: `org.apache.ibatis.builder.xml.XMLConfigBuilder#parse`

```java
  /**
   * 从指定的mybatis-xml配置文件 创建一个大管家 COnfiguration对象
   * @return
   */
  public Configuration parse() {
    if (parsed) {
      throw new BuilderException("Each XMLConfigBuilder can only be used once.");
    }
    parsed = true;
    // 解析xml
    parseConfiguration(parser.evalNode("/configuration"));
    return configuration;
  }
```

在前面`build`的时候，将xml配置文件封装成stream流的形式给了`XMLConfigBuilder`，这里就直接的`XMLConfigBuilder.parse()`，进行xml解析，xml的主root根是`<configuration>`标签。

mybatis的xml配置文件大致上是：[官方链接](https://mybatis.org/mybatis-3/zh/configuration.html)

<img src="https://akakour-image.oss-cn-hangzhou.aliyuncs.com/20210405205419.png" style="zoom:130%;" />

所以，`parseConfiguration(xxx)`将会对上面的各个标签进行解析。配置类比较多，所以直接看代码注释吧。在这里重点的会跟踪`<typeAliases>别名`和`<mapper>mapper映射`的源码。（其他标签配置会在使用到的时候，再回头来挖一下）

```java
  /**
   * 从xml中解析Configuration标签
   * @param root
   */
  private void parseConfiguration(XNode root) {
    try {
      //1. 解析properties标签，其实就是指向的一个properties文件，存储了k-v键值对，在后面的xml中可以用${key}这样的代替value
      propertiesElement(root.evalNode("properties"));
      //2. 解析<setting>标签，封装成k-v对象。会有setting key的check。
      Properties settings = settingsAsProperties(root.evalNode("settings"));
      //2.1 加载setting的VFS设定。VFS：虚拟文件系统.这里将配置的vfs实现类实例化之后，设置到大管家 Configuration中。
      loadCustomVfs(settings);
      //2.2 加载setting中配置的logImpl日志实现类，实例化之后设置到大管家Configuration中
      loadCustomLogImpl(settings);
      /**
       * 3. 解析 别名typeAliases 标签。
       */
      typeAliasesElement(root.evalNode("typeAliases"));
      //4. 解析plugins标签
      pluginElement(root.evalNode("plugins"));
      //5. 解析objectFactory标签 基本不会配置
      objectFactoryElement(root.evalNode("objectFactory"));
      //6. 解析objectWrapperFactory标签 基本不会去配置
      objectWrapperFactoryElement(root.evalNode("objectWrapperFactory"));
      //7. 解析reflectorFactory标签 基本不会去配置
      reflectorFactoryElement(root.evalNode("reflectorFactory"));
      // 配置configuration对象
      settingsElement(settings);
      //8. 解析environments标签
      environmentsElement(root.evalNode("environments"));
      //9. 解析databaseIdProvider 标签
      databaseIdProviderElement(root.evalNode("databaseIdProvider"));
      //10. 解析typerhandler标签
      typeHandlerElement(root.evalNode("typeHandlers"));
      /**
       *  重点 11。 解析mappers标签
       */
      mapperElement(root.evalNode("mappers"));
    } catch (Exception e) {
      throw new BuilderException("Error parsing SQL Mapper Configuration. Cause: " + e, e);
    }
  }
```

#### 解析别名配置

别名在mybatis中使用很广泛，比如resultType。一般别名有两种配置方式

```xml
<typeAliases>
    <typeAlias type="cn.xxx.pojo.ConsultConfigArea" alias="Area"/>
    <package name="cn.xxx.pojo"/> <!-- 配合类上加注解@Alias 例：@Alias("Area") --> 
</typeAliases>
```

别名的解析大体思路是，别名说白了就是要建立别名和实际类的映射关系，这些关系存放在`Configuration`大对象的`TypeAliasRegistry typeAliasRegistry`中，而中必然有个容器` Map<String, Class<?>> typeAliases`存储者alias <-->Class的映射。实际上`TypeAliasRegistry`有默认的别名，比如`String`和`String.class`。所以对于mybatis来说，上面两种配置上，前一种直接指定了Class和Alias的，直接存进typeAlias即可，后面一种以包名来配置的，则需要遍历包下面所有的class，查看是否有@Alias注解，如果有注解，且类不是接口类型，不是内部类类型，则可建立`@Alias(XXX)`的XXX和class的映射。

```java
private void typeAliasesElement(XNode parent) {
    if (parent != null) {
        for (XNode child : parent.getChildren()) {
            //1. 直接配置
            // <typeAliases>
            //    <package name="cn.xxx"/>
            //  </typeAliases> 这种扫描包形式的。
            if ("package".equals(child.getName())) {
                String typeAliasPackage = child.getStringAttribute("name");
           /**
           * 将会递归扫描class文件，寻找有@Alias注解的类，将类名和别名建立映射关系，最终设置到大管家 Configuration
           * 这里的递归扫包，和spring的思路不一样，挺别致，可以借鉴。留意。
           */
                configuration.getTypeAliasRegistry().registerAliases(typeAliasPackage);
            } else {
                //    <typeAliases>
                //      <typeAlias type="cn.enjoy.pojo.ConsultConfigArea" alias="Area"/>
                //    </typeAliases> 形式
                String alias = child.getStringAttribute("alias");
                String type = child.getStringAttribute("type");
                try {
                    Class<?> clazz = Resources.classForName(type);
                    if (alias == null) {
                        // 如果没有配置alias属性，将会以类名全小写设置一个默认的别名
                        typeAliasRegistry.registerAlias(clazz);
                    } else {
                        // 如果配置了alias别名，直接建立映射关系
                        typeAliasRegistry.registerAlias(alias, clazz);
                    }
                } catch (ClassNotFoundException e) {
                }
            }
        }
    }
}
```

<typeAlias>形式的没啥好看的了，就是简单的先看一下class是否存在，存在就建立alias和type的映射。

<package>形式：

```java
/**
* 扫packageName路劲下所有class文件，建立别名和类的映射关系
* @param packageName
*/
public void registerAliases(String packageName) {
    registerAliases(packageName, Object.class);
}

public void registerAliases(String packageName, Class<?> superType) {
    ResolverUtil<Class<?>> resolverUtil = new ResolverUtil<>();
    resolverUtil.find(new ResolverUtil.IsA(superType), packageName);
    Set<Class<? extends Class<?>>> typeSet = resolverUtil.getClasses();
    // 找到packagename下面的所有类
    for (Class<?> type : typeSet) {
        // Ignore inner classes and interfaces (including package-info.java)
        // Skip also inner classes. See issue #6
        // 非接口，非内部类
        if (!type.isAnonymousClass() && !type.isInterface() && !type.isMemberClass()) {
            // 找Alias注解，将注解的内容（别名）和class建立映射关系
            registerAlias(type);
        }
    }
}

/**
* 需要Alias，建立别名和类的映射
* @param type
*/
public void registerAlias(Class<?> type) {
    String alias = type.getSimpleName();
    Alias aliasAnnotation = type.getAnnotation(Alias.class);
    if (aliasAnnotation != null) {
        alias = aliasAnnotation.value();
    }
    // 建立映射
    registerAlias(alias, type);
}
```

> **别名处理的简单总结**
>
> 1. 直接配置了<typeAlias>的，先看type的class是否存在，存在就建立type和alias的映射
> 2. 配置了<package>的，先拿到package下面的所有class类，判断是否是非接口非内部类（最普通的类）,然后查看类上是否有@Alias注解，有的就建立Alias和class映射。
> 3. 最终这些映射关系都存储在配置类Configuration大对象的别名注册器typeAliasRegistry内部的一个Set容器中，key就是别名，value就是别名对应的class类对象。

#### 解析mapper映射文件

使用mybatis的一大核心亮点就是mybatis作为一个优秀的ORM框架，建立起实体接口和sql的映射关系。这里有几个比较关键的点，mapper的namsespace对应的是接口类的全限定名，mapper中`<select|insert|update|delete>`标签的id对应的是接口类中的方法名，这两点要清晰，将在源码中会有体现。mapper的指定，mybatis提供了如下几种方式:

```xml
<!-- 使用相对于类路径的资源引用 -->
<mappers>
  <mapper resource="org/mybatis/builder/AuthorMapper.xml"/>
  <mapper resource="org/mybatis/builder/BlogMapper.xml"/>
  <mapper resource="org/mybatis/builder/PostMapper.xml"/>
</mappers>
<!-- 使用完全限定资源定位符（URL） -->
<mappers>
  <mapper url="file:///var/mappers/AuthorMapper.xml"/>
  <mapper url="file:///var/mappers/BlogMapper.xml"/>
  <mapper url="file:///var/mappers/PostMapper.xml"/>
</mappers>
<!-- 使用映射器接口实现类的完全限定类名 -->
<mappers>
  <mapper class="org.mybatis.builder.AuthorMapper"/>
  <mapper class="org.mybatis.builder.BlogMapper"/>
  <mapper class="org.mybatis.builder.PostMapper"/>
</mappers>
<!-- 将包内的映射器接口实现全部注册为映射器 -->
<mappers>
  <package name="org.mybatis.builder"/>
</mappers>
```

```java
/**
   *  解析mappers标签
   * @param parent
   * @throws Exception
   */
private void mapperElement(XNode parent) throws Exception {
    if (parent != null) {
        for (XNode child : parent.getChildren()) {
            //1. package包扫描形式
            // 包扫描形式似乎需要xml和interface接口类在同一个文件夹下面，要是xml在resource文件夹下，似乎会报错找不到
            if ("package".equals(child.getName())) {
                String mapperPackage = child.getStringAttribute("name");
                // 将mapper接口注册到大管家的mapperRegistry属性中。
                configuration.addMappers(mapperPackage);
            } else {
                //2. 直接配置形式
                //2.1  <mapper resource="xml/CommomMapper.xml"/>的resource属性形式
                String resource = child.getStringAttribute("resource");
                //2.2  <mapper url=""/>的url属性形式
                String url = child.getStringAttribute("url");
                //2.3  <mapper class="cn.xxx.XXClass"/>的class属性形式
                String mapperClass = child.getStringAttribute("class");
                if (resource != null && url == null && mapperClass == null) {
                    ErrorContext.instance().resource(resource);
                    /**
                    * 重点 直接看 resource形式
                     */
                    // 2.1.1 将配置的mapper.xml封装成流的形式
                    InputStream inputStream = Resources.getResourceAsStream(resource);
                    // 2.1.2 为mapper.xml创建解析器
                    XMLMapperBuilder mapperParser = new XMLMapperBuilder(inputStream, configuration, resource, configuration.getSqlFragments());
                    // 2.1.3 解析mapper.xml
                    mapperParser.parse();
                } else if (resource == null && url != null && mapperClass == null) {
                    ErrorContext.instance().resource(url);
                    InputStream inputStream = Resources.getUrlAsStream(url);
                    XMLMapperBuilder mapperParser = new XMLMapperBuilder(inputStream, configuration, url, configuration.getSqlFragments());
                    mapperParser.parse();
                } else if (resource == null && url == null && mapperClass != null) {
                    Class<?> mapperInterface = Resources.classForName(mapperClass);
                    configuration.addMapper(mapperInterface);
                } else {
                    throw new BuilderException("A mapper element may only specify a url, resource or class, but not more than one.");
                }
            }
        }
    }
}
```

主要思路大同小异，重点看一下，指定xml和扫包两种形式的。

无论是`resource`还是`url`，最终都是将xml文件读入到文件流，交给XMLMapperBuilder去解析。注意的是XMLMapperBuilder对象不仅持有了文件流，还持有了Configuration对象，因为，最终xml解析完成后将会存放在Configuration的mapperRegistry注册器中。

`org.apache.ibatis.builder.xml.XMLMapperBuilder#parse`

```java
/**
   *  解析mapper.xml
   */
public void parse() {
    // 未加载过的mapper.xml 所以可以看出同一个大管家对象会有缓存
    if (!configuration.isResourceLoaded(resource)) {
        /**
       * 解析maper标签
       */
        configurationElement(parser.evalNode("/mapper"));
        // 标记已经加载过了
        configuration.addLoadedResource(resource);
        bindMapperForNamespace();
    }
    parsePendingResultMaps();
    parsePendingCacheRefs();
    parsePendingStatements();
}
```

解析是以<mapper>标签为入口的,而且会先判断是否已经解析过（缓存）。

```java
private void configurationElement(XNode context) {
    try {
        //1. 获取namespace
        String namespace = context.getStringAttribute("namespace");
        if (namespace == null || namespace.equals("")) {
            throw new BuilderException("Mapper's namespace cannot be empty");
        }
        //设置当前正在加载的namespace,
        builderAssistant.setCurrentNamespace(namespace);
        // 2. 解析cache-ref标签
        cacheRefElement(context.evalNode("cache-ref"));
        // 3. 解析cache 标签: 配置当前二级缓存实现类。
        cacheElement(context.evalNode("cache"));
        // 4. 解析parameterMap 标签
        parameterMapElement(context.evalNodes("/mapper/parameterMap"));
        // 5. 解析resultMap标签
        resultMapElements(context.evalNodes("/mapper/resultMap"));
        // 6. 解析sql标签
        sqlElement(context.evalNodes("/mapper/sql"));
        /**
       * 7. 解析CRUD的sql文标签：select|insert|update|delete
       */
        buildStatementFromContext(context.evalNodes("select|insert|update|delete"));
    } catch (Exception e) {
        throw new BuilderException("Error parsing Mapper XML. The XML location is '" + resource + "'. Cause: " + e, e);
    }
}
```

在解析中，每一个子标签在configuration中都有属性与之对应，在创建`mapperRegistry`对象的时候，将configuration作为入参给了mapperRegister，所以mapperRegister也就持有了configuration中mapper标签子标签的实际内容。（理论上来说，按照面向对象编程的思想，mapper标签是一个对象，内含有各种子标签对象，这样和xml就对应的比较清楚，但是mybatis并没有这样，比较扁平化的将所有信息存在一个Configuration对象中，mapperRegister要想用到mapper下面的信息，则自己去持有Configuration的this。这一点在部分读者看来有点奇怪。我推测大概原因是，可能后续的操作中用到mapper下面的信息比较频繁，所以直接缓存在configuration中，不需要先去MapperRegistor里面拿，比较麻烦）

##### 解析SQL文

```java
public void parseStatementNode() {
    String id = context.getStringAttribute("id");
    String databaseId = context.getStringAttribute("databaseId");
    //如果 select|insert|update|delete 标签配置的databaseid不符合当前环境，将会跳过解析
    if (!databaseIdMatchesCurrent(id, databaseId, this.requiredDatabaseId)) {
      return;
    }
    // 获取标签种类
    String nodeName = context.getNode().getNodeName();
    SqlCommandType sqlCommandType = SqlCommandType.valueOf(nodeName.toUpperCase(Locale.ENGLISH));
    // 判断是否是<select> 标签
    boolean isSelect = sqlCommandType == SqlCommandType.SELECT;
    // select，默认flushCache 关闭
    boolean flushCache = context.getBooleanAttribute("flushCache", !isSelect);
    // select, 默认useCache开启，即二级缓存单个sql默认开启，所以最终二级缓存默认情况需要看全局配置。
    boolean useCache = context.getBooleanAttribute("useCache", isSelect);
    // resultOrdered，默认关闭
    boolean resultOrdered = context.getBooleanAttribute("resultOrdered", false);
    // 处理 Include 标签，替换include标签
    XMLIncludeTransformer includeParser = new XMLIncludeTransformer(configuration, builderAssistant);
    includeParser.applyIncludes(context.getNode());
    // 处理 parameterType属性
    String parameterType = context.getStringAttribute("parameterType");
    Class<?> parameterTypeClass = resolveClass(parameterType);
    String lang = context.getStringAttribute("lang");
    LanguageDriver langDriver = getLanguageDriver(lang);
    // 处理selectkey属性
    processSelectKeyNodes(id, parameterTypeClass, langDriver);

    // Parse the SQL (pre: <selectKey> and <include> were parsed and removed)
    KeyGenerator keyGenerator;
    String keyStatementId = id + SelectKeyGenerator.SELECT_KEY_SUFFIX;
    keyStatementId = builderAssistant.applyCurrentNamespace(keyStatementId, true);
    if (configuration.hasKeyGenerator(keyStatementId)) {
      keyGenerator = configuration.getKeyGenerator(keyStatementId);
    } else {
      keyGenerator = context.getBooleanAttribute("useGeneratedKeys",
          configuration.isUseGeneratedKeys() && SqlCommandType.INSERT.equals(sqlCommandType))
          ? Jdbc3KeyGenerator.INSTANCE : NoKeyGenerator.INSTANCE;
    }

    /**
     * 重中之重 。 这里将会把 select|insert|update|delete 封装成sqlnode的树行结构
     */
    SqlSource sqlSource = langDriver.createSqlSource(configuration, context, parameterTypeClass);
    // 解析statementType属性，默认是PREPARED
    StatementType statementType = StatementType.valueOf(context.getStringAttribute("statementType", StatementType.PREPARED.toString()));
    // 解析fetchSize，默认null
    Integer fetchSize = context.getIntAttribute("fetchSize");
    // 解析timeout
    Integer timeout = context.getIntAttribute("timeout");
    // 解析parameterMap
    String parameterMap = context.getStringAttribute("parameterMap");
    // 解析resultType
    String resultType = context.getStringAttribute("resultType");
    Class<?> resultTypeClass = resolveClass(resultType);
    // 解析 resultmap
    String resultMap = context.getStringAttribute("resultMap");
    // 解析 resultsetype
    String resultSetType = context.getStringAttribute("resultSetType");
    ResultSetType resultSetTypeEnum = resolveResultSetType(resultSetType);
    if (resultSetTypeEnum == null) {
      resultSetTypeEnum = configuration.getDefaultResultSetType();
    }
    // 解析 keyproperty属性
    String keyProperty = context.getStringAttribute("keyProperty");
    // 解析keycolum
    String keyColumn = context.getStringAttribute("keyColumn");
    // 解析resultSets
    String resultSets = context.getStringAttribute("resultSets");

    // 最终封装成mappedstatement对象
    builderAssistant.addMappedStatement(id, sqlSource, statementType, sqlCommandType,
        fetchSize, timeout, parameterMap, parameterTypeClass, resultMap, resultTypeClass,
        resultSetTypeEnum, flushCache, useCache, resultOrdered,
        keyGenerator, keyProperty, keyColumn, databaseId, langDriver, resultSets);
  }
```

上面这一大段代码，看起来很复杂，归纳起来就是做了一件事，解析`<SELECT>`,`<UPDATE>`,`<INSERT>`,`<DELETE>`标签，解析各种属性，最终创建成一个`MapperStatement`对象，缓存到configuration的mappedStatements map中，key是id，value是MappedStatement。

这里核心这点要关注的是，sql文的主体是怎么解析出来怎么缓存的，因为后续创建mapper代理以及sql调用会用到，也是平时使用中最核心的部分。在mybatis源码中，sql文部分最终会被解析成`SqlSource`对象，包括`DynamicSqlSource`和`RawSqlSource`。前者`DynamicSqlSource`是当sql是动态sql的时候，如`${XXX}`；后者`RawSqlSource`只有在sql完全是静态sql时。

这里着重追踪`DynamicSqlSource`的创建过程。

