# SpringBoot

## 配置优先级

springBoot中支持三种格式的配置文件：

- 第一种：application.properties
- 第二种：application.yml
- 第三种：application.yaml

注意：虽然springboot支持多种格式配置文件，但在项目开发时，推荐统一使用一种格式的配置（yml为主流）

* SpringBoot除了支持配置文件属性配置，还支持java系统属性何命令行参数的方式进行属性配置

```
第一种：java系统属性
-Dserver.port=9000
第二种：命令行参数
--server.port=10010

```

![76441372205](SpringBoot第七课.assets/1764413722056.png)

---

打包项目：

1、执行maven打包指令package

2、执行java指令，运行jar包

注意：springboot项目进行打包时，需要引入spirng-boot-maven-plugin（官网骨架创建项目会自动添加该插件）

```
xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>

这是 Spring Boot 项目的 Maven 打包插件配置，主要用于：

将应用打包成可执行的 jar 文件

包含所有依赖项（fat JAR）

提供 Spring Boot 特有的 Maven 命令
```

----

### SpringBoot配置优先级(低到高)

- **application.yaml**
- **application.yml**
- **application.properties**
- **java系统属性**
- **命令行参数**

## Besn管理

### Bean的作用域

spring支持五种作用域，后三种在web环境才生效

![76451556525](SpringBoot第七课.assets/1764515565250.png)

@Scope（...）可设置bin作用域

注意：默认singleton的bean，在容器启动时被创建，可以使用@Lazy注解来延迟初始化（延迟到第一次使用时）

判断bean有无状态：

* 保存数据，有状态的bean（使用singleton）
* 无保存数据，无状态的bean（使用prototype）

---

**面试题1**：spring容器的bean是单例还是多例？单例的bean是什么时候实例化？

- 默认是单例
- 单例的bean，默认是项目启动时实例化（通过@Lazy可以延迟初始化）

**面试题2**：spring容器的bean是线程安全吗？

- bean的线程安全取决于bean的状态及bean的作用域
- 单例bean：如果是**无状态的bean**，内部不保存任何状态信息，则是**线程安全**
- 单例bean：如果是**有状态的bean**，内部会保存状态信息，多个线程会同时操作该bean时。可能会出现数据不一致问题，这样的bean是**线程不安全**

### 第三方的bean

- 如果要管理的bean对象来自第三方（不是自定义），是无法用@Component及衍生注解声明bean的，就需要用到**@bean注解**
- 若要管理的第三方bean对象，建议对这些bean进行集中分类配置，可以通过@Configuration注解声明一个配置类

![76451749498](SpringBoot第七课.assets/1764517494989.png)

![76451746530](SpringBoot第七课.assets/1764517465306.png)

注意：

- 如果第三方bean需要依赖其他bean对象，直接在bean定义方法中设置形参即可，容器会根据类型自动装配
- 通过@Bean注解的name或value属性可以声明bean的名称，如果不指定，默认bean的名称就是方法名

## SpringBoot原理篇

### 起步依赖

| 起步依赖名称                         | 功能描述                                            | 包含的核心技术                                |
| ------------------------------------ | --------------------------------------------------- | --------------------------------------------- |
| **spring-boot-starter**              | **核心 starter**，包含自动配置、日志、YAML 解析等。 | Spring Core, 日志 (Logback)                   |
| **spring-boot-starter-web**          | **构建 Web 应用**（含 RESTful）。                   | Spring MVC, Tomcat (内嵌容器), Jackson (JSON) |
| **spring-boot-starter-test**         | **测试**。                                          | JUnit, Spring Test, Mockito, AssertJ          |
| **spring-boot-starter-data-jpa**     | **Spring Data JPA**（基于 Hibernate）。             | Hibernate, Spring Data JPA, JPA API           |
| **spring-boot-starter-data-mongodb** | **MongoDB 数据访问**。                              | Spring Data MongoDB                           |
| **spring-boot-starter-data-redis**   | **Redis 数据访问**。                                | Spring Data Redis, Lettuce 客户端             |
| **spring-boot-starter-security**     | **Spring Security**（认证与授权）。                 | Spring Security                               |
| **spring-boot-starter-thymeleaf**    | **Thymeleaf 模板引擎**（构建 Web 视图）。           | Thymeleaf                                     |
| **spring-boot-starter-mail**         | **Java Mail 邮件发送**。                            | JavaMail                                      |
| **spring-boot-starter-cache**        | **Spring 框架的缓存支持**。                         | Spring Context Caching                        |
| **spring-boot-starter-actuator**     | **应用监控与管理端点**。                            | Spring Boot Actuator                          |

起步依赖下在 Maven 项目的 `pom.xml` 中的 `<dependencies>` 标签内添加。

### 自动配置

SpringBoot的自动配置是当spring项目启动后，一些配置类、bean对象就自动存入到IOC容器中，不需要手动声明，从而**简化开发和繁琐配置操作**

#### 实现方案

第一种：

![76451834641](SpringBoot第七课.assets/1764518346416.png)

第二种：

![76451839926](SpringBoot第七课.assets/1764518399267.png)

总结：

1、为什么在第三方依赖中使用@Component及其衍生注解声明bean不生效？

* 基于@Component及其衍生注解声明的bean要想生效，需要被组件扫描注解扫描到

2、哪些方案可以使其生效？

* a.通过@ComponentScan注解扫描指定的包


* b.@Import注解将其导入到IOC容器中（四种常见方式）  

普通类、配置类、ImportSelector实现类、@EnableXxx

### 源码跟踪

@SpringBootApplication注解是springboot工程引导类上，**最重要**的注解，由三部分组成：

- @SpringBootConfiguration：该注解与@Configuration注解作用相同，用来声明当前也是一个配置类
- @ComponentScan：组件扫描，默认扫描当前引导类所在及其子包
- @EnableAutoConfiguration: springboot实现自动化配置的核心注解

---

**自动配置-@Conditional:**

1. 作用：按照一定的条件进行判断，满足条件后才会注册对应的bean对象到springIOC容器
2. 位置：方法、类
3. **@Conditional本身是一个父注解，派生大量的子注解：**

- @ConditionalOnClass：判断环境中是否有对应字节码文件，才注册bean到IOC容器
- @ConditionalOnMissingBean：判断环境中没有对应的bean（类型或名称），才注册bean到IOC容器
- @ConditonalOnProperty：判断配置文件中对应属性和值，才注册bean到IOC容器

---

**总结：**

1. @Conditional 及其衍生注解的作用是什么？
  ● 满足给定条件后，注册对应的bean对象到Spring IOC容器中。

2. @Conditional及其衍生注解可以作用在什么地方？
  ● 方法上：针对于当前这个方法声明的bean
  ● 类上：针对于这个类中所有的方法声明的bean

3. 自己定义自动配置类的核心是什么？如何完成自动配置？
  ● 定义自动配置类
  ● 将自动配置类配置在 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports文件中

---

## 自定义starter

场景：在实际开发中，经常会定义些公共组件，提供给各个项目团队使用。而在SpringBoot项目中，会将公共组件封装为springboot的starter

| 特征                | 官方 Starter                   | 第三方/自定义 Starter                                        |
| ------------------- | ------------------------------ | ------------------------------------------------------------ |
| **GroupId**         | `org.springframework.boot`     | 通常是项目组织自己的 GroupId (如 `com.alibaba`, `org.mybatis`) |
| **ArtifactId 命名** | `spring-boot-starter-{功能名}` | `{功能名}-spring-boot-starter` (推荐) 或 `{功能名}-boot-starter` |

![76452311838](SpringBoot第七课.assets/1764523118387.png)

![76452320357](SpringBoot第七课.assets/1764523203576.png)

