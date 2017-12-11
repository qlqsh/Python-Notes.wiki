HTML、XML解析库。具体可以参考：[Beautiful Soup 4.4.0 文档（中文）](http://beautifulsoup.readthedocs.io/zh_CN/latest/#tag)

> 1. 使用：
> 2. `from bs4 import BeautifulSoup`
> 3. `bsObj = BeautifulSoup(HTML内容, "html.parser")`

# 常用方法
* `.` 通过`.`+`标签名称`方式，访问标签对象，返回一个标签（Tag）对象。
* `find()` 返回一个标签（Tag）对象。
* `findAll()` 返回一组标签对象。

#### 不常用
> * `get_text()` 标签内容文字。
> * `attrs` 获取标签属性字典。
> * `children` 子标签组。
> * `descendants` 后代标签组。
> * `next_siblings` 下一个兄弟标签。
> * `parent` 父标签。

## 通过`.`的方式访问

BeautifulSoup将复杂HTML文档转换成一个复杂的树形结构，每个节点都是Python对象。可以通过`.`获取指定标签对象。

`bsObj.h1`、`bsObj.html.body.h1`、`bsObj.body.h1`、`bsObj.html.h1` 都是访问HTML里的`<h1>...</h1>`。

### 异常

* `AttributeError` 标签不存在异常。

### 实例
[`.`方式获取HTML内容](https://github.com/qlqsh/Python-Notes/blob/master/BeautifulSoup/example_1.py)

## find(tag, attributes, recursive, text, keywords)和findAll(tag, attributes, recursive, text, limit, keywords)

通过查找的方式获取第1个（find）或1组（findAll）标签对象。

### 参数

- `tag` 标签对象。可以是单个标签，也可以是标签组。例：`findAll("h1")`、`findAll({"h1", "h2"})`
- `attributes` 标签属性。例：`.findAll("span", {"class": {"green", "red"}})`

> #### 不常用
> - `recursive` 布尔值。是否递归查找，默认是True。
> - `text` 通过标签的文本内容查找。例：`find(text="文本")`。
> - `limit` 仅作用于`findAll`。`find`相当于`findAll`的`limit`等于1。
> - `keywords` 关键字。可以用来过滤标签。*一般用不上*。

### 异常

* `AttributeError` 标签不存在异常。

### 特殊用法

* `bsObj.findAll('img', {'src': re.compile(r"img.*\.jpg")})` 使用正则表达式过滤。
* `bsObj.findAll(lambda tag: len(tag.attrs) == 2)` 使用`lambda表达式`过滤。

### 实例


# 其它

## 对象
* BeautifulSoup对象 整个HTML文档树对象。
* 标签（Tag）对象 通过`.`、`find`、`findAll`等获得。

> #### 不常用
> * NavigableString 对象 用来表示标签里的文字，不是标签。
> * Comment 对象 HTML注释标签。这样：<!-- 注释 -->

## 解析器
* `html.parser` Python标准库
* `lxml`        lxml HTML 解析器
* `lxml-xml`    lxml XML 解析器
* `html5lib`    html5lib