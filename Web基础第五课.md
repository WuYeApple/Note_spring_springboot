# Web基础

## HTTP协议

概念：**超文本传输协议**，规定**浏览器和服务器**之间传输的规则

特点：

- **基于TCP协议：面向连接，安全**
- 基于请求-响应模型：一次请求对应一次响应
- HTTP协议是无状态的协议：对于事务处理无记忆
- 每次请求-响应都是独立                      

缺点：多次请求间不能共享数据

优点：速度快



![76422896944](Web基础第五课.assets/1764228969449.png)

### HTTP协议-请求协议

#### 请求数据格式

![76422930031](Web基础第五课.assets/1764229300312.png)

![76422931939](Web基础第五课.assets/1764229319394.png)

HTTP协议中请求数据三部分：

- 请求行（红色）：请求数据第一行（请求方式、资源路径、协议）
- 请求头（黄色）：第二行开始，格式key: value
- 请求体（绿色） ：POST请求，存放请求参数

![76423042869](Web基础第五课.assets/1764230428692.png)

#### 请求数据获取

Web服务器对HTTP协议的请求数据进行解析封装，调用Controller方法的时候传递给了该方法

```
@RequestMapping("/request")
public String request(HttpServletRequest request) {
    
    // 1. 获取请求参数 name, age
    // getParameter() 方法用于获取单个请求参数的值
    // 如果参数不存在则返回 null
    // 例如：URL为 /request?name=Tom&age=20
    String name = request.getParameter("name"); // 返回 "Tom"
    String age = request.getParameter("age");   // 返回 "20"
    
    

    // 2. 获取请求路径 URI 和 URL
    // getRequestURI()：返回上下文路径之后的URI部分（不包含协议、域名、端口）
    // getRequestURL()：返回完整的URL（包含协议、域名、端口、URI），返回StringBuffer类型
    String uri = request.getRequestURI();       // 返回 "/request"
    String url = request.getRequestURL().toString(); // 返回 "http://localhost:8080/request"
    
    

    // 3. 获取请求头 User-Agent
    // getHeader() 方法用于获取指定请求头的值
    // User-Agent 头包含客户端浏览器和操作系统的信息
    String userAgent = request.getHeader("User-Agent"); 
    // 返回示例："Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
    
    

    // 4. 获取请求方式
    // getMethod() 返回HTTP请求方法：GET、POST、PUT、DELETE等
    String method = request.getMethod(); // 返回 "GET"
    
    

    // 5. 获取请求的查询字符串
    // getQueryString() 返回URL中?后面的查询字符串部分
    // 例如：URL为 /request?name=Tom&age=10
    String queryString = request.getQueryString(); // 返回 "name=Tom&age=10"
    
    return "request success";
}
--------------------------------------------------------------------------------
HttpServletRequest对象里面封装了所有的请求信息

```

### HTTP协议-响应协议

响应行：响应数据第一行（协议、状态码、描述）

响应头：第二行，格式：key：value

响应体：存放响应数据

![76423140522](Web基础第五课.assets/1764231405229.png)

#### 响应状态码

![76423145418](Web基础第五课.assets/1764231454188.png)

#### 响应头

![76423156949](Web基础第五课.assets/1764231569491.png)

-------------------------------------------------------------------------------------

```
使用 HttpServletResponse
@RequestMapping("/response")
public void response(HttpServletResponse response) throws IOException {
    
    // 1. 设置响应状态码
    // setStatus() 方法用于设置HTTP响应状态码
    // 401 表示未授权 (Unauthorized)
    response.setStatus(401);
    
    // 2. 设置响应头
    // setHeader() 方法用于设置响应头的键值对
    // 这里设置了一个自定义响应头 "itheima: itheima"
    response.setHeader("itheima", "itheima");
    
    // 3. 设置响应体
    // getWriter() 获取字符输出流，write() 方法写入响应内容
    // 这里返回一个HTML格式的响应体
    response.getWriter().write("<h1>Hello Response</h1>");
}
----------------------------------------------------------------------------------
使用 ResponseEntity（推荐）
@RequestMapping("/response")
public ResponseEntity<String> response() {
    
    // ResponseEntity 提供了更优雅的构建响应方式
    // 使用链式调用构建完整的响应信息
    return ResponseEntity.status(401)        // 1. 设置响应状态码
           .header("group", "ittcast")       // 2. 设置响应头
           .body("<h1>Hello Response</h1>"); // 3. 设置响应体
}
```

| 特性           | HttpServletResponse | ResponseEntity         |
| -------------- | ------------------- | ---------------------- |
| **代码简洁性** | 较繁琐              | 链式调用，更简洁       |
| **类型安全**   | 较弱                | 强类型，状态码使用枚举 |
| **功能性**     | 功能全面            | 功能足够，更现代化     |
| **推荐程度**   | 传统方式            | **推荐使用**           |

## 分层解耦

### 三层架构

Controller（业务层）:接收请求、响应数据

Service（业务逻辑层）: 逻辑处理

Dao（数据访问层）：数据访问，包括数据增删改查

### 分层解耦

内聚：软件中各个功能模块内部的功能联系	

**控制反转（IOC）**：对象的创建控制权由程序自身转移到外部（容器），这种思想称为控制反转

**依赖注入（DI）**: 容器为应用程序提供运行时，所依赖的资源，称为依赖注入

**Bean对象**：IOC容器中创建、管理的对象，称之为Bean

实现分层解耦的思路：

- 将项目中的类交给IOC容器管理
- 应用程序运行时需要的对象，直接依赖容器为其提供（DI，依赖注入）

![76431521112](Web基础第五课.assets/1764315211120.png)

IOC详解：

- 前面声明bean的四大注解，要想生效，还需要被组件注解@ComponentScan扫描
- 该注解虽然没有显示配置，但实际包含在了启动类声明注解**@springBootApplication**中，**默认扫描的范围是启动类所在包及其子包**

DI详解：

```
第一种注入（官方推荐）：属性注入
@RestController
public class UserController {
    @Autowired
    private UserService userService;
    //......
}

优点：代码简洁、方便快速开发
-----------------------------------------------------
第二种注入：构造函数注入
@RestController
public class UserController {
    private final UserService userService;
    
    @Autowired
    public UserController(UserService userService) {
        this.userService = userService;
    }
}
-----------------------------------------------------------
第三种注入：Setter 注入
@RestController
public class UserController {
    private UserService userService;
    
    @Autowired
    public void setUserService(UserService userService) {
        this.userService = userService;
    }
}
```

