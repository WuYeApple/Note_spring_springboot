# MyBatis

- MyBatis是一款优秀的**持久层框架**，用于简化JDBC开发
- MyBatis本是Apache的一个开源项目iBatis

持久层

- 负责将数据保存到数据库的那一层代码
- **javaEE三层框架：表现层、业务层、持久层**

框架

- 框架就是一个半成品软件，是一套可重用的、通用的、软件基础代码模型
- 在框架的基础之上构建软件编码更高效、规范、通用、可扩展

```java
SqlSessionFactory - 创建SqlSession的工厂
SqlSesion - 包含执行SQL操作的方法
Mapper接口 - 定义数据库操作方法
Mapper XML - 编写SQL语句的配置文件
```

```java
依赖配置pom.xml
<?xml version="1.0" encoding="UTF-8"?>
<project>
    <dependencies>
        <!-- MyBatis核心库 -->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.5.10</version>
        </dependency>
        
        <!-- MySQL数据库驱动 -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>8.0.33</version>
        </dependency>
    </dependencies>
</project>
------------------------------------------------------------------------------
用户类 - User.java
package com.example;

// 这个类就像是一个"用户信息盒子"
public class User {
    private Integer id;      // 用户ID
    private String name;    // 用户名
    private String email;   // 邮箱
    
    // 空构造方法（MyBatis需要）
    public User() {}
    
    // 带参数的构造方法
    public User(String name, String email) {
        this.name = name;
        this.email = email;
    }
    
    // Getter和Setter方法（MyBatis通过这些方法存取数据）
    public Integer getId() { return id; }
    public void setId(Integer id) { this.id = id; }
    
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    
    // 为了方便显示，重写toString方法
    @Override
    public String toString() {
        return "用户[ID=" + id + ", 姓名=" + name + ", 邮箱=" + email + "]";
    }
}
------------------------------------------------------------------------------------------------
操作接口 - UserMapper.java
package com.example;

import java.util.List;

// 这个接口定义了能对用户数据做什么操作   -这个接口就像是一个"功能说明书"，只说了能做什么，没说具体怎么做。
public interface UserMapper {
    // 添加用户
    int addUser(User user);
    
    // 根据ID查找用户
    User findUserById(int id);
    
    // 查找所有用户
    List<User> findAllUsers();
    
    // 更新用户信息
    int updateUser(User user);
    
    // 删除用户
    int deleteUser(int id);
}
----------------------------------------------------------------------
总配置文件 - MyBatis - config.xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">

<configuration>
    <!-- 环境配置 - 告诉MyBatis连接哪个数据库 -->
    <environments default="development">
        <environment id="development">
            <!-- 事务管理方式 -->
            <transactionManager type="JDBC"/>
            <!-- 数据源配置 -->
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/test_db"/>
                <property name="username" value="root"/>
                <property name="password" value="123456"/>
            </dataSource>
        </environment>
    </environments>
    
    <!-- 告诉MyBatisSQL配置文件在哪里 -->
    <mappers>
        <mapper resource="UserMapper.xml"/>
    </mappers>
</configuration>
----------------------------------------------------------------------------
localhost:3306 → 你的数据库地址和端口

test_db → 你的数据库名

root → 你的数据库用户名

123456 → 你的数据库密码
---------------------------------------------------------------------------------
SQL配置文件 - UserMapper.xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<!-- 这个文件告诉MyBatis具体怎么执行每个操作 -->
<mapper namespace="com.example.UserMapper">
    
    <!-- 添加用户 -->
    <!-- id对应接口中的方法名 -->
    <insert id="addUser" parameterType="com.example.User">
        INSERT INTO users(name, email) 
        VALUES(#{name}, #{email})
    </insert>
    
    <!-- 根据ID查询用户 -->
    <select id="findUserById" parameterType="int" 
            resultType="com.example.User">
        SELECT id, name, email FROM users WHERE id = #{id}
    </select>
    
    <!-- 查询所有用户 -->
    <select id="findAllUsers" resultType="com.example.User">
        SELECT id, name, email FROM users
    </select>
    
    <!-- 更新用户 -->
    <update id="updateUser" parameterType="com.example.User">
        UPDATE users SET name=#{name}, email=#{email} 
        WHERE id=#{id}
    </update>
    
    <!-- 删除用户 -->
    <delete id="deleteUser" parameterType="int">
        DELETE FROM users WHERE id=#{id}
    </delete>
</mapper>
#{name} → 获取User对象的name属性值

parameterType → 传入参数的类型

resultType → 返回结果的类型
================================================================================
主程序 - Main.java
package com.example;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;
import java.io.InputStream;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("=== MyBatis 简单演示 ===");
            
            // 第一步：读取配置文件（就像读说明书）
            String configFile = "mybatis-config.xml";
            InputStream inputStream = Resources.getResourceAsStream(configFile);
            
            // 第二步：创建SqlSessionFactory（就像建一个工厂）
            SqlSessionFactory sqlSessionFactory = 
                new SqlSessionFactoryBuilder().build(inputStream);
            
            // 第三步：获取SqlSession（就像从工厂拿一个工具）
            // try-with-resources 自动关闭资源
            try (SqlSession sqlSession = sqlSessionFactory.openSession()) {
                
                // 第四步：获取Mapper（就像拿到具体的操作工具）
                UserMapper userMapper = sqlSession.getMapper(UserMapper.class);
                
                // 开始测试各种操作
                
                // 1. 添加用户
                System.out.println("\n1. 添加用户...");
                User newUser = new User("张三", "zhangsan@email.com");
                int addResult = userMapper.addUser(newUser);
                sqlSession.commit(); // 记得提交事务！
                System.out.println("添加结果: " + addResult + " 行受影响");
                System.out.println("新用户ID: " + newUser.getId());
                
                // 2. 查询用户
                System.out.println("\n2. 查询用户...");
                User foundUser = userMapper.findUserById(newUser.getId());
                System.out.println("查询结果: " + foundUser);
                
                // 3. 查询所有用户
                System.out.println("\n3. 查询所有用户...");
                List<User> allUsers = userMapper.findAllUsers();
                System.out.println("所有用户:");
                for (User user : allUsers) {
                    System.out.println("  " + user);
                }
                
                // 4. 更新用户
                System.out.println("\n4. 更新用户...");
                foundUser.setName("李四");
                foundUser.setEmail("lisi@email.com");
                int updateResult = userMapper.updateUser(foundUser);
                sqlSession.commit();
                System.out.println("更新结果: " + updateResult + " 行受影响");
                
                // 5. 再次查询验证更新
                User updatedUser = userMapper.findUserById(foundUser.getId());
                System.out.println("更新后的用户: " + updatedUser);
                
                // 6. 删除用户
                System.out.println("\n5. 删除用户...");
                int deleteResult = userMapper.deleteUser(updatedUser.getId());
                sqlSession.commit();
                System.out.println("删除结果: " + deleteResult + " 行受影响");
                
            } // 这里会自动关闭sqlSession
            
            System.out.println("\n=== 演示结束 ===");
            
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
-------------------------------------------------------------------------------------
数据库表准备
-- 创建数据库
CREATE DATABASE test_db;

-- 使用数据库
USE test_db;

-- 创建用户表
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    email VARCHAR(100)
);
```



## 解决SQL映射文件警告提示

产生原因：Idea和数据库没有建立连接，不识别表信息

解决方式：在Idea中配置MySQL数据库连接

![76414042712](MyBatis第五课.assets/1764140427125.png)

## Mapper代理开发

- 开发效率提升
- 代码质量提高
- 维护性增强
- 灵活性增加

**总结：Mapper代理开发让MyBatis从"SQL映射框架"升级为"数据访问层框架"，提供了更加面向对象、类型安全、易于维护的开发方式**

## MyBatis核心配置文件

```
<configuration>
    <!-- 第1部分：属性配置 -->
    <properties></properties>
    
    <!-- 第2部分：设置配置 -->
    <settings></settings>
    
    <!-- 第3部分：类型别名 -->
    <typeAliases></typeAliases>
    
    <!-- 第4部分：类型处理器 -->
    <typeHandlers></typeHandlers>
    
    <!-- 第5部分：对象工厂 -->
    <objectFactory></objectFactory>
    
    <!-- 第6部分：插件 -->
    <plugins></plugins>
    
    <!-- 第7部分：环境配置（最重要！） -->
    <environments></environments>
    
    <!-- 第8部分：数据库厂商标识 -->
    <databaseIdProvider></databaseIdProvider>
    
    <!-- 第9部分：映射器配置 -->
    <mappers></mappers>
</configuration>

```

重要配置总结：

1. **数据库连接**：`environments → dataSource`
2. **SQL映射**：`mappers` 告诉MyBatis去哪找SQL
3. **行为控制**：`settings` 控制MyBatis的各种行为
4. **简化配置**：`typeAliases` 和 `properties` 让配置更简洁

| 配置块         | 作用     | 是否必须 | 常用值                       |
| -------------- | -------- | -------- | ---------------------------- |
| `properties`   | 外部配置 | 否       | `resource="jdbc.properties"` |
| `settings`     | 行为控制 | 否       | 驼峰映射、缓存等             |
| `typeAliases`  | 简化类名 | 否       | `package name="..."`         |
| `environments` | 环境配置 | **是**   | 数据源、事务管理器           |
| `mappers`      | SQL映射  | **是**   | `package name="..."`         |

**细节：配置各个标签时，需遵守前后顺序**



## Param注解

![77018949576](MyBatis第五课.assets/1770189495761.png)

如果不是基于官方骨架创建，预编译后参数名会变



## XML映射配置

默认规则

1、XML映射文件的名称与Mapper接口名称一致，并且将XML映射文件和Mapper接口放置在相同包下（同包同名）

2、XML映射文件的namespace属性为Mapper接口全限定名一致

3、XML映射文件中sql语句的id与Mapper接口中的方法名一致，并保持返回类型一致

![77019014149](MyBatis第五课.assets/1770190141499.png)

如果不进行规范，可以自己配置XML映射文件的位置

![77019081213](MyBatis第五课.assets/1770190812137.png)







