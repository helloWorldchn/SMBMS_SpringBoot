# SMBMS 超市订单管理系统

本仓库是 **同一个项目的三次重构**，不是三个互不相关的系统。

业务始终是超市订单管理（SuperMarket Bill Management System）：用户、角色、供应商、账单。三次实现共用同一套库表和同一份演示数据，只是技术栈按学习路径逐步升级：

```
Servlet 原生开发  →  SSM（Spring + SpringMVC + MyBatis）  →  Spring Boot
```

| 目录 | 阶段 | 技术栈 |
| --- | --- | --- |
| [SMBMS_Servlet](SMBMS_Servlet/README.md) | 第一版 | Servlet 2.5 + JSP + JDBC |
| [SMBMS_SSM](SMBMS_SSM/README.md) | 第二版 | Spring 5 + SpringMVC + MyBatis + JSP |
| [SMBMS_SpringBoot](SMBMS_SpringBoot/README.md) | 第三版 | Spring Boot 2.7 + MyBatis + Thymeleaf |

各子目录的 README 只说明该版本的环境、架构和启动方式。对比三个版本时，建议从 Servlet 版看请求如何落到具体 Servlet，再到 SSM 版看 Controller / Service / Mapper 分层，最后看 Spring Boot 版如何用约定配置和内嵌容器收掉 XML 与独立 Tomcat。

## 共用数据库

三个版本的建库脚本原先各自放一份，内容完全相同。现已合并到仓库根目录：

- [`smbms.sql`](smbms.sql)

使用任一版本前，先在 MySQL 中执行该脚本，会创建数据库 `smbms` 并写入示例数据。

默认管理员：

- 用户编码：`admin`
- 密码：`1234567`

各版本默认连接 `localhost:3306/smbms`，账号密码在各自配置文件中（`db.properties` / `database.properties` / `application.properties`），按本机环境修改即可。

## 目录结构

```
SMBMS/
├── README.md                 # 本说明：三次重构总览
├── smbms.sql                 # 三个版本共用的数据库脚本
├── SMBMS_Servlet/            # 第一版：Servlet
├── SMBMS_SSM/                # 第二版：SSM
└── SMBMS_SpringBoot/         # 第三版：Spring Boot
```
