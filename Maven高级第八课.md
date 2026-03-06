# Maven高级

## 分模块设计与开发

将一个大项目拆分成若干个子模块，方便项目的管理维护，也方便模块间相互引用、资源共享

**注意：分模块开发需要现针对模块功能进行设计，再进行编码。不会先将工程开发完毕，然后再进行拆分**

## 继承与聚合

继承：继承描述两个工程间的关系，与java中继承相似，**子工程可以继承父工程中的配置信息**，常见于依赖关系的继承

作用：简化依赖配置、统一管理依赖

实现：<parent>....</parent>

### 继承关系实现

1、创建maven模块tlias-parent，该工程为**父工程**，设置**打包方式pom**（默认jar）

2、在**子工程**的pom.xml文件中，配置继承关系

3、在**父工程**中配置各个工程共有的依赖（子工程会自动继承父工程的依赖）

**pom**：父工程或聚合工程，该模块不写代码，**仅进行依赖管理**

```
 父工程配置 (tlias-parent/pom.xml)
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 🔹 继承Spring Boot官方父工程 -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.3</version>
        <relativePath/> <!-- 📍 空标签表示从仓库查找，不从本地查找 -->
    </parent>

    <!-- 🔹 自定义父工程坐标 -->
    <groupId>com.itheima</groupId>
    <artifactId>tlias-parent</artifactId>
    <version>1.0-SNAPSHOT</version>
    
    <!-- 🔴 关键配置：打包方式为pom -->
    <packaging>pom</packaging>

    <!-- 📦 公共依赖管理 -->
    <dependencies>
        <!-- 所有子工程都会自动继承这些依赖 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <!-- 🎯 注意：这里不需要版本号，因为从Spring Boot父工程继承 -->
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope> <!-- 🏷️ 作用域为测试 -->
        </dependency>
    </dependencies>
</project>
```

```
子工程配置 (tlias-pojo/pom.xml)
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- 🔗 继承关系配置 -->
    <parent>
        <groupId>com.itheima</groupId>
        <artifactId>tlias-parent</artifactId>
        <version>1.0-SNAPSHOT</version>
        <!-- 📍 重要：指向父工程的pom.xml文件路径 -->
        <relativePath>../tlias-parent/pom.xml</relativePath>
    </parent>

    <!-- 🏷️ 子工程自己的坐标 -->
    <!-- 📌 注意：groupId可以省略，默认继承父工程的groupId -->
    <groupId>com.itheima</groupId>
    <artifactId>tlias-pojo</artifactId>
    <version>1.0-SNAPSHOT</version>
    <!-- 📌 注意：子工程不需要packaging标签，默认为jar -->

    <!-- 🎒 子工程特有依赖 -->
    <dependencies>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional> <!-- 🏷️ optional=true表示依赖不会传递 -->
        </dependency>
    </dependencies>
</project>
```

<relativePath>...l</relativePath>

- **作用**: 指定父工程pom.xml的相对路径(如果不指定，将从本地仓库\远程仓库查找)
- **查找顺序**: 相对路径 → 本地仓库 → 远程仓库
- **空标签**: `<relativePath/>` 表示跳过相对路径查找

**依赖继承规则**

- ✅ 父工程的`dependencies`会**自动继承**到所有子工程
- ✅ 子工程可以**添加特有依赖**
- ✅ 子工程可以**覆盖父工程依赖版本**
- ❌ 子工程不能删除父工程的依赖
- ✅ 在子工程中，配置继承关系之后，坐标中的groupId是可以省略的，因为会自动继承父工程
- ✅ 若父子工程都配置同一个依赖的不同版本，以子工程的为准

### 版本锁定

* 在maven中，可以在**父工程**的pom文件中通过<dependencyManagement>来统一管理依赖版本

```
定义自定义属性
<properties>
    <!-- 🎯 基础属性定义 -->
    <java.version>17</java.version>
    <maven.compiler.source>${java.version}</maven.compiler.source>
    <maven.compiler.target>${java.version}</maven.compiler.target>
    
    <!-- 📦 项目相关属性 -->
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    
    <!-- 🗂️ 依赖版本属性 -->
    <lombok.version>1.18.28</lombok.version>
    <mybatis.version>2.3.1</mybatis.version>
    <jwt.version>0.11.5</jwt.version>
    
    <!-- 🔧 构建相关属性 -->
    <maven-surefire-plugin.version>3.0.0-M9</maven-surefire-plugin.version>
</properties>
```

```
 属性引用语法
 <!-- 📌 引用语法: ${属性名} -->
<version>${lombok.version}</version>
<source>${java.version}</source>
<target>${java.version}</target>
```

<dependencyManagement>与<dependencies>区别

<dependencies>是**直接依赖**，在父工程配置了依赖，子工程会直接继承下来

<dependencyManagement>是**统一管理依赖版本**，不会直接依赖，还需要在子工程中引入所需依赖（无需指定版本）

## 聚合

**聚合：**

将多个模块组织成一个整体，同时进行项目的构建

**聚合工程：**

一个不具有业务功能的”空“工程（有且仅有一个pom文件）

**作用：**

快速构建项目（无需根据依赖关系手动构建，直接在聚合工程上构建即可）

**实现：**

maven中通过<modules>设置当前**聚合工程**所包含的子模块名称

![76453402491](Maven高级第八课.assets/1764534024916.png)

注意：聚合工程中所包含的模块，在构建时，会自动根据模块间的依赖关系设置构建顺序，与聚合工程的配置书写位置无关

### **聚合 vs 继承**

| 特性     | 聚合工程         | 继承关系           |
| -------- | ---------------- | ------------------ |
| **目的** | 统一构建多个模块 | 统一管理依赖和配置 |
| **配置** | `<modules>`      | `<parent>`         |
| **打包** | `pom`            | 任意               |
| **关系** | 物理组织         | 逻辑关系           |

```
<!-- 🎯 聚合工程：将多个模块组织在一起统一构建 -->
<packaging>pom</packaging>
<modules>
    <module>模块1</module>
    <module>模块2</module>
    <module>模块3</module>
</modules>
```

## 聚合

私服是**一种特殊的远程仓库**，它**是架设在局域网**的仓库服务，用来**代理**位于**外部的中央仓库**，用于解决团队内部的资源共享与资源同步问题

**私服依赖查找顺序：**

- 本地仓库
- 私服
- 中央仓库

注意：私服在企业项目开发中，一个项目/公司，只需要一台（无需自己搭建，会使用即可）

---

私服的三种仓库：

**rellease**

**snapshot**

**central**

项目版本：

RELEASE（发行版本）：功能趋于稳定、当前停止更新，存储在私服中的RELEASE仓库

SNAPSHOT(快照版本) ：功能不稳定、尚处于开发中版本，存储在私服的SNAPSHOT仓库

![76453558432](Maven高级第八课.assets/1764535584323.png)

1、设置私服的访问用户名/密码

```
settings.xml中的servers中配置

<!-- 🏢 Maven 发布服务器配置 -->
<server>
    <!-- 🆔 服务器ID - 必须与distributionManagement中的repository id对应 -->
    <id>maven-releases</id>
    
    <!-- 👤 认证用户名 -->
    <username>admin</username>
    
    <!-- 🔑 认证密码 -->
    <password>admin</password>
</server>

<!-- 🏢 Maven 快照服务器配置 -->
<server>
    <!-- 🆔 服务器ID - 用于快照版本部署 -->
    <id>maven-snapshots</id>
    
    <!-- 👤 认证用户名 -->
    <username>admin</username>
    
    <!-- 🔑 认证密码 -->
    <password>admin</password>
</server>
```

2、IDEA的maven的工程的pom文件中配置上传地址

```
<!-- 🎯 Maven 分发管理配置 -->
<distributionManagement>
    <!-- 🏷️ 正式版本发布仓库配置 -->
    <repository>
        <!-- 🆔 仓库ID - 必须与settings.xml中server配置的id对应 -->
        <id>maven-releases</id>
        
        <!-- 🌐 发布仓库URL地址 -->
        <url>http://192.168.150.101:8081/repository/maven-releases</url>
    </repository>
    
    <!-- 🏷️ 快照版本发布仓库配置 -->
    <snapshotRepository>
        <!-- 🆔 快照仓库ID - 必须与settings.xml中server配置的id对应 -->
        <id>maven-snapshots</id>
        
        <!-- 🌐 快照仓库URL地址 -->
        <url>http://192.168.150.101:8081/repository/maven-snapshots</url>
    </snapshotRepository>
</distributionManagement>
------------------------------------------------------------------------
 distributionManagement 作用
目的: 配置项目构件的分发位置

触发时机: 执行 mvn deploy 命令时

核心功能: 定义正式版本和快照版本的部署目标
```

3、设置私服依赖下载的仓库组地址（settings.xml中的mirrors、profiles中配置）

```
<!-- 🎯 Maven 镜像配置 -->
<mirror>
    <!-- 🆔 镜像唯一标识符 -->
    <id>maven-public</id>
    
    <!-- 🎯 镜像覆盖的仓库范围 -->
    <mirrorOf>*</mirrorOf>
    
    <!-- 🌐 镜像仓库的URL地址 -->
    <url>http://192.168.150.101:8081/repository/maven-public</url>
</mirror>
---------------------------------------------------------------------------

 mirror 元素作用
目的: 为Maven仓库配置镜像，加速依赖下载

工作原理: 将所有仓库请求重定向到镜像仓库

使用场景: 公司内部搭建私有仓库，统一管理依赖

🔹 id 属性
-------------------------------------------------------------
<!-- 🎯 Maven Profile 配置 -->
<profile>
    <!-- 🆔 Profile唯一标识 -->
    <id>allow-snapshots</id>
    
    <!-- ⚡ 激活条件配置 -->
    <activation>
        <!-- ✅ 默认激活 -->
        <activeByDefault>true</activeByDefault>
    </activation>
    
    <!-- 📦 仓库配置 -->
    <repositories>
        <repository>
            <!-- 🆔 仓库ID -->
            <id>maven-public</id>
            
            <!-- 🌐 仓库URL -->
            <url>http://192.168.150.101:8081/repository/maven-public</url>
            
            <!-- ✅ 启用正式版本 -->
            <releases>
                <enabled>true</enabled>
            </releases>
            
            <!-- ✅ 启用快照版本 -->
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
</profile>
```

---

### 私服快速入门

配置流程（4步）

```
步骤一：配置镜像（settings.xml）
<mirror>
    <id>nexus</id>
    <mirrorOf>*</mirrorOf>
    <url>http://localhost:8081/repository/maven-public/</url>
</mirror>
作用：所有依赖请求都转到私服

步骤2：配置认证（settings.xml）
<server>
    <id>nexus-releases</id>
    <username>admin</username>
    <password>admin123</password>
</server>
<server>
    <id>nexus-snapshots</id>
    <username>admin</username>
    <password>admin123</password>
</server>
作用：部署时身份验证

步骤3：配置分发（pom.xml）
<distributionManagement>
    <repository>
        <id>nexus-releases</id>
        <url>http://localhost:8081/repository/maven-releases/</url>
    </repository>
    <snapshotRepository>
        <id>nexus-snapshots</id>
        <url>http://localhost:8081/repository/maven-snapshots/</url>
    </snapshotRepository>
</distributionManagement>
作用：定义部署位置

步骤4：执行部署
# 部署到私服
mvn clean deploy

# 正式版本 → releases仓库
# 快照版本 → snapshots仓库
```

总结：**配置镜像用私服，配置认证能部署，版本区分快照和正式**