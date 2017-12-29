# 常用方法
* `re.compile()` 将正则表达式模式编译成一个正则表达式对象。
* `re.sub()` 将`string`中`pattern`部分用`repl`替换。



# 方法细节

## re.compile(pattern, flags=0)

### 参数
* `pattern` 正则表达式。

#### 不常用
* `flags` 标志。例：`re.S`制作`.`匹配任何字符，包括换行符。如果没有此标志，`.`匹配不包括换行符之外的所有字符。

## re.sub(pattern, repl, string, count=0, flags=0)

将`string`中`pattern`部分用`repl`替换。

### 参数
* `pattern` 正则表达式。
* `repl` 要替换的内容。可以是一个字符串或函数。
* `string` 需要替换的字符串内容。
* `count`
* `flags`