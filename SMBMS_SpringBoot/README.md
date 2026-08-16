# SMBMS_SpringBoot

超市订单管理系统的 **Spring Boot** 实现，是本仓库三次重构中的第三版。

业务与数据库与另外两个版本相同，详见仓库根目录 [README.md](../README.md)。

## 项目信息

| 项 | 说明 |
| --- | --- |
| 项目名称 | SMBMS 超市订单管理系统（SuperMarket Bill Management System） |
| 开发环境 | JDK 1.8.0_144、IntelliJ IDEA 2020.1.2、Navicat Premium 12.1.7 |
| 软件架构 | MyBatis 3.5.2 + Spring Boot 2.7.6 + SpringMVC + Thymeleaf + MySQL 5.7.24 |

相对 SSM 版，本版本用 Spring Boot 简化配置与启动，页面由 JSP 改为 Thymeleaf，内嵌 Tomcat，无需再单独部署 WAR。

## 运行说明

1. 在仓库根目录执行 `smbms.sql`，创建数据库 `smbms`。
2. 按需修改 `src/main/resources/application.properties` 中的数据库账号密码。
3. 运行启动类，或执行 `mvn spring-boot:run`。
4. 浏览器访问：`http://localhost:8080/smbms`

默认管理员账号：`admin` / `1234567`。
