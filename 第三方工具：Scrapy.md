一个爬虫工具。

## 建立爬虫工程

`scrape startproject 新爬虫项目名称`

## 运行爬虫

`新爬虫项目目录$ scrapy crawl 爬虫名称`

### 把抓取的数据写入到指定（格式）文件

* `scrapy crawl 爬虫名称 -o items.json -t json`
* `scrapy crawl 爬虫名称 -o items.csv -t csv`
* `scrapy crawl 爬虫名称 -o items.xml -t xml`

### 日志处理

`scrapy crawl 爬虫名称 -s LOG_FILE=wiki.log` 如果目录中没有`wiki.log`，那么运行程序会创建一个新文件。如果文件存在，会在原文后面加入新的日志内容。

#### 日志等级
* `CRITICAL`
* `ERROR`
* `WARNING`
* `DEBUG`
* `INFO`

日志5个等级（从高到低）：`CRITICAL`、`ERROR`、`WARNING`、`DEBUG`、`INFO`。设置为`ERROR`，则只显示`CRITICAL`和`ERROR`。其它同理。级别越低，显示的内容越多。

在`setting.py`中设置日志等级。`LOG_LEVEL = 'ERROR'`。

## 实例

* [爬虫实例1](https://github.com/qlqsh/Python-Notes/blob/master/Scrapy/wikiSpider/wikiSpider/spiders/articleSpider2.py)