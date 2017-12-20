操作CSV文件（Excel）。

## 常用方法
* `open()` 打开文件。如果文件不存在，会自动创建文件（不会自动创建文件夹）。如果文件已经存在，会用新的数据覆盖文件。
* `csv.writer()` 写csv文件。
* `csv.writer().writerow()` 写一行数据到csv文件。
* `close()` 关闭文件。
* `cvs.reader()` 读取csv流。返回为列表格式。
* `cvs.DictReader()` 读取csv流。返回为字典格式。

## 实例
* [建立csv文件](https://github.com/qlqsh/Python-Notes/blob/master/csv/csv_test_1.py)
* [将HTML表格数据写入csv文件](https://github.com/qlqsh/Python-Notes/blob/master/csv/csv_test_2.py)
* [读取网络csv文件](https://github.com/qlqsh/Python-Notes/blob/master/csv/csv_test_3.py)