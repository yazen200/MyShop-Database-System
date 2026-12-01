# MyShop E-Commerce Database System 在线商城数据库系统

Relational SQL database backend and Java Web (`MyShop`) e-commerce application with full order, cart, catalog, and user management.

基于关系型 SQL 数据库与 Java Web（`MyShop`）构建的电子商务系统，涵盖订单、购物车、商品目录及用户管理功能。

---

## Project Structure 项目结构

* `MyShop.sql` — Primary SQL script defining the `MyShop` database, tables, constraints, sample data, views, stored procedures, triggers, transactions, scheduled backup event, and user/role privileges.
* `MyShop/myshop.sql` — Core relational schema and foreign-key definitions for `address`, `cart`, `item`, `orders`, `product`, `type`, and `user`.
* `MyShop/fig.sql` — Supplementary SQL script for product sample records and queries.
* `MyShop/src/` — Layered Java backend (`controller`, `service`, `dao`, `entity`, `filter`, `utils`) and database pool configuration (`c3p0-config.xml`).
* `MyShop/web/` — JSP storefront and admin pages (`admin/`), static assets (`css`, `js`, `image`, `yh`), libraries (`WEB-INF/lib/`), and `WEB-INF/web.xml`.
* `MyShop/lib/` — Project JAR dependencies.
* `综合实验报告.pdf.pdf` — Course project report document.

* `MyShop.sql` — 主 SQL 脚本，用于创建 `MyShop` 数据库、数据表、约束、测试数据、视图、存储过程、触发器、事务、定时备份事件及用户/角色权限。
* `MyShop/myshop.sql` — 核心关系表与外键约束定义脚本，涵盖 `address`、`cart`、`item`、`orders`、`product`、`type`、`user`。
* `MyShop/fig.sql` — 补充 SQL 脚本，用于商品示例数据插入与查询。
* `MyShop/src/` — 分层 Java 后端源码（`controller`、`service`、`dao`、`entity`、`filter`、`utils`）及数据库连接池配置（`c3p0-config.xml`）。
* `MyShop/web/` — 前台与后台（`admin/`）JSP 页面、静态资源（`css`、`js`、`image`、`yh`）、依赖库（`WEB-INF/lib/`）及 `WEB-INF/web.xml`。
* `MyShop/lib/` — 项目 JAR 依赖包。
* `综合实验报告.pdf.pdf` — 课程实验报告文档[cite: 4, 5].

---

## Getting Started 快速开始

1. Import and execute `MyShop.sql` (or `MyShop/myshop.sql`) in your SQL/MySQL server to create the tables, constraints, and sample data.
2. Update your database connection settings in `MyShop/src/c3p0-config.xml` to match your local environment.
3. Open `MyShop` in your Java IDE, configure a Servlet/JSP container (such as Apache Tomcat), and run the application.

1. 在 SQL / MySQL 环境中导入并执行 `MyShop.sql`（或 `MyShop/myshop.sql`），以创建表结构、约束与示例数据。
2. 根据本地数据库环境修改 `MyShop/src/c3p0-config.xml` 中的连接配置。
3. 在 Java IDE 中打开 `MyShop` 项目，配置 Servlet/JSP 容器（如 Apache Tomcat）并运行应用[cite: 4, 5].

---

## Notes 注意事项

* Check database names (`MyShop` vs. `shopping`) and sample backup paths/credentials in the SQL scripts before executing them in a new environment.

* 在新环境中执行 SQL 脚本前，请核对数据库名称（`MyShop` 与 `shopping`）以及备份路径和示例凭据[cite: 4, 5].
