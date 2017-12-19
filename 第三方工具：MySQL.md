免费开源数据库。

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