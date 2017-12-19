接收、发送邮件库。

## 常用方法
* `msg = MIMEText("邮件内容", "plain", "utf-8")` 邮件内容、格式、编码
* `msg['Subject'] = "邮件主题"` 邮件主题
* `msg['From'] = "your_email"` 发送邮件账号
* `msg['To'] = "to_mail"` 接收邮件账号
* `server = smtplib.SMTP('smtp服务器')` 适用于发件服务器的SMTP信息。需要去sina设置，打开IMAP4/SMTP，要不无法收发。
* `server.set_debuglevel(1)` 打印与SMTP服务器交互的信息
* `server.login("your_email", "your_password")` 用户名、密码
* `server.send_message(msg)` 发送邮件
* `server.quit()` 退出服务

## 实例
* [发送简单文本邮件](https://github.com/qlqsh/Python-Notes/blob/master/email/smtplib_test_1.py)
* [通过检索网站特定信息，发送通知邮件](https://github.com/qlqsh/Python-Notes/blob/master/email/smtplib_test_2.py)