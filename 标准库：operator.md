## operator.itemgetter(item) 和 operator.itemgetter(*items)

返回__getitem__()方法。通过操作数调用对象。

### 用法1：
    >>> itemgetter(1)('ABCDEFG')
    'B'
    >>> itemgetter(1,3,5)('ABCDEFG')
    ('B', 'D', 'F')
    >>> itemgetter(slice(2,None))('ABCDEFG')
    'CDEFG'

### 用法2：
    >>> inventory = [('apple', 3), ('banana', 2), ('pear', 5), ('orange', 1)]
    >>> getcount = operator.itemgetter(1)
    >>> sorted(inventory, key=getcount)
    [('orange', 1), ('banana', 2), ('apple', 3), ('pear', 5)]

"""html
<html></html>
"""
```html
<html></html>
```