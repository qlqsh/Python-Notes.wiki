# 基本配置
## 安装
`pip3 install Django`

## （当前目录下）建立一个Django工程
`Django-admin.py startproject project_name`

## 启动服务器
`python3 manage.py runserver`

如果出现错误：
> You have 14 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.

需要先运行一下`python3 manage.py migrate`，然后再运行`python3 manage.py runserver`。

## 更改默认端口
`python3 manage.py runserver 8080`

## 监听所有网络接口，所有电脑都可以连接到开发服务器
`python3 manage.py runserver 0.0.0.0:8080`
