# 在线课程与作业教学平台

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/50383) · [GitHub](https://github.com/ouyangxiaobai/course-classroom-boot) · [Gitee](https://gitee.com/asdfasdasdfe/course-classroom-boot)

平台通过课程、章、节三级结构管理教学内容，并提供签到、作业提交和考试记录查询。公开版不含课程视频和师生数据。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 课程首页

![课程首页](docs/1.png)

### 课程播放界面

![课程播放界面](docs/2.png)

### 后台课程维护

![后台课程维护](docs/3.png)

### 内容编辑窗口

![内容编辑窗口](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 12 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE ssm_platform CHARACTER SET utf8mb4;
USE ssm_platform;
SOURCE schema.sql;
~~~

## 部署应用

在 [application.properties](src/main/resources/application.properties) 设置数据库账号。使用 JDK 8 和 Maven 导入 [后端工程](pom.xml)。原工程的 src/main/resources/lib 中有 codeapes-common.jar、codeapes-web.jar、commons-lang-2.6.jar、org.apache.commons.collections-3.2.1.jar 和 org.apache.commons.lang-2.6.jar，仓库不分发这些二进制文件。请先取得有权使用的依赖并加入构建路径，注意去除重复版本，再运行 com.superCode.platformApplication，浏览器访问 `http://localhost:8080/platform/`。

请勿将本机数据库口令提交到仓库。

## 功能检查

准备测试教师和学生，依次新建课程、章节和作业。提交一次测试答案后，在 homework_answer 中核对作业关联。视频功能需自行配置本地授权素材。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
