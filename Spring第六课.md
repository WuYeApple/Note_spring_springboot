# Spring

## 配置文件格式

- SpringBoot项目提供多种属性配置方式（properties、yaml、yml）

```
方式一：YAML 格式 (application.yml)
spring:
  datasource:
    driver-class-name: com.mysql.jdbc.Driver
    url: jdbc:mysql://localhost:3306/web01
    username: root
    password: 1234

方式二：Properties 格式 (application.properties)
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/web01
spring.datasource.username=root
spring.datasource.password=1234


-----------------------------------------------------------
定义对象/Map集合：
user:
 name:张三
 age：18
 
定义数组/List/Set集合：
hobby:
 - java
 - game
 - sport
```

| 特性                | YAML (.yml)        | Properties (.properties) |
| ------------------- | ------------------ | ------------------------ |
| **文件格式**        | 层次结构，使用缩进 | 扁平结构，使用点号分隔   |
| **可读性**          | ⭐⭐⭐⭐⭐（层次清晰）  | ⭐⭐⭐（较冗长）            |
| **复杂配置**        | ✅ 支持良好         | ❌ 支持较差               |
| **特殊字符**        | 处理较好           | 需要转义                 |
| **Spring 官方推荐** | ✅                  | ⭐⭐                       |

YAML 格式：

1. **使用空格缩进**（不要用Tab）
2. **相同层级对齐**
3. **键值对用冒号+空格**
4. **数组用短横线+空格**
5. **多文档用 --- 分隔**
6. **注释用 #**

## Restful

REST,表述性状态转换，是一种软件架构风格

![76432326080](Spring第六课.assets/1764323260802.png)

REST风格的特点

- URL定义资源

- HTTP动词描述操作

  ​

  REST风格四种请求及对应操作：


- GET:查询
- POST：新增
- PUT：修改
- DELETE：删除

### Apifox

介绍：Apifox是一款集成了Api文档、Api调试、Api Mock、Api测试的一体化协作平台

作用：接口文档管理、接口请求测试、Mock服务

## Logback

配置文件名：Logback.xml

配置文件是对Logback日志框架输出的日志进行控制，可以配置输出的格式、位置及日志开关等

**常用两种输出日志：控制台、系统文件**

```
日志案例
@Slf4j
@RestController
public class DeptController {
    @Autowired
    private DeptService deptService;
    
    /**
     * 根据ID删除部门
     */
    @DeleteMapping("/depts")
    public Result delete(Integer id){
        log.info("根据ID删除部门: {}", id);
        deptService.delete(id);
        return Result.success();
    }
}
```



```
<!-- 控制台输出 -->
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <!-- 编码配置 -->
    <encoding>UTF-8</encoding>
    
    <!-- 输出格式配置 -->
    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n</pattern>
    </encoder>
</appender>
----------------------------------------------------------------------------------------
<!-- 系统文件输出 -->
<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <!-- 日志文件路径 -->
    <file>logs/application.log</file>
    
    <!-- 滚动策略 -->
    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
        <!-- 按天滚动，文件名为 application.2023-10-01.log -->
        <fileNamePattern>logs/application.%d{yyyy-MM-dd}.log</fileNamePattern>
        <!-- 保留 30 天的日志 -->
        <maxHistory>30</maxHistory>
    </rollingPolicy>
    
    <!-- 输出格式配置 -->
    <encoder>
        <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n</pattern>
        <charset>UTF-8</charset>
    </encoder>
</appender>![76432969281](SpringBoot第六课.assets/1764329692817.png)
```

![76432969281](Spring第六课.assets/1764329692817.png)



Logback记录日志的步骤

- 引入Logback的依赖、配置文件logback.xml
- 定义日志记录对象logger，调用方法（debug/info/...）记录日志

## AOP

**AOP（面向切面编程、面向方面编程），可简单理解为面向特定方法编程**

场景：记录系统的操作日志、事务管理、权限控制...

优势：

- 减少重复代码
- 提高开发效率
- 维护方便

### springAOP快速入门

1、导入依赖：在pom.xml中引入AOP依赖

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

2、编写AOP程序

```
@Aspect
@Component   //让 Spring 容器管理这个切面类的实例，没有 @Component，Spring 无法发现和创建这个切面
public class RecordTimeAspect {
    
    private static final Logger log = LoggerFactory.getLogger(RecordTimeAspect.class);
    
    @Around("execution(* com.itheima.service.impl.*.*(..))")
    public Object recordTime(ProceedingJoinPoint pjp) throws Throwable {
        long beginTime = System.currentTimeMillis();
        Object result = pjp.proceed();
        long endTime = System.currentTimeMillis();
        log.info("执行耗时: {} ms", endTime - beginTime);
        return result;
    }
}
```

| 概念                     | 说明                       | 示例                        |
| ------------------------ | -------------------------- | --------------------------- |
| **Aspect（切面）**       | 描述通知与切入点的对应关系 | 通知+切入点                 |
| **Join Point（连接点）** | 可以被AOP控制的方法        | 方法调用、异常处理          |
| **Pointcut（切入点）**   | 匹配连接点的表达式         | `execution(* com..*.*(..))` |
| **Advice（通知）**       | 重复逻辑，也就是共性功能   | `@Around` 环绕通知          |
| **Target（目标对象）**   | 通知所应用的对象           |                             |

技术要点总结

1. **依赖配置**：必须引入 `spring-boot-starter-aop` 依赖
2. **切面声明**：使用 `@Aspect` + `@Component` 定义切面
3. **切入点表达式**：正确编写 execution 表达式匹配目标方法
4. **环绕通知**：使用 `ProceedingJoinPoint.proceed()` 调用目标方法
5. **异常处理**：确保异常能够正常抛出，不影响业务逻辑
6. **性能考虑**：AOP 会增加一定的性能开销，避免过度使用

![76433353715](Spring第六课.assets/1764333537159.png)

![76433355395](Spring第六课.assets/1764333553950.png)

### 通知类型

根据通知方法执行时机不同，将通知类型分为以下常见的五类：

![76440774514](Spring第六课.assets/1764407745148.png)

注意：

- @Around环绕通知需要自己调用ProceedingJoinPoint.proceed（）来让原始方法执行，其他通知不需要考虑目标方法执行
- @Around环绕通知方法的返回值，必须指定为Object，来接收原始方法的返回值

#### PointCut

![76440834768](Spring第六课.assets/1764408347681.png)

### 通知顺序

当有多个切面的切入点都匹配到了目标方法，目标方法运行时，多个通知方法都会被执行

执行顺序：

不同切面类中，默认按照切面类的**类名字母排序**：

目标方法前的通知方法：字母排名靠前的先执行

目标方法后的通知方法：字母排名靠前的后执行

![76440888341](Spring第六课.assets/1764408883416.png)



### 切入点表达式

介绍：描述切入点方法的一种表达式

作用：用来决定项目中的哪些方法需要加入通知

常见形式：

1、execution(...) : 根据方法的签名来匹配

```
execution（访问修饰符？ 返回值 包名.类名.？方法名（方法参数） throws 异常？）
带？的表示可省略部分

* 代表通配符，匹配任意内容（但长度至少为1）。

.. 用途广泛：

在参数列表中：代表匹配任意数量、任意类型的参数。

在包名中：代表匹配该包及其所有子包。
-------------------------------------------------------------------------------------
总结：
execution(返回类型 包.类.方法(参数))，用 * 和 .. 进行模糊匹配，越精确越好。
```

假设我们有服务类 `com.example.service.UserService`。

| 场景                      | 表达式示例                                                   | 解释                                                         |
| ------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **1. 最精确匹配**         | `execution(public void com.example.service.UserService.addUser(com.example.model.User))` | 精确匹配 `UserService` 中入参为 `User` 对象的 `addUser` 方法。 |
| **2. 匹配所有方法**       | `execution(* *(..))`                                         | 匹配**所有类**的**所有方法**。                               |
| **3. 匹配包下所有类**     | `execution(* com.example.service.*.*(..))`                   | 匹配 `com.example.service` **包下**（不包含子包）所有类的所有方法。 |
| **4. 匹配包及子包**       | `execution(* com.example.service..*.*(..))`                  | 匹配 `com.example.service` **包及其所有子包**下所有类的所有方法。 |
| **5. 匹配特定类所有方法** | `execution(* com.example.service.UserService.*(..))`         | 匹配 `UserService` 类的所有方法。                            |
| **6. 匹配方法名开头**     | `execution(* com.example.service.UserService.get*(..))`      | 匹配 `UserService` 类中所有以 **get 开头**的方法。           |
| **7. 匹配特定返回类型**   | `execution(com.example.model.User com.example.service.*.*(..))` | 匹配 `service` 包下所有返回类型为 `User` 的方法。            |
| **8. 匹配参数列表**       | `execution(* *(*, String))`                                  | 匹配所有**有两个参数**，且**第二个参数是 String 类型**的方法。 |
| **9. 匹配至少一个参数**   | `execution(* *.set*(*))`                                     | 匹配所有以 `set` 开头且**至少有一个参数**的方法。            |
| **10. 匹配无参方法**      | `execution(* *.get*())`                                      | 匹配所有以 `get` 开头且**没有参数**的方法。                  |

2、@annotation（...）: 切入点表达式，用于匹配标识特定注解的方法

与@annoation匹配，被标记的方法才算切入点方法

![76441149720](Spring第六课.assets/1764411497207.png)

-----------------

### 连接点

**Spring AOP 只支持方法级别的连接点**，**通过 JoinPoint 获取执行上下文，通过 ProceedingJoinPoint 控制方法执行流程。**

在spring中用**Joinpoint**抽象了连接点，用它可以获得方法执行时的相关信息，如目标类名、方法名、方法参数等

- 对于@Around通知，获取连接点信息只能使用  ProcedingJoinPoint
- 对于其他四种通知，获取连接点信息只能使用 JoinPoint ，它是ProceedingJoinPoint的父类型

核心 API：`JoinPoint` 接口

在通知方法中，可以通过 `JoinPoint` 参数获取连接点的详细信息。

主要方法：

| 方法                  | 说明             | 常用度 |
| --------------------- | ---------------- | ------ |
| `getSignature()`      | 获取方法签名     | ⭐⭐⭐⭐⭐  |
| `getArgs()`           | 获取方法参数数组 | ⭐⭐⭐⭐⭐  |
| `getTarget()`         | 获取目标对象     | ⭐⭐⭐⭐   |
| `getThis()`           | 获取代理对象     | ⭐⭐⭐    |
| `getSourceLocation()` | 获取源位置       | ⭐⭐     |

```
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class JoinPointDemoAspect {

    @Before("execution(* com.example.service.*.*(..))")
    public void beforeAdvice(JoinPoint joinPoint) {
        // 1. 获取方法签名（最常用）
        String methodName = joinPoint.getSignature().getName();
        String declaringType = joinPoint.getSignature().getDeclaringTypeName();
        
        // 2. 获取方法参数
        Object[] args = joinPoint.getArgs();
        String params = Arrays.toString(args);
        
        // 3. 获取目标对象（被代理的实际对象）
        Object target = joinPoint.getTarget();
        String targetClassName = target.getClass().getSimpleName();
        
        // 4. 获取代理对象
        Object aopProxy = joinPoint.getThis();
        
        // 打印连接点信息
        System.out.println("=== 方法执行前 ===");
        System.out.println("方法: " + declaringType + "." + methodName);
        System.out.println("参数: " + params);
        System.out.println("目标类: " + targetClassName);
        System.out.println("参数个数: " + args.length);
    }
}
```

`ProceedingJoinPoint` - 环绕通知专用

`ProceedingJoinPoint` 继承自 `JoinPoint`，**只在 @Around 通知中可用**，增加了控制方法执行的能力。

```
@Aspect
@Component
public class AroundAspect {

    @Around("execution(* com.example.service.*.*(..))")
    public Object aroundAdvice(ProceedingJoinPoint pjp) throws Throwable {
        // 方法执行前
        String methodName = pjp.getSignature().getName();
        System.out.println("开始执行: " + methodName);
        
        long startTime = System.currentTimeMillis();
        
        try {
            // 1. 核心：执行目标方法
            Object result = pjp.proceed(); // 必须调用，否则目标方法不会执行
            
            // 方法成功返回后
            long costTime = System.currentTimeMillis() - startTime;
            System.out.println("执行成功，耗时: " + costTime + "ms");
            
            return result;
            
        } catch (Exception e) {
            // 方法抛出异常时
            long costTime = System.currentTimeMillis() - startTime;
            System.out.println("执行失败，耗时: " + costTime + "ms");
            throw e;
        }
    }
}
```

