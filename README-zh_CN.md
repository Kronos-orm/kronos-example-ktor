# kronos-example-ktor

-------------------------

[English](https://github.com/Kronos-orm/kronos-example-ktor/blob/main/README.md) | 简体中文

这是一个基于`Ktor` + `Kronos ORM` + `JDK 17` + `Gradle` + `Kotlin 2.5.0`的简单用户管理系统。

该网站使用MySQL数据库存储用户信息，并提供添加、删除、修改和查询用户等功能，以及分页查询。

在项目中，Kronos-ORM与Ktor完美集成，前端页面使用Html DSL构建。

如果您想了解更多关于Kronos的信息，请访问[Kronos](https://www.kotlinorm.com/)。

## 引入Gradle依赖

**1. 添加Kronos依赖**

```kts
// build.gradle.kts
repositories {
    mavenLocal()
    mavenCentral()
}

dependencies {
    implementation("com.kotlinorm:kronos-core:0.5.0")
    implementation("com.kotlinorm:kronos-jdbc-wrapper:0.5.0")
}
```

**2. 添加Kronos编译器插件**

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        mavenLocal()
        mavenCentral()
        gradlePluginPortal()
    }
}

// build.gradle.kts
plugins {
    id("com.kotlinorm.kronos-gradle-plugin") version "0.5.0"
}

kotlin {
    compilerOptions {
        freeCompilerArgs.addAll("-Xcollection-literals", "-Xcontext-sensitive-resolution")
    }
}
```

## 配置数据源

项目中使用了Kronos-jdbc-wrapper，您可以按以下方式配置数据源，也可以替换为其他wrapper或自定义wrapper。

```kotlin
import com.kotlinorm.Kronos
import com.kotlinorm.beans.config.Naming
import com.kotlinorm.orm.ddl.schema
import com.kotlinorm.wrappers.KronosJdbcWrapper
import org.apache.commons.dbcp2.BasicDataSource

val pool by lazy {
    KronosJdbcWrapper(BasicDataSource().apply {
        driverClassName = System.getenv("MYSQL_DRIVER") ?: "com.mysql.cj.jdbc.Driver"
        url = System.getenv("MYSQL_JDBC_URL") ?: "jdbc:mysql://localhost:3306/kronos_testing"
        username = System.getenv("MYSQL_USERNAME") ?: "kronos"
        password = System.getenv("MYSQL_PASSWORD") ?: "kronos"
    })
}

fun main(args: Array<String>) {
    io.ktor.server.netty.EngineMain.main(args)
}

fun Application.module() {
    with(Kronos) {
        dataSource = pool
        naming.column = Naming.LINE_HUMP
        naming.table = Naming.LINE_HUMP
    }
    // 应用启动时，从实体类自动同步表结构
    pool.schema.syncTable<User>()
    configureRouting()
}
```

## 项目结构

```
├── src
│   └── main
│       ├── kotlin
│       │   └── kotlinorm.com.example.ktor
│       │       ├── plugins
│       │       │   └── Routing.kt
│       │       ├── pojos
│       │       │   └── User.kt
│       │       └── Application.kt
│       ├──resources
│       │  ├── static
│       │  │   └── styles.css
│       │  ├─── application.yaml
│       │  └─── logback.xml
│       └── test
│           └── kotlin
│               └── kotlinorm.com.example.ktor
│                   └── ApplicationTest.kt
├── build.gradle.kts
├── settings.gradle.kts
└── gradle.properties
```

## 运行项目

运行项目后，访问以下URL：

```
http://localhost:8081
```

## 项目截图

![screen](https://github.com/Kronos-orm/kronos-example-ktor/blob/main/screenshot/user-list.png?raw=true)
![screen](https://github.com/Kronos-orm/kronos-example-ktor/blob/main/screenshot/edit-user.png?raw=true)

## 日志

Kronos 默认输出到控制台。通过统一开关关闭日志；重新开启时保留日志类型、路径和自定义工厂：

```kotlin
Kronos.logging.enabled = false
Kronos.logging.enabled = true
```
