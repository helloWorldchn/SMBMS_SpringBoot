# SMBMS_SSM

超市订单管理系统的 **SSM** 实现，是本仓库三次重构中的第二版。

业务与数据库与另外两个版本相同，详见仓库根目录 [README.md](../README.md)。

## 项目信息

| 项 | 说明 |
| --- | --- |
| 项目名称 | SMBMS 超市订单管理系统（SuperMarket Bill Management System） |
| 开发环境 | JDK 1.8.0_144、Tomcat 9.0.41、Maven 3.6.1、IntelliJ IDEA 2020.1.2、Navicat Premium 12.1.7 |
| 软件架构 | MyBatis 3.5.2 + Spring 5.1.9 + SpringMVC + MySQL 5.7.24 |

相对 Servlet 版，本版本用 SpringMVC 接管请求分发，用 MyBatis 替代手写 JDBC，用 Spring 管理 Bean 与事务。页面仍为 JSP。

## 运行说明

1. 在仓库根目录执行 `smbms.sql`，创建数据库 `smbms`。
2. 按需修改 `src/main/resources/database.properties` 中的数据库账号密码。
3. 使用 Maven 打包为 WAR，部署到 Tomcat 后访问登录页。

默认管理员账号：`admin` / `1234567`。
