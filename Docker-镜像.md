<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Online‑Shop 在线购物系统</h1>
<h2>产品安装与部署手册（Windows 版）</h2>
<p>版本：1.0 适用项目：online‑shop（Vue 3 前端 + Spring Boot 后端 + MySQL 8） 适用平台：Windows 10 / 11</p>
<h1>1 产品概述</h1>
<p>Online‑Shop 是一个面向买卖双方的在线购物系统，由三个核心组件构成：</p>
<ul style="list-style-type: disc;">
<li>浏览器端 Vue 3 单页前端（买家查询、卖家登录发布商品、处理意向单）</li>
<li>Spring Boot 3 REST API 后端（商品、卖家、意向单业务逻辑与数据访问）</li>
<li>MySQL 8 数据库（seller、product、intent 三张核心业务表）</li>
</ul>
<p>Nginx 同时承担前端静态文件服务和 <code>/api/</code> 请求的反向代理，将浏览器请求转发到 Spring Boot 后端，从而避免跨域并对外只暴露一个端口。系统采用 Docker Compose 进行容器化编排，db、backend、frontend 三个服务在同一 Docker 网络内通信，数据库和后端端口不直接发布到宿主机。</p>
<h1>2 运行环境要求</h1>
<h2>2.1 操作系统与平台</h2>

项目 | 要求 / 说明
-- | --
操作系统 | Windows 10（64 位）或 Windows 11（64 位）
容器平台 | Docker Desktop for Windows，版本 ≥ 4.35（内置 Docker Engine v27+）
后端支持 | Docker Desktop 需启用 WSL 2 后端（推荐）或 Hyper‑V 后端
编排工具 | Docker Compose v2（随 Docker Desktop 自带，无需单独安装）
CPU / 内存 | 学习演示：≥ 2 核、4 GB RAM；生产环境按并发量和数据量扩容
磁盘 | ≥ 10 GB 可用空间（Docker 镜像 + MySQL 数据卷 + 构建缓存）
网络 | 部署主机需可访问 Docker Hub 或配置可用的镜像代理；首次构建需能下载 Maven/npm 依赖


<p>此外，执行 <code>docker compose build</code> 后本地 Docker 镜像库将生成：</p>
<ul style="list-style-type: disc;">
<li><code>online‑shop‑backend</code>（Spring Boot Jar 运行时镜像，基于 eclipse‑temurin:21‑jre‑jammy）</li>
<li><code>online‑shop‑frontend</code>（Nginx + 打包后的前端 dist 目录，基于 nginx:stable‑alpine）</li>
<li><code>online‑shop‑db</code>（MySQL 8.0.44，由官方 mysql:8.0.44 实例化并挂载初始化 SQL）</li>
</ul>
<h1>附录 A 部署目录结构</h1>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>online-shop/
├── docker-compose.yml                  # Compose 服务编排
├── deploy.ps1                          # Windows PowerShell 部署脚本
├── .env.example                        # 环境变量模板（复制后改为 .env）
├── .gitignore
├── DEPLOYMENT.md                       # Markdown 版部署手册
├── deployment/
│   └── mysql/
│       └── 01-online_shop.sql          # 数据库初始化脚本
├── online-shop-copy/
│   ├── Dockerfile                      # 后端多阶段构建
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   └── src/main/resources/application.yml
└── mall-front - 副本/
    ├── Dockerfile                      # 前端多阶段构建
    ├── nginx.conf                      # 前端 Nginx 配置
    ├── package.json
    ├── vite.config.js
    └── src/
</code></pre>
<h1>附录 B 关键文件原文</h1>
<h2>B.1 docker‑compose.yml</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>services:
  db:
    image: mysql:8.0.44
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: online_shop
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}
      MYSQL_USER: ${MYSQL_USER:-online_shop_app}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
      TZ: Asia/Shanghai
    volumes:
      - mysql_data:/var/lib/mysql
      - ./deployment/mysql/01-online_shop.sql:/docker-entrypoint-initdb.d/01-online_shop.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p\"$${MYSQL_ROOT_PASSWORD}\" --silent"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s

  backend:
    build:
      context: ./online-shop-copy
      dockerfile: Dockerfile
    restart: unless-stopped
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/online_shop?useUnicode=true&amp;characterEncoding=utf8&amp;serverTimezone=Asia/Shanghai
      SPRING_DATASOURCE_USERNAME: ${MYSQL_USER:-online_shop_app}
      SPRING_DATASOURCE_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
      SERVER_PORT: 8080
    depends_on:
      db:
        condition: service_healthy

  frontend:
    build:
      context: ./mall-front - 副本
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "${FRONTEND_PORT:-8088}:80"
    depends_on:
      - backend

volumes:
  mysql_data:
</code></pre>
<h2>B.2 deploy.ps1</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>[CmdletBinding()]
param(
    [ValidateSet('up', 'down', 'logs', 'ps')]
    [string]$Action = 'up'
)

$ErrorActionPreference = 'Stop'
Set-Location $PSScriptRoot

if (-not (Get-Command docker -ErrorAction SilentlyContinue)) {
    throw 'Docker CLI was not found. Install and start Docker Desktop or Docker Engine first.'
}

docker compose version | Out-Null
if ($LASTEXITCODE -ne 0) {
    throw 'Docker Compose v2 is required.'
}

if (-not (Test-Path '.env')) {
    Copy-Item '.env.example' '.env'
    throw 'Created .env from .env.example. Set strong passwords in .env, then run this script again.'
}

switch ($Action) {
    'up'   { docker compose up -d --build }
    'down' { docker compose down }
    'logs' { docker compose logs -f --tail=100 }
    'ps'   { docker compose ps }
}

if ($LASTEXITCODE -ne 0) {
    throw "Docker Compose action '$Action' failed with exit code $LASTEXITCODE."
}
</code></pre>
<h2>B.3 .env.example</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code># Copy to .env and replace both values before deployment.
MYSQL_ROOT_PASSWORD=replace-with-a-long-random-root-password
MYSQL_USER=online_shop_app
MYSQL_PASSWORD=replace-with-a-different-long-random-password
FRONTEND_PORT=8088
</code></pre>
<h2>B.4 后端 Dockerfile</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /workspace
COPY pom.xml .
COPY src ./src
RUN mvn -B -DskipTests package

FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
RUN groupadd --system app &amp;&amp; useradd --system --gid app app
COPY --from=build /workspace/target/online-shop-*.jar /app/app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "/app/app.jar"]
</code></pre>
<h2>B.5 前端 Dockerfile</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>FROM node:22-alpine AS build
WORKDIR /workspace
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:stable-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /workspace/dist /usr/share/nginx/html
EXPOSE 80
</code></pre>
<h2>B.6 前端 nginx.conf</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    location /api/ {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
</code></pre>
<h2>B.7 数据库初始化 SQL</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;

DROP TABLE IF EXISTS `intent`;
DROP TABLE IF EXISTS `product`;
DROP TABLE IF EXISTS `seller`;

CREATE TABLE `seller` (
  `username` varchar(64) NOT NULL COMMENT '唯一卖家账号',
  `password_hash` varchar(255) NOT NULL COMMENT 'bcrypt加密密码',
  PRIMARY KEY (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE `product` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL COMMENT '商品名称',
  `description` text NULL COMMENT '描述',
  `image_url` varchar(512) NULL DEFAULT NULL COMMENT '图片路径',
  `price` decimal(10,2) NOT NULL COMMENT '价格&gt;0，两位小数',
  `status` varchar(20) NOT NULL COMMENT 'ONLINE / FROZEN / OFFLINE',
  `published_at` datetime NOT NULL,
  `closed_at` datetime NULL DEFAULT NULL,
  `seller_id` varchar(64) NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `seller_id` (`seller_id`),
  CONSTRAINT `product_ibfk_1` FOREIGN KEY (`seller_id`) REFERENCES `seller` (`username`) ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE `intent` (
  `id` int NOT NULL AUTO_INCREMENT,
  `buyer_name` varchar(128) NOT NULL,
  `phone` varchar(64) NOT NULL,
  `token` varchar(64) NOT NULL COMMENT '口令码',
  `status` varchar(20) NOT NULL COMMENT 'QUEUED,TRADING,SUCCESS,CANCELLED,FAILED',
  `created_at` datetime NOT NULL COMMENT '排队排序基准；重新排队刷新此字段',
  `updated_at` datetime NOT NULL,
  `product_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `token` (`token`),
  INDEX `product_id` (`product_id`),
  CONSTRAINT `intent_ibfk_1` FOREIGN KEY (`product_id`) REFERENCES `product` (`id`) ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

INSERT INTO `seller` (`username`, `password_hash`) VALUES ('seller01', '$2a$10$N.zmdr9k7uOCQb376NoUnuTJ8iAt6Z5EHsM8lE9lBOsl7iKTVKIUi');

SET FOREIGN_KEY_CHECKS = 1;
</code></pre>
<h2>B.8 后端 application.yml</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>server:
  port: 8080

spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/online_shop?useUnicode=true&amp;characterEncoding=utf8&amp;serverTimezone=Asia/Shanghai
    username: root
    password: 050623
  servlet:
    multipart:
      max-file-size: 5MB
      max-request-size: 10MB

mybatis-plus:
  mapper-locations: classpath:mapper/**/*.xml
# ==========新增这一行！扫描枚举包==========
  type-enums-package: com.shop.online_shop.enums
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl

logging:
  level:
    com.shop: DEBUG
</code></pre>
<h2>B.9 后端 pom.xml</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>&lt;?xml version="1.0" encoding="UTF-8"?&gt;
&lt;project xmlns="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0)" xmlns:xsi="[http://www.w3.org/2001/XMLSchema-instance](http://www.w3.org/2001/XMLSchema-instance)"
xsi:schemaLocation="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0) [https://maven.apache.org/xsd/maven-4.0.0.xsd](https://maven.apache.org/xsd/maven-4.0.0.xsd)"&gt;
&lt;modelVersion&gt;4.0.0&lt;/modelVersion&gt;
&lt;parent&gt;
&lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
&lt;artifactId&gt;spring-boot-starter-parent&lt;/artifactId&gt;
&lt;version&gt;3.2.8&lt;/version&gt;
&lt;relativePath /&gt;
&lt;/parent&gt;
&lt;groupId&gt;com.shop&lt;/groupId&gt;
&lt;artifactId&gt;online-shop&lt;/artifactId&gt;
&lt;version&gt;0.0.1-SNAPSHOT&lt;/version&gt;
&lt;name&gt;online-shop&lt;/name&gt;

&lt;properties&gt;
&lt;java.version&gt;21&lt;/java.version&gt;
&lt;maven.compiler.release&gt;21&lt;/maven.compiler.release&gt;
&lt;mockito.version&gt;5.14.2&lt;/mockito.version&gt;
&lt;bytebuddy.version&gt;1.15.11&lt;/bytebuddy.version&gt;
&lt;/properties&gt;

&lt;repositories&gt;
&lt;repository&gt;
&lt;id&gt;aliyun-central&lt;/id&gt;
&lt;url&gt;[https://maven.aliyun.com/repository/public&lt;/url&gt;](https://maven.aliyun.com/repository/public&lt;/url&gt;)
&lt;/repository&gt;
&lt;/repositories&gt;
&lt;pluginRepositories&gt;
&lt;pluginRepository&gt;
&lt;id&gt;aliyun-plugin&lt;/id&gt;
&lt;url&gt;[https://maven.aliyun.com/repository/public&lt;/url&gt;](https://maven.aliyun.com/repository/public&lt;/url&gt;)
&lt;/pluginRepository&gt;
&lt;/pluginRepositories&gt;

&lt;dependencies&gt;
&lt;!-- SpringBoot3 web核心 --&gt;
&lt;dependency&gt;
&lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
&lt;artifactId&gt;spring-boot-starter-web&lt;/artifactId&gt;
&lt;/dependency&gt;

&lt;!-- 参数校验 @NotBlank @DecimalMin --&gt;
&lt;dependency&gt;
&lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
&lt;artifactId&gt;spring-boot-starter-validation&lt;/artifactId&gt;
&lt;/dependency&gt;

&lt;!-- MyBatis‑Plus Boot3版本 3.5.7 --&gt;
&lt;dependency&gt;
&lt;groupId&gt;com.baomidou&lt;/groupId&gt;
&lt;artifactId&gt;mybatis-plus-spring-boot3-starter&lt;/artifactId&gt;
&lt;version&gt;3.5.8&lt;/version&gt;
&lt;/dependency&gt;

&lt;!-- MySQL驱动 --&gt;
&lt;dependency&gt;
&lt;groupId&gt;com.mysql&lt;/groupId&gt;
&lt;artifactId&gt;mysql-connector-j&lt;/artifactId&gt;
&lt;scope&gt;runtime&lt;/scope&gt;
&lt;/dependency&gt;

&lt;!-- BCrypt密码加密 --&gt;
&lt;dependency&gt;
&lt;groupId&gt;org.springframework.security&lt;/groupId&gt;
&lt;artifactId&gt;spring-security-crypto&lt;/artifactId&gt;
&lt;/dependency&gt;

&lt;!-- 随机字符串工具 --&gt;
&lt;dependency&gt;
&lt;groupId&gt;org.apache.commons&lt;/groupId&gt;
&lt;artifactId&gt;commons-lang3&lt;/artifactId&gt;
&lt;/dependency&gt;

&lt;dependency&gt;
&lt;groupId&gt;org.projectlombok&lt;/groupId&gt;
&lt;artifactId&gt;lombok&lt;/artifactId&gt;
&lt;version&gt;1.18.44&lt;/version&gt;
&lt;optional&gt;true&lt;/optional&gt;
&lt;/dependency&gt;

&lt;!-- SpringBoot官方测试包 --&gt;
&lt;dependency&gt;
&lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
&lt;artifactId&gt;spring-boot-starter-test&lt;/artifactId&gt;
&lt;scope&gt;test&lt;/scope&gt;
&lt;exclusions&gt;
&lt;exclusion&gt;
&lt;groupId&gt;net.bytebuddy&lt;/groupId&gt;
&lt;artifactId&gt;byte-buddy&lt;/artifactId&gt;
&lt;/exclusion&gt;
&lt;exclusion&gt;
&lt;groupId&gt;net.bytebuddy&lt;/groupId&gt;
&lt;artifactId&gt;byte-buddy-agent&lt;/artifactId&gt;
&lt;/exclusion&gt;
&lt;/exclusions&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
&lt;groupId&gt;net.bytebuddy&lt;/groupId&gt;
&lt;artifactId&gt;byte-buddy&lt;/artifactId&gt;
&lt;version&gt;${bytebuddy.version}&lt;/version&gt;
&lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
&lt;groupId&gt;net.bytebuddy&lt;/groupId&gt;
&lt;artifactId&gt;byte-buddy-agent&lt;/artifactId&gt;
&lt;version&gt;${bytebuddy.version}&lt;/version&gt;
&lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;
&lt;!-- H2内存数据库，用于集成测试 --&gt;
&lt;dependency&gt;
&lt;groupId&gt;com.h2database&lt;/groupId&gt;
&lt;artifactId&gt;h2&lt;/artifactId&gt;
&lt;scope&gt;test&lt;/scope&gt;
&lt;/dependency&gt;
&lt;/dependencies&gt;

&lt;build&gt;
&lt;plugins&gt;
&lt;plugin&gt;
&lt;groupId&gt;org.apache.maven.plugins&lt;/groupId&gt;
&lt;artifactId&gt;maven-compiler-plugin&lt;/artifactId&gt;
&lt;version&gt;3.13.0&lt;/version&gt;
&lt;configuration&gt;
&lt;annotationProcessorPaths&gt;
&lt;path&gt;
&lt;groupId&gt;org.projectlombok&lt;/groupId&gt;
&lt;artifactId&gt;lombok&lt;/artifactId&gt;
&lt;version&gt;1.18.44&lt;/version&gt;
&lt;/path&gt;
&lt;/annotationProcessorPaths&gt;
&lt;/configuration&gt;
&lt;/plugin&gt;
&lt;plugin&gt;
&lt;groupId&gt;org.springframework.boot&lt;/groupId&gt;
&lt;artifactId&gt;spring-boot-maven-plugin&lt;/artifactId&gt;
&lt;configuration&gt;
&lt;excludes&gt;
&lt;exclude&gt;
&lt;groupId&gt;org.projectlombok&lt;/groupId&gt;
&lt;artifactId&gt;lombok&lt;/artifactId&gt;
&lt;/exclude&gt;
&lt;/excludes&gt;
&lt;/configuration&gt;
&lt;/plugin&gt;
&lt;/plugins&gt;
&lt;/build&gt;
&lt;/project&gt;
</code></pre>
<h2>B.10 前端 package.json</h2>
<pre style="white-space: pre; font-family: Consolas, Monaco, &quot;Courier New&quot;, monospace;"><code>{
  "name": "mall-front",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "axios": "^1.20.0",
    "element-plus": "^2.14.7",
    "vue": "^3.5.42",
    "vue-router": "^4.6.4"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^6.0.8",
    "vite": "^8.3.0"
  }
}
</code></pre>
<blockquote>
<p>将全部文本复制，保存为 <code>安装与部署手册-Windows版.md</code> 即可直接使用。需要我帮你压缩成考试简答题版本也可以告诉我。</p>
</blockquote>
</body></html><!--EndFragment-->
</body>
</html># Online‑Shop 在线购物系统

## 产品安装与部署手册（Windows 版）

版本：1.0 适用项目：online‑shop（Vue 3 前端 + Spring Boot 后端 + MySQL 8） 适用平台：Windows 10 / 11

# 1 产品概述

Online‑Shop 是一个面向买卖双方的在线购物系统，由三个核心组件构成：

- 浏览器端 Vue 3 单页前端（买家查询、卖家登录发布商品、处理意向单）
- Spring Boot 3 REST API 后端（商品、卖家、意向单业务逻辑与数据访问）
- MySQL 8 数据库（seller、product、intent 三张核心业务表）

Nginx 同时承担前端静态文件服务和 `/api/` 请求的反向代理，将浏览器请求转发到 Spring Boot 后端，从而避免跨域并对外只暴露一个端口。系统采用 Docker Compose 进行容器化编排，db、backend、frontend 三个服务在同一 Docker 网络内通信，数据库和后端端口不直接发布到宿主机。

# 2 运行环境要求

## 2.1 操作系统与平台

| 项目 | 要求 / 说明 |
| --- | --- |
| 操作系统 | Windows 10（64 位）或 Windows 11（64 位） |
| 容器平台 | Docker Desktop for Windows，版本 ≥ 4.35（内置 Docker Engine v27+） |
| 后端支持 | Docker Desktop 需启用 WSL 2 后端（推荐）或 Hyper‑V 后端 |
| 编排工具 | Docker Compose v2（随 Docker Desktop 自带，无需单独安装） |
| CPU / 内存 | 学习演示：≥ 2 核、4 GB RAM；生产环境按并发量和数据量扩容 |
| 磁盘 | ≥ 10 GB 可用空间（Docker 镜像 + MySQL 数据卷 + 构建缓存） |
| 网络 | 部署主机需可访问 Docker Hub 或配置可用的镜像代理；首次构建需能下载 Maven/npm 依赖 |

## 2.2 Docker Desktop 配置建议

安装完成后打开 Docker Desktop，进入 Settings：

- General → Use the WSL 2 based engine：勾选（推荐使用 WSL 2 后端以获得更好的 IO 性能）
- Resources → Advanced：根据机器内存调整 Memory（建议 ≥ 4 GB）和 CPU 数量；Disk image size 建议 ≥ 60 GB
- Resources → WSL Integration：勾选你使用的 WSL 发行版，以便在 PowerShell 和 WSL 中都能访问 docker
- 确认右下角 Docker 图标为绿色状态，PowerShell 执行 `docker compose version` 返回版本号

## 2.3 第三方系统与依赖版本

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| Docker 镜像 — MySQL | mysql:8.0.44 | 官方镜像，容器启动时执行初始化 SQL |
| Docker 镜像 — 后端构建 | maven:3.9.9‑eclipse‑temurin‑21 | 多阶段构建的编译阶段镜像（JDK 21 + Maven 3.9.9） |
| Docker 镜像 — 后端运行 | eclipse‑temurin:21‑jre‑jammy | 仅含 JRE 的运行时镜像，降低体积 |
| Docker 镜像 — 前端构建 | node:22‑alpine | 多阶段构建的 npm ci + vite build 阶段 |
| Docker 镜像 — 前端运行 | nginx:stable‑alpine | 托管前端静态文件并反向代理 API |
| 后端框架 | Spring Boot 3.2.8 + MyBatis‑Plus 3.5.8 | pom.xml 定义 |
| 前端框架 | Vue 3.5 + Vite 8 + Element Plus 2.14 | package.json 定义 |
| 密码加密 | Spring Security Crypto（BCrypt） | seller.password_hash 字段使用 BCrypt |

## 2.4 网络端口

| 端口 | 所属服务 | 是否对外暴露 | 说明 |
| --- | --- | --- | --- |
| 8088（可配置） | Nginx 前端容器 | 是，由 FRONTEND_PORT 决定 | 浏览器访问入口，默认 8088 |
| 80 | Nginx 容器内部 | 否 | docker‑compose 内部端口 |
| 8080 | Spring Boot 后端 | 否（仅容器内） | Nginx 通过 backend:8080 访问 |
| 3306 | MySQL | 否（仅容器内） | 后端通过 db:3306 访问 |

# 3 安装与部署过程

## 3.1 安装 Docker Desktop

### （1）系统要求

- Windows 10 64 位：版本 21H2 及以上；Windows 11 64 位：任意版本
- BIOS 中启用 CPU 虚拟化（Intel VT‑x / AMD‑V）
- 启用 WSL 2：以管理员身份打开 PowerShell，执行 `wsl --install` 后重启

### （2）下载安装

- 访问 [https://www.docker.com/products/docker](https://www.docker.com/products/docker)‑desktop/ 下载 Docker Desktop for Windows 安装包
- 双击 Docker Desktop Installer.exe，按向导完成安装；默认勾选 WSL 2 后端
- 安装完成后从开始菜单启动 Docker Desktop，等待右下角托盘图标变绿

### （3）验证安装

```
docker version
docker compose version
```

两条命令均正常输出版本号即表示 Docker 与 Docker Compose v2 可用。

## 3.2 获取项目与准备

### （1）复制项目

将 online‑shop 完整目录复制到部署主机任意位置（如 `D:\online‑shop`），必须保留 `online‑shop-copy\`、`mall-front - 副本\`、`deployment\mysql\` 等子目录，docker‑compose.yml 引用了这些相对路径。

### （2）配置环境变量

打开 PowerShell，进入含 docker‑compose.yml 的项目根目录：

```
cd D:\online-shop
Copy-Item .env.example .env
```

用记事本或 VS Code 编辑 `.env`，设置至少 16 位且互不相同的随机密码：

```
MYSQL_ROOT_PASSWORD=替换为强随机root密码
MYSQL_USER=online_shop_app
MYSQL_PASSWORD=替换为另一个强随机密码
FRONTEND_PORT=8088
```

> 
> 提示：可使用 PowerShell 生成 20 位随机密码（示例，非必须）

```
-join ((65..90) + (97..122) + (48..57) + 35,36,37,64,95 | Get-Random -Count 20 | % {[char]$_})
```

严禁将 `.env` 提交到 Git 仓库或打包进 Docker 镜像。

## 3.3 构建并启动服务

**方式一：使用项目提供的 PowerShell 部署脚本（推荐）**

```
# 设置当前进程执行策略（仅本次会话有效，不影响系统全局）
Set-ExecutionPolicy -Scope Process Bypass

# 构建并启动全部服务
.\deploy.ps1 -Action up
```

**方式二：直接使用 docker compose 命令**

```
docker compose up -d --build
```

首次执行时 Docker 会依次：拉取基础镜像 → 容器内编译后端（Maven + JDK 21）→ 容器内编译前端（npm ci + vite build）→ 启动 db（健康检查通过后）→ 启动 backend → 启动 frontend。首次构建取决于网络与机器性能，通常耗时 3~10 分钟。

## 3.4 单独构建并发布 Docker 镜像（可选）

若需要将镜像推送到私有仓库或在离线环境部署，可在项目根目录单独构建：

```
# 后端镜像
docker build -f online-shop-copy\Dockerfile -t your-registry/online-shop-backend:1.0.0 online-shop-copy
# 前端镜像
docker build -f "mall-front - 副本\Dockerfile" -t your-registry/online-shop-frontend:1.0.0 "mall-front - 副本"

# 推送到私有仓库（需先 docker login your-registry）
docker push your-registry/online-shop-backend:1.0.0
docker push your-registry/online-shop-frontend:1.0.0
```

离线目标主机上可使用 `docker save / docker load` 导入镜像，再将 docker‑compose.yml 中的 `build:` 替换为 `image: your‑registry/...` 引用。

## 3.5 数据库初始化

MySQL 容器首次启动时，会自动挂载并执行 `docker‑entrypoint‑initdb.d/` 下的 `01‑online_shop.sql`：

- 创建 online_shop 数据库（utf8mb4 字符集）
- 按 seller → product → intent 顺序建表（含外键约束）
- 插入演示卖家账号 seller01（密码为 BCrypt 哈希，详见附录 B.7）

> 
> 重要：初始化脚本只在 MySQL 数据目录为空时执行。后续修改 SQL 或重新 docker compose up 不会自动迁移现有数据库。

验证初始化（在 PowerShell 或 Windows Terminal 中执行）：

```
# 查看容器健康状态
docker compose ps

# 进入 db 容器查看表
docker compose exec db mysql -uroot -p"%MYSQL_ROOT_PASSWORD%" online_shop -e "SHOW TABLES;"
# 或进入容器交互模式
docker compose exec -it db mysql -uroot -p -D online_shop
```

## 3.6 本地开发模式（非生产）

若仅需本地调试而不使用 Docker Compose，可分别启动：

1. 启动本地 MySQL（可使用 Docker Desktop 单独起一个 MySQL 容器），执行 `deployment\mysql\01‑online_shop.sql` 初始化；
2. 修改 `online‑shop‑copy\src\main\resources\application.yml` 中的 datasource.url 与密码指向本地 MySQL；
3. 后端：在 online‑shop‑copy 目录运行：

```
.\mvnw.cmd spring-boot:run
```

4. 前端：在 mall‑front ‑ 副本 目录运行：

```
npm install
npm run dev
```

Vite 默认监听 5173 端口。开发模式下前端需要通过代理或 CORS 访问后端 8080 端口。

# 4 部署验证与日常运维

## 4.1 启动验证清单

| 序号 | 检查项 | 方法 | 预期结果 |
| --- | --- | --- | --- |
| 1 | 容器状态 | docker compose ps | db 显示 healthy，backend / frontend 显示 running |
| 2 | 启动日志 | docker compose logs --tail=200 db backend frontend | 无 ERROR / Exception 堆栈；后端出现 Started OnlineShopApplication |
| 3 | 页面可达 | 浏览器打开 [http://localhost:8088/](http://localhost:8088/)（或修改后的端口） | 商城首页正常加载，卖家/买家入口可点击 |
| 4 | API 反向代理 | 浏览器 F12 Network 面板 | 前端请求走 /api/... 同域路径，未出现 localhost:8080 |
| 5 | 业务接口 | 按卖家登录 → 发布商品 → 买家查询 → 提交意向单流程走通 | 各步骤返回 200 或业务约定码，数据库新增相应记录 |

## 4.2 常用运维命令

```
# 查看容器状态
docker compose ps

# 查看日志
docker compose logs -f --tail=200             # 跟随全部日志
docker compose logs -f backend                 # 仅后端
docker compose logs -f db                      # 仅数据库
docker compose logs -f frontend                # 仅前端

# 停止并移除容器（保留数据卷）
docker compose down

# 停止后单独启动某个服务
docker compose start backend
docker compose stop db

# 进入容器排查
docker compose exec -it db mysql -uroot -p
docker compose exec -it backend sh
docker compose exec -it frontend sh

# 资源占用实时监控
docker stats

# 查看本地镜像列表
docker images
```

使用 deploy.ps1 脚本简化常用操作：

```
Set-ExecutionPolicy -Scope Process Bypass
.\deploy.ps1 -Action up      # 构建并启动
.\deploy.ps1 -Action down    # 停止
.\deploy.ps1 -Action logs    # 跟随日志
.\deploy.ps1 -Action ps      # 状态
```

## 4.3 数据库备份与恢复

建议每周至少一次全量逻辑备份，存放到 Docker 主机以外的受控存储。备份命令（PowerShell）：

```
# 将 .env 中定义的变量传入当前 PowerShell 会话
Get-Content .env | ForEach-Object {
    if ($_ -match '^(\w+)=(.*)$') { Set-Item -Path "Env:$($matches[1])" -Value $matches[2] }
}

# 备份到当前目录（文件名含日期时间）
$ts = Get-Date -Format 'yyyyMMdd-HHmm'
docker compose exec -T db mysqldump -uroot -p"$env:MYSQL_ROOT_PASSWORD" --single-transaction online_shop > "online_shop-$ts.sql"
Write-Output "已备份为 online_shop-$ts.sql"
```

恢复命令（恢复前务必保留一份恢复前备份）：

```
# 恢复前先加载环境变量
Get-Content .env | ForEach-Object {
    if ($_ -match '^(\w+)=(.*)$') { Set-Item -Path "Env:$($matches[1])" -Value $matches[2] }
}

Get-Content .\online_shop-backup.sql -Raw | docker compose exec -T db mysql -uroot -p"$env:MYSQL_ROOT_PASSWORD" online_shop
```

恢复完成后检查表结构、关键记录，重新走通核心业务流程。

## 4.4 应用更新与回滚

- 更新：在项目根目录修改代码后执行 `docker compose up -d --build`，Compose 会检测变更重新构建对应服务的镜像并替换容器。
- 建议：更新前先执行一次数据库备份；数据库结构变更应搭配独立的迁移脚本。
- 回滚：使用 `docker compose down` 停止，再用已标记的旧镜像或旧代码重新 `docker compose up -d --build`。若已执行不可逆的数据库结构变更，必须先恢复数据库备份。
- 注意：不要运行 `docker compose down -v`，该命令会删除 mysql_data 命名卷导致数据丢失。

# 5 故障排查

| 现象 | 可能原因 | 排查 / 处理 |
| --- | --- | --- |
| MySQL 容器持续 unhealthy | 首次初始化慢、密码格式有误、资源不足、数据卷已有残缺数据 | docker compose logs db 查看报错；确认 .env 中 MYSQL_ROOT_PASSWORD 不含特殊 shell 字符；必要时备份后 docker volume rm <卷名> 重建 |
| 后端启动失败，日志连不上数据库 | db 未 healthy 就启动；SPRING_DATASOURCE_* 环境变量未生效；密码不对 | 先 docker compose ps 确认 db 已 healthy；docker compose exec db mysql -uroot -p 手动测试账号 |
| 前端页面 404 或空白 | dist 构建失败；Nginx 未正确加载配置 | docker compose logs frontend；检查 nginx.conf 是否存在拼写错误 |
| 页面打开但 /api/ 请求 502 | backend 未就绪；Nginx proxy_pass 指向的容器名或端口不对 | 确认 backend 正在运行且监听 8080；nginx.conf 中 proxy_pass [http://backend:8080/](http://backend:8080) |
| 8088 端口冲突 | Windows 已有其它服务占用（如 IIS、另一 Nginx） | netstat -ano \| findstr :8088 查出占用进程后停止；或修改 .env 中 FRONTEND_PORT 后 docker compose up -d |
| Docker Desktop 构建卡死 / OOM | 默认内存分配不足 | Docker Desktop → Settings → Resources 增加 Memory 和 Disk image size；关闭其它占内存的程序 |
| deploy.ps1 执行报 PSSecurityException | PowerShell 执行策略限制 | Set‑ExecutionPolicy ‑Scope Process Bypass 后再执行，或直接运行 docker compose 命令 |
| 镜像构建时依赖下载超时 | Maven/npm 仓库网络不通或被墙 | pom.xml 已配置阿里云 Maven 镜像；npm 可执行 npm config set registry [https://registry.npmmirror.com/](https://registry.npmmirror.com) |
| Windows 防火墙拦截容器网络 | Docker Desktop 首次启动时防火墙弹窗被拒绝 | Docker Desktop → Settings → Resources → Proxies 检查；或在 Windows Defender 防火墙中放行 Docker Desktop |

# 6 安全与生产注意事项

- 口令管理：`.env` 含数据库 root 与应用密码，严禁上传到 Git、放入镜像、截图或贴入公共日志。Docker Desktop 部署建议使用受控 Secret 管理服务（如 Windows Credential Manager 或 Azure Key Vault）。
- 演示账号：初始化 SQL 中 seller01 为 BCrypt 哈希写死的演示账号，正式上线前应通过业务接口重置密码或禁用。
- 单机部署：当前 Compose 面向单机容器编排，不含 TLS 证书、WAF、自动备份、监控告警或高可用。公网部署建议在前置 Nginx 或云负载均衡上配置 HTTPS 证书、访问控制和健康检查。
- 镜像管理：发布时固定经验证的镜像 tag 或 digest，避免 latest 标签带来的意外升级；定期用 `docker scout cves` 扫描基础镜像漏洞。
- 数据安全：mysql_data 命名卷承载全部业务数据，定期备份并演练恢复；Windows 宿主机对该卷所在磁盘启用 BitLocker。
- 日志：后端 application.yml 当前日志级别为 DEBUG（com.shop），生产环境改为 INFO/WARN，避免在日志中泄露手机号、地址等敏感字段。
- 数据库暴露：MySQL 3306 端口不发布到宿主机，仅在 Compose 内部网络给 backend 使用；生产应限制 online_shop_app 账号权限，仅授予业务必需的 SELECT / INSERT / UPDATE。

# 7 成果物清单

本项目随源码交付以下安装部署相关文件：

| 成果物 | 文件路径 | 用途 |
| --- | --- | --- |
| Docker Compose 编排文件 | docker‑compose.yml | 声明 db / backend / frontend 三个服务及卷、网络 |
| 后端 Dockerfile | online‑shop‑copy\Dockerfile | 多阶段构建：Maven 编译 + JRE 运行 |
| 前端 Dockerfile | mall‑front ‑ 副本\Dockerfile | 多阶段构建：Node 编译 + Nginx 静态服务 |
| 前端 Nginx 配置 | mall‑front ‑ 副本\nginx.conf | 反向代理 /api/ 到 backend:8080，SPA 路由 fallback |
| 数据库初始化脚本 | deployment\mysql\01‑online_shop.sql | 建表 + 外键 + 演示数据 |
| 环境变量模板 | .env.example | 部署前复制为 .env 并填入真实密码 |
| PowerShell 部署脚本 | deploy.ps1 | Windows 下 up/down/logs/ps 一键操作 |
| 本手册 | 安装与部署手册.docx | Word 版完整安装部署说明 |

此外，执行 `docker compose build` 后本地 Docker 镜像库将生成：

- `online‑shop‑backend`（Spring Boot Jar 运行时镜像，基于 eclipse‑temurin:21‑jre‑jammy）
- `online‑shop‑frontend`（Nginx + 打包后的前端 dist 目录，基于 nginx:stable‑alpine）
- `online‑shop‑db`（MySQL 8.0.44，由官方 mysql:8.0.44 实例化并挂载初始化 SQL）

# 附录 A 部署目录结构

```
online-shop/
├── docker-compose.yml                  # Compose 服务编排
├── deploy.ps1                          # Windows PowerShell 部署脚本
├── .env.example                        # 环境变量模板（复制后改为 .env）
├── .gitignore
├── DEPLOYMENT.md                       # Markdown 版部署手册
├── deployment/
│   └── mysql/
│       └── 01-online_shop.sql          # 数据库初始化脚本
├── online-shop-copy/
│   ├── Dockerfile                      # 后端多阶段构建
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd
│   └── src/main/resources/application.yml
└── mall-front - 副本/
    ├── Dockerfile                      # 前端多阶段构建
    ├── nginx.conf                      # 前端 Nginx 配置
    ├── package.json
    ├── vite.config.js
    └── src/
```

# 附录 B 关键文件原文

## B.1 docker‑compose.yml

```
services:
  db:
    image: mysql:8.0.44
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: online_shop
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD in .env}
      MYSQL_USER: ${MYSQL_USER:-online_shop_app}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
      TZ: Asia/Shanghai
    volumes:
      - mysql_data:/var/lib/mysql
      - ./deployment/mysql/01-online_shop.sql:/docker-entrypoint-initdb.d/01-online_shop.sql:ro
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uroot -p\"$${MYSQL_ROOT_PASSWORD}\" --silent"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s

  backend:
    build:
      context: ./online-shop-copy
      dockerfile: Dockerfile
    restart: unless-stopped
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/online_shop?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
      SPRING_DATASOURCE_USERNAME: ${MYSQL_USER:-online_shop_app}
      SPRING_DATASOURCE_PASSWORD: ${MYSQL_PASSWORD:?Set MYSQL_PASSWORD in .env}
      SERVER_PORT: 8080
    depends_on:
      db:
        condition: service_healthy

  frontend:
    build:
      context: ./mall-front - 副本
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "${FRONTEND_PORT:-8088}:80"
    depends_on:
      - backend

volumes:
  mysql_data:
```

## B.2 deploy.ps1

```
[CmdletBinding()]
param(
    [ValidateSet('up', 'down', 'logs', 'ps')]
    [string]$Action = 'up'
)

$ErrorActionPreference = 'Stop'
Set-Location $PSScriptRoot

if (-not (Get-Command docker -ErrorAction SilentlyContinue)) {
    throw 'Docker CLI was not found. Install and start Docker Desktop or Docker Engine first.'
}

docker compose version | Out-Null
if ($LASTEXITCODE -ne 0) {
    throw 'Docker Compose v2 is required.'
}

if (-not (Test-Path '.env')) {
    Copy-Item '.env.example' '.env'
    throw 'Created .env from .env.example. Set strong passwords in .env, then run this script again.'
}

switch ($Action) {
    'up'   { docker compose up -d --build }
    'down' { docker compose down }
    'logs' { docker compose logs -f --tail=100 }
    'ps'   { docker compose ps }
}

if ($LASTEXITCODE -ne 0) {
    throw "Docker Compose action '$Action' failed with exit code $LASTEXITCODE."
}
```

## B.3 .env.example

```
# Copy to .env and replace both values before deployment.
MYSQL_ROOT_PASSWORD=replace-with-a-long-random-root-password
MYSQL_USER=online_shop_app
MYSQL_PASSWORD=replace-with-a-different-long-random-password
FRONTEND_PORT=8088
```

## B.4 后端 Dockerfile

```
FROM maven:3.9.9-eclipse-temurin-21 AS build
WORKDIR /workspace
COPY pom.xml .
COPY src ./src
RUN mvn -B -DskipTests package

FROM eclipse-temurin:21-jre-jammy
WORKDIR /app
RUN groupadd --system app && useradd --system --gid app app
COPY --from=build /workspace/target/online-shop-*.jar /app/app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "/app/app.jar"]
```

## B.5 前端 Dockerfile

```
FROM node:22-alpine AS build
WORKDIR /workspace
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:stable-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /workspace/dist /usr/share/nginx/html
EXPOSE 80
```

## B.6 前端 nginx.conf

```
server {
    listen 80;
    server_name _;
    root /usr/share/nginx/html;
    index index.html;

    location /api/ {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## B.7 数据库初始化 SQL

```
SET NAMES utf8mb4;
SET FOREIGN_KEY_CHECKS = 0;

DROP TABLE IF EXISTS `intent`;
DROP TABLE IF EXISTS `product`;
DROP TABLE IF EXISTS `seller`;

CREATE TABLE `seller` (
  `username` varchar(64) NOT NULL COMMENT '唯一卖家账号',
  `password_hash` varchar(255) NOT NULL COMMENT 'bcrypt加密密码',
  PRIMARY KEY (`username`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE `product` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL COMMENT '商品名称',
  `description` text NULL COMMENT '描述',
  `image_url` varchar(512) NULL DEFAULT NULL COMMENT '图片路径',
  `price` decimal(10,2) NOT NULL COMMENT '价格>0，两位小数',
  `status` varchar(20) NOT NULL COMMENT 'ONLINE / FROZEN / OFFLINE',
  `published_at` datetime NOT NULL,
  `closed_at` datetime NULL DEFAULT NULL,
  `seller_id` varchar(64) NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `seller_id` (`seller_id`),
  CONSTRAINT `product_ibfk_1` FOREIGN KEY (`seller_id`) REFERENCES `seller` (`username`) ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

CREATE TABLE `intent` (
  `id` int NOT NULL AUTO_INCREMENT,
  `buyer_name` varchar(128) NOT NULL,
  `phone` varchar(64) NOT NULL,
  `token` varchar(64) NOT NULL COMMENT '口令码',
  `status` varchar(20) NOT NULL COMMENT 'QUEUED,TRADING,SUCCESS,CANCELLED,FAILED',
  `created_at` datetime NOT NULL COMMENT '排队排序基准；重新排队刷新此字段',
  `updated_at` datetime NOT NULL,
  `product_id` int NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `token` (`token`),
  INDEX `product_id` (`product_id`),
  CONSTRAINT `intent_ibfk_1` FOREIGN KEY (`product_id`) REFERENCES `product` (`id`) ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

INSERT INTO `seller` (`username`, `password_hash`) VALUES ('seller01', '$2a$10$N.zmdr9k7uOCQb376NoUnuTJ8iAt6Z5EHsM8lE9lBOsl7iKTVKIUi');

SET FOREIGN_KEY_CHECKS = 1;
```

## B.8 后端 application.yml

```
server:
  port: 8080

spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/online_shop?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root
    password: 050623
  servlet:
    multipart:
      max-file-size: 5MB
      max-request-size: 10MB

mybatis-plus:
  mapper-locations: classpath:mapper/**/*.xml
# ==========新增这一行！扫描枚举包==========
  type-enums-package: com.shop.online_shop.enums
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl

logging:
  level:
    com.shop: DEBUG
```

## B.9 后端 pom.xml

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0)" xmlns:xsi="[http://www.w3.org/2001/XMLSchema-instance](http://www.w3.org/2001/XMLSchema-instance)"
xsi:schemaLocation="[http://maven.apache.org/POM/4.0.0](http://maven.apache.org/POM/4.0.0) [https://maven.apache.org/xsd/maven-4.0.0.xsd](https://maven.apache.org/xsd/maven-4.0.0.xsd)">
<modelVersion>4.0.0</modelVersion>
<parent>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-parent</artifactId>
<version>3.2.8</version>
<relativePath />
</parent>
<groupId>com.shop</groupId>
<artifactId>online-shop</artifactId>
<version>0.0.1-SNAPSHOT</version>
<name>online-shop</name>

<properties>
<java.version>21</java.version>
<maven.compiler.release>21</maven.compiler.release>
<mockito.version>5.14.2</mockito.version>
<bytebuddy.version>1.15.11</bytebuddy.version>
</properties>

<repositories>
<repository>
<id>aliyun-central</id>
<url>[https://maven.aliyun.com/repository/public</url>](https://maven.aliyun.com/repository/public</url>)
</repository>
</repositories>
<pluginRepositories>
<pluginRepository>
<id>aliyun-plugin</id>
<url>[https://maven.aliyun.com/repository/public</url>](https://maven.aliyun.com/repository/public</url>)
</pluginRepository>
</pluginRepositories>

<dependencies>
<!-- SpringBoot3 web核心 -->
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- 参数校验 @NotBlank @DecimalMin -->
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-validation</artifactId>
</dependency>

<!-- MyBatis‑Plus Boot3版本 3.5.7 -->
<dependency>
<groupId>com.baomidou</groupId>
<artifactId>mybatis-plus-spring-boot3-starter</artifactId>
<version>3.5.8</version>
</dependency>

<!-- MySQL驱动 -->
<dependency>
<groupId>com.mysql</groupId>
<artifactId>mysql-connector-j</artifactId>
<scope>runtime</scope>
</dependency>

<!-- BCrypt密码加密 -->
<dependency>
<groupId>org.springframework.security</groupId>
<artifactId>spring-security-crypto</artifactId>
</dependency>

<!-- 随机字符串工具 -->
<dependency>
<groupId>org.apache.commons</groupId>
<artifactId>commons-lang3</artifactId>
</dependency>

<dependency>
<groupId>org.projectlombok</groupId>
<artifactId>lombok</artifactId>
<version>1.18.44</version>
<optional>true</optional>
</dependency>

<!-- SpringBoot官方测试包 -->
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-test</artifactId>
<scope>test</scope>
<exclusions>
<exclusion>
<groupId>net.bytebuddy</groupId>
<artifactId>byte-buddy</artifactId>
</exclusion>
<exclusion>
<groupId>net.bytebuddy</groupId>
<artifactId>byte-buddy-agent</artifactId>
</exclusion>
</exclusions>
</dependency>
<dependency>
<groupId>net.bytebuddy</groupId>
<artifactId>byte-buddy</artifactId>
<version>${bytebuddy.version}</version>
<scope>test</scope>
</dependency>
<dependency>
<groupId>net.bytebuddy</groupId>
<artifactId>byte-buddy-agent</artifactId>
<version>${bytebuddy.version}</version>
<scope>test</scope>
</dependency>
<!-- H2内存数据库，用于集成测试 -->
<dependency>
<groupId>com.h2database</groupId>
<artifactId>h2</artifactId>
<scope>test</scope>
</dependency>
</dependencies>

<build>
<plugins>
<plugin>
<groupId>org.apache.maven.plugins</groupId>
<artifactId>maven-compiler-plugin</artifactId>
<version>3.13.0</version>
<configuration>
<annotationProcessorPaths>
<path>
<groupId>org.projectlombok</groupId>
<artifactId>lombok</artifactId>
<version>1.18.44</version>
</path>
</annotationProcessorPaths>
</configuration>
</plugin>
<plugin>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-maven-plugin</artifactId>
<configuration>
<excludes>
<exclude>
<groupId>org.projectlombok</groupId>
<artifactId>lombok</artifactId>
</exclude>
</excludes>
</configuration>
</plugin>
</plugins>
</build>
</project>
```

## B.10 前端 package.json

```
{
  "name": "mall-front",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "axios": "^1.20.0",
    "element-plus": "^2.14.7",
    "vue": "^3.5.42",
    "vue-router": "^4.6.4"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^6.0.8",
    "vite": "^8.3.0"
  }
}
```

> 
> 将全部文本复制，保存为 `安装与部署手册-Windows版.md` 即可直接使用。需要我帮你压缩成考试简答题版本也可以告诉我。