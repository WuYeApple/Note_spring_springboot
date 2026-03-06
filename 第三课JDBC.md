# 第三课JDBC

JDBC就是使用java语言**操作关系型数据库的一套API**

```
//1.注册驱动
Class.forName("com.mysql.jdbc.Driver");
//2.获取连接对象
String url = "jdbc:mysql://127.0.0.1:3306/dbl?useSSL=false";
String username = "root";
String password = "1234";
Connection conn = DriverManager.getConnection(url, username, password);
//3.定义SQL
String sql = "update account set money = 2000 where id = 1";
//4.获取执行sql的对象
Statement stmt = conn.createStatement();
//5.执行sql
int count = stmt.executeUpdate(sql);
//6.处理结果
//System.out.println(count);
//7.释放资源
stmt.close();
conn.close();
```

## JDBC简介

概念：

- JDBC就是使用java语言操作关系型数据库的一套API
- 全称：JAVA数据库连接

**JDBC本质**：

- **sun公司定义的一套操作所有关系型数据库的规则，即接口**
- 各个数据库厂商去实现这套接口，**提供数据库驱动jar包**
- 我们可以**使用这套接口（JDBC）编程**，真正**执行**的代码是驱动**jar包中的实现类**

JDBC好处：

- 各数据库厂商使用相同的接口，JAVA代码不需要针对不同数据库分别开发
- 可随时替换底层数据库，访问数据库的JAVA代码基本不变

## JDBC快速入门

```
模板！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！！1
创建工程，导入驱动jar包

1、注册驱动
Class.forName("com.mysql.jdbc.Driver");

2、获取连接
Connection conn = DriverManager.getConnection(url, username, password);

3、定义SQL语句
String sql = "update...";

4、获取执行SQL对象
Statement stmt = conn.createStatement();

5、执行SQL
stmt.executeUpdate(sql);

6、处理返回结果
7、释放资源
--------------------------------------------------------------------
实例
public class JDBCDemo {
    public static void main(String[] args) throws Exception {
        //1. 注册驱动
        Class.forName("com.mysql.jdbc.Driver");
        
        //2. 获取连接
        // url: 数据库连接地址，指定协议、IP、端口和数据库名
        // username: 数据库用户名
        // password: 数据库密码
        String url = "jdbc:mysql://127.0.0.1:3306/dbl";
        String username = "root";
        String password = "1234";
        Connection conn = DriverManager.getConnection(url, username, password);
        
        //3. 定义sql
        String sql = "update account set money = 2000 where id = 1";
        
        //4. 获取执行sql的对象-创建Statement对象来执行SQL语句
        // Statement是执行静态SQL语句的接口
        Statement stmt = conn.createStatement();
        
        //5. 执行sql - 执行SQL更新语句并返回受影响的行数
        // executeUpdate()用于执行INSERT、UPDATE、DELETE等DML语句
        int count = stmt.executeUpdate(sql);//受影响的行数
        
        //6. 处理结果
        System.out.println(count);
        
        //7. 释放资源- 关闭数据库连接和语句对象
        // 必须按顺序关闭：先关闭Statement，再关闭Connection
        // 释放数据库连接资源，避免内存泄漏
        stmt.close();
        conn.close();
    }
}

```

1. **代码执行流程说明：**

2. 1. **注册驱动**：加载MySQL驱动程序类
   2. **建立连接**：创建与数据库的通信连接
   3. **准备SQL**：定义要执行的具体SQL命令
   4. **创建执行器**：获取执行SQL语句的对象
   5. **执行命令**：向数据库发送SQL命令并执行
   6. **处理响应**：对执行结果进行相应处理
   7. **释放资源**：关闭连接，释放系统资源

3. ---

4. ## JDBC API详细

### DriverManager

DriverManager（驱动管理类）作用：

1、注册驱动

2、获取数据连接

```
static Connection      getConnection(String url, String user, String password）

```

* 参数

1. **url：连接路径**

   语法：`jdbc:mysql://ip地址(域名):端口号/数据库名称?参数键值对1&参数键值对2...`

   示例：`jdbc:mysql://127.0.0.1:3306/db1`

   细节说明：

   - 如果连接的是本机MySQL服务器，并且MySQL服务默认端口是3306，则url可以简写为：`jdbc:mysql:///数据库名称?参数键值对`
   - 配置 `useSSL=false` 参数，禁用安全连接方式，解决警告提示

2. **user：用户名**

3. **password：密码**

### Connection

* Connection（数据库连接对象）作用：

​       1、获取执行SQL的对象

```
普通执行SQL的对象
Statement createStatement()
预编译SQL的执行SQL对象：防止SQL注入
PrepareStatement prepareStatement(sql)
执行存储过程的对象
CallableStatement prepareCall(sql)
```

​       2、管理事务

MySQL事务管理

```
开启事务：BEGIN; 或 START TRANSACTION;
提交事务：COMMIT;
回滚事务：ROLLBACK;

MYSQL默认自动提交事务
```

JDBC事务管理：Connection接口中定义3个对应的方法

```
开启事务：setAutoCommit(boolean autoCommit) - true为自动提交事务；false为手动提交事务，即为开启事务
提交事务：commit()
回滚事务：rollback()
```

### Statement

* Statement作用：

执行SQL语句

```
执行SQL语句

int executeUpdate(sql):执行DML、DDL语句
返回值：（1）DML语句影响的行数    （2）DDL语句执行后，执行成功也可能返回0
-------------------------------------------------------------------------------

ResultSet executeQuery(sql):执行DQL语句
返回值：ResultSet结果集对象
```

### ResultSet

* ResultSet（结果集对象）作用：

封装DQL查询语句的结果

```
ResultSet - stmt.executeQuery(sql): 执行DQL语句，返回ResultSet对象
```

* 获取查询结果

```
boolean next():
(1) 将光标从当前位置向前移动一行
(2) 判断当前行是否为有效行

返回值：
• true：有效行，当前行有数据
• false：无效行，当前行没有数据
--------------------------------------------------------------------
xxx getXxx(参数): 获取数据

xxx：数据类型；如：int getInt(参数)；String getString(参数)
参数：
• int：列的编号，从1开始
• String：列的名称


```

### PreparedStatement

作用：预编译SQL语句并执行：预防SQL注入问题

SQL注入：SQL注入是通过操作输入来修改先定义好的SQL语句，用以达到执行代码对服务器攻击的方法

1、获取 PreparedStatement 对象：

```
// SQL 语句中的参数值，使用？占位符替代
String sql = "select * from user where username = ? and password = ?";

// 通过Connection对象获取，并传入对应的sql语句
PreparedStatement pstmt = conn.prepareStatement(sql);
```

2、设置参数值	

```
PreparedStatement对象：setXxx(参数1，参数2)：给？赋值

➤ Xxx：数据类型；如 setInt(参数1，参数2)
➤ 参数：
□ 参数1：？的位置编号，从1开始
□ 参数2：？的值
```

3、下执行SQL

```
executeUpdate(); / executeQuery();：不需要再传递sql
```

**PreparedStatement原理：**

1、预编译SQL，性能提高

2、防止SQL注入，**将敏感字符进行转义**

### 数据库连接池

- 数据库连接池是个容器，负责分配、管理数据库连接
- 它允许应用程序重复使用一个现有的数据库连接，而不是再重新建立一个
- 避免因为没有释放数据库连接而引起数据库连接遗漏

好处：

- **资源重用**
- **提升系统响应速度**
- **避免数据库遗漏**

#### 数据库连接池实现

标准接口：DataSource

sun官方提供的数据库连接池标准接口，由第三方组织实现此接口

```
Connection getConnection（）

```

常见数据库连接池

- DBCP
- C3P0
- **Druid**：连接阿里巴巴开源的数据库连接池项目

```
//1. 导入jar包

//2. 定义配置文件

//3. 加载配置文件
Properties prop = new Properties();
prop.load(new FileInputStream("jdbc-demo/src/druid.properties"));

//4. 获取连接池对象
DataSource dataSource = DruidDataSourceFactory.createDataSource(prop);

//5. 获取数据库连接 Connection
Connection connection = dataSource.getConnection();

System.out.println(connection);
```

#### Driud使用步骤

1、导入jar包

2、定义配置文件

3、加载配置文件

4、获取数据库连接池对象

5、获取连接













