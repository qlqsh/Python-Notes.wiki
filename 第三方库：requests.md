基于urllib的网络处理库。简单好用。

# 常用方法
* `requests.post()` 提交信息到指定URL。
* `requests.Session()` 用session的方式跟踪用户。与`requests`用法一样。方法、参数都一样用。
* `text` 提交信息后返回的html内容。

# 方法细节
### post(url, data=None, json=None, **kwargs)

提交信息到指定URL。一般用来提交表单信息。

### 参数
* `url` 需要访问的地址
* `data` 参数。字典。
* `files` 使用open打开的文件。
* `headers` 头信息。字典。
* `cookies` 状态信息。字典。
* `auth` HTTP认证。HTTPBasicAuth对象。

### 返回
* `text` html内容
* `status_code` 状态码
* `cookies` 状态信息

### 异常

## 实例
* [post提交表单](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_1.py)
* [提交文件和图像到服务器](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_2.py)
* [使用cookie跟踪用户](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_3.py)
* [使用session跟踪用户](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_4.py)
* [使用HTTP认证](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_5.py)