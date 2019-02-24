# Spring Boot 第一篇 hello world
## 1.1 新建项目 
构建一个maven项目，配置pom

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.yh.ssc</groupId>
    <artifactId>spring-boot-demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.1.3.RELEASE</version>
    </parent>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.jayway.jsonpath</groupId>
            <artifactId>json-path</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <properties>
        <java.version>1.8</java.version>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

## 1.2 添加项目配置
添加Application类

```
package com.yh.ssc.springbootdemo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Create by yuanhaohy on 2019/2/22.
 */
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }

}
```

## 1.3 运行项目

方式一

```
mvn clean package 
java -jar ./target/spring-boot-demo-1.0-SNAPSHOT.jar 

```

方式二

```
mvn spring-boot:run
```

在前面的pom里面我们配置了spring-boot-maven-plugin。

spring-boot-maven-plugin会将原来maven package打好的包再次打包为可执行的jar/war，同时保留mvn package生成的jar/war为.origin。

spring-boot-maven-plugin还提供了以下几个命令：spring-boot:run，spring-boot:start，spring-boot:stop，spring-boot:build-info，

spring-boot:repackage

## 添加controller

```
package com.yh.ssc.springbootdemo.controller;

import com.yh.ssc.springbootdemo.vo.Greeting;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

/**
 * Create by yuanhaohy on 2019/2/22.
 */
@RestController
public class HelloWorldController {

    @RequestMapping("/greeting")
    public Greeting greeting(@RequestParam(value="name", defaultValue="World") String name) {
        return new Greeting(name);
    }
}
```
## 1.4 运行项目

输入地址：http://localhost:8080/greeting

返回

```
{
  "content": "World"
}
```
## 2 项目地址
demo地址：[demo地址](https://github.com/yuanhaohy/spring-boot-demo.git)，切到分支 mark/1.1/package2jar（git co mark/1.1/package2jar）

## 3 扩展阅读
### 3.1 SpringBootApplication注解
官方文档：[SpringBootApplication](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-using-springbootapplication-annotation.html) 

SpringBootApplication注解相当于三个注解的集合：@EnableAutoConfiguration，@ComponentScan，@Configuration

三个注解分别的含义：

@EnableAutoConfiguration：开启默认配置，如果要单独排除某一项自动配置@EnableAutoConfiguration(exclude = DataSourceAutoConfiguration.class)，详细介绍官方文档：[EnableAutoConfiguration](https://docs.spring.io/spring-boot/docs/current/reference/html/using-boot-auto-configuration.html)

@ComonentScan:配置spring扫描的包路径

@Configuration：表示一个类是配置类

### 3.2 如何打包为war包

在pom添加配置 : 

```
<packaging>war</packaging>
```

排除内嵌的容器。（前面打包生成的jar包内包含了内嵌的容器，为了生成的war被外部容器使用，需要把内嵌容器从war包中排除）。

```
 <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
 </dependency>
```

完整的pom如下：
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.yh.ssc</groupId>
    <artifactId>spring-boot-demo</artifactId>
    <version>1.0-SNAPSHOT</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.1.3.RELEASE</version>
    </parent>

    <packaging>war</packaging>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.jayway.jsonpath</groupId>
            <artifactId>json-path</artifactId>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
            <scope>provided</scope>
        </dependency>

    </dependencies>

    <properties>
        <java.version>1.8</java.version>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>

```
### 3.3 推荐的项目结构
推荐启动类（上面这个项目的Application.class）放在根目录下。@SpringBootApplication注解通常会标记在启动类上，@ComponentScan默认会扫描该类所在目录下的类。



