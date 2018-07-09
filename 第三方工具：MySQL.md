免费开源数据库。

## SQL常用命令
|命令|描述|
|---|---|
| SHOW DATABASES | 显示所有数据库 |
| CREATE DATABASE database_name | 建立数据库 |
| USE database_name | 使用数据库 |
| SHOW TABLES | 显示当前数据的所有表 |
| CREATE TABLE table_name(参数) | 建立表 |
| DESCRIBE table_name | 查看表结构 |
| DROP TABLE table_name | 删除表 |
| INSERT INTO table_name(参量名...) VALUES(对应的值...) | 插入数据 |
| DELETE FROM table_name WHERE 范围条件 | 删除数据 |
| UPDATE table_name SET 参量名=新值 WHERE 范围条件 | 更新数据 |
| SELECT * FROM table_name WHERE 范围条件 | 查找数据 |

## 高级操作

### 索引

建立特定索引，用来快速检索数据中的数据。

#### 实例
> | id  | word | definition |
> | --- | ---  | ---------- |
> | 200 | cat  | A small furry animal that says meow |

`CREATE INDEX definition ON dictionary(id, definition(15))` 创建一个查询`definition`字段前16个字符的智能索引。

## 安装MySQL
* 确保brew最新：`brew doctor` 或 `brew update`
* 安装mysql：`brew install mysql`
* 启动mysql服务：`mysql.server start`

### 初始设置
1. 运行配置：`mysql_secure_installation`
2. 设置密码：
> Press y|Y for Yes, any other key for No: y
3. 密码强度设置：
> LOW    Length >= 8
>
> MEDIUM Length >= 8, numeric, mixed case, and special characters
>
> STRONG Length >= 8, numeric, mixed case, special characters and dictionary file
>
> Please enter 0 = LOW, 1 = MEDIUM and 2 = STRONG: 1
>
> 密码：xxxx
>
> 密码重复：xxxx
>
> 密码强度不符合要求会要求重新设置。
4. 删除默认无密码用户：
> Remove anonymous users? (Press y|Y for Yes, any other key for No) : y
5. 禁止远程root登录：
> Disallow root login remotely? (Press y|Y for Yes, any other key for No) : no
6. 删除默认自带的test数据库：
> Remove test database and access to it? (Press y|Y for Yes, any other key for No) : y
7. 最后：
> Reload privilege tables now? (Press y|Y for Yes, any other key for No) : y

### 设置数据库、表支持Unicode字符。可支持中文。会增加数据库占用空间。
    ALTER DATABASE scraping CHARACTER SET = utf8mb4 COLLATE = utf8mb4_unicode_ci;
    ALTER TABLE pages CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    ALTER TABLE pages CHANGE title title VARCHAR(200) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
    ALTER TABLE pages CHANGE content content VARCHAR(10000) CHARACTER SET utf8mb4 CO LLATE utf8mb4_unicode_ci;

### MySQL 8.0会报一个密码设置的错误。由于MySQL使用了新的身份认证插件。解决方式如下：
1. `/etc/`或`/usr/local/etc/`目录下建立`my.cnf`文件，文件内容：
```
[mysqld]
default_authentication_plugin=mysql_native_password
```
2. MySQL下执行：
`ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '新密码';`

### MySQL常用操作
* 登录mysql：`mysql -u root -p`
* 检查编码：`show variables like '%char%'`
* 退出mysql：`exit;` `quit;` `\q;`
* 退出mysql服务：`mysql.server stop`
* 重启mysql服务：`mysql.server restart`
* 修改密码：`mysqladmin -u用户名 -p旧密码 password 新密码`

### Python的安装MySQL驱动
最新2.1.6需要额外`C++ library`，可以偷懒：`pip3 install mysql-connector==2.1.4`

## 删除MySQL
* `brew uninstall mysql`
* `brew cleanup`
* `launchctl unload -w ~/Library/LaunchAgents/com.mysql.mysqld.plist`
* `rm ~/Library/LaunchAgents/com.mysql.mysqld.plist`
* `sudo rm -rf /usr/local/var/mysql`