Python 网络（HTTP、HTTPS、FTP等）处理库。

> `from urllib.request import urlopen`

# 常用方法

- [urlopen()](#mark)

<div id="mark"></div>
## urlopen(url, data=None, timeout=<object object at 0x10047a210>, *, cafile=None, capath=None, cadefault=False, context=None)

### 参数

- `url`     请求的URL地址。可以是字符串，也可以是Request对象。
- `data`    额外（附加）数据。
- `timeout` 超时时间。仅针对http、https、ftp有效。

#### 不常用
- `cafile`    与`capath`都与“受信任的CA证书”相关。
- `capath`
- `cadefault` 无效参数。
- `context`   描述了各种SSL选项的`ssl.SSLContext`实例。

### 返回

* `read()`    返回的HTML内容。
* `geturl()`  返回一个资源索引的URL，通常重定向后的URL照样能得到。
* `info()`    返回页面的元信息，如头信息。
* `getcode()` 返回响应后，HTTP状态吗。

### 异常

* `HTTPError` 网页在服务器上不存在（或者获取页面的时候出现错误）。比如：404、500。
* `URLError`  服务器不存在。比如：主机地址错误。

### 实例

[urlopen实例](https://github.com/qlqsh/Python-Notes/blob/master/urllib/example_1.py)