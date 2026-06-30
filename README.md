# -Apache-Airflow-ETL-
针对业务系统中存在的脏数据（大小写混用、冗余空格、无效邮箱、重复记录等），设计并落地了一套自动化 ETL 数据管道，为下游数据分析提供高质量的数据源。
技术栈
调度引擎：Apache Airflow 
容器化：Docker, Docker Compose
开发语言：Python 
数据存储：MySQL 
MySQL(ODS) -> Airflow(Python) -> MySQL(DWD))*
核心清洗逻辑
项目通过 Python 算子实现了以下数据治理规则：
去空格处理：清除姓名字段前后的隐形空格（如  Alice -> Alice）。
大小写标准化：统一邮箱字段为纯小写，避免因大小写导致的去重失败。
无效数据过滤：利用正则表达式校验邮箱格式，丢弃不含 @ 或域名不合规的记录。
业务主键去重：基于标准化后的邮箱进行分组去重，保留最新记录。
特征衍生：从标准邮箱中提取域名作为新字段，为后续用户来源分析提供支撑。
快速启动
克隆仓库：git clone https://github.com/yourname/airflow-etl-project.git
启动环境：docker-compose up -d
初始化数据：执行 sql/init.sql 导入测试脏数据。
访问 Airflow Web UI：http://localhost:8080，触发 DAG。
效果演示
清洗前（ODS层 - users_raw表）：

<img width="1584" height="264" alt="af2e99b61d9e9d0a1d0ceeb4d319b2b7" src="https://github.com/user-attachments/assets/1873c8ed-9137-4628-8f0b-0c9943dd4cbd" />



清洗后（DWD层 - users_clean表）：

<img width="837" height="189" alt="0aa9c3e82e40947661eee6788653bb61" src="https://github.com/user-attachments/assets/88cf2911-1f27-4324-bf3c-be6dc0a80f73" />


Airflow DAG 运行图：

<img width="2549" height="1242" alt="af0feaf81dde04f62423752e642298db" src="https://github.com/user-attachments/assets/b04f3c46-676b-4eba-8ad4-e7457dd5db3e" />


踩坑与排障记录
在容器化部署过程中，遇到了 MySQL  客户端认证插件不兼容及数据卷残留导致的权限报错（ERROR 1045 和 ERROR 1044）。
解决过程：
通过修改 docker-compose.yml 添加 --skip-grant-tables 参数启动 MySQL 免密模式。
进入容器内执行 ALTER USER ... IDENTIFIED WITH mysql_native_password BY ... 重置密码并兼容旧版认证。
执行 FLUSH PRIVILEGES 刷新权限，并将目标库权限授予 Airflow 调度账号。
恢复配置并重启，成功打通数据链路。
