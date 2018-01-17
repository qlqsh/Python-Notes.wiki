基于urllib的网络处理库。简单好用。

# 常用方法
* `requests.get()` 获取指定网页或文件。
* `r = requests.post()` 提交信息到指定URL。
* `s = requests.Session()` 用session的方式跟踪用户。与`requests`用法一样。方法、参数都一样用。比如：`r = s.post()`
* `r.text` 字符串形式的响应内容。会根据头信息里的编码自动解码。
* `r.content` 字节形式的响应内容。会自动解码`gzip`和`deflate`压缩。
* `r.json()` 返回`json`内容，`requests`提供内置`json`解释器。
* `r.status_code` 状态码。
* `r.status_code == requests.codes.ok` 状态码与内置状态码进行比对。
* `r.encoding` 编码。

# 方法细节
### post(url, data=None, json=None, **kwargs)

提交信息到指定URL。一般用来提交表单信息。GET、DELETE、PUT样式基本一致。

### 参数
* `url` 需要访问的地址
* `data` 参数。字典。
* `files` 使用open打开的文件。
* `headers` 头信息。字典。
* `cookies` 状态信息。字典。
* `auth` HTTP认证。HTTPBasicAuth对象。
* `timeout` 设置超时。
* `stream` 是否是流内容。

### 返回
* `text` html内容
* `status_code` 状态码
* `cookies` 用户状态信息

## 实例
* [post提交表单](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_1.py)
* [提交文件和图像到服务器](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_2.py)
* [使用cookie跟踪用户](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_3.py)
* [使用session跟踪用户](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_4.py)
* [使用HTTP认证](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_5.py)
* [设置headers模拟浏览器](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_6.py)
* [下载文件流](https://github.com/qlqsh/Python-Notes/blob/master/requests/requests_test_7.py)