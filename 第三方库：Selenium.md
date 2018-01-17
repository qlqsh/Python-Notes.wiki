在`Python`里用`Selenium`执行`JavaScript`。

# 常用导入
* `from selenium import webdriver` 驱动。
* `from selenium.webdriver.remote.webelement import WebElement` 代表一个DOM元素。
* `from selenium.webdriver import ActionChains` 自动化低级别交互操作。比如：鼠标移动、鼠标按钮动作、按键（键盘）操作、上下文菜单交互。
* `from selenium.webdriver.common.by import By` 定位策略。
* `from selenium.webdriver.support.ui import WebDriverWait` 驱动等待。
* `from selenium.webdriver import expected_conditions as EC` 预期的条件。

# 常用方法

## webdriver方法
* `driver = webdriver.PhantomJS(executable_path='PhantomJS地址安装')` 初始化驱动。
* `driver.get("http://xxx")` 获取网站页面。
* `driver.find_element_by_id('content')` 获取`id='content'`的元素。如果是`elements`则是同样特征的多个元素。
* `driver.find_element_by_id('content').text` 获取`id='content'`的元素的文本。
* `driver.find_element_by_css_selector("#content")` 获取`css`里名称是`#content`的元素。
* `driver.find_element_by_tag_name("div")` 获取标签名称是`div`的元素。
* `driver.page_source` 源码字符串。html页面。
* `driver.close()` 关闭驱动。
* `driver.implicitly_wait(n)` 等待n秒
* `driver.get_cookies()` 获取cookies
* `driver.delete_all_cookies()` 删除所有cookies
* `driver.add_cookie(cookie)` 添加cookies
* `driver.get_screenshot_as_file(path)` 获取截屏到指定路径
* `driver.switch_to.frame("")` 去到指定iframe

## element方法

## ActionChains方法
* `actions = ActionChains(driver)` 交互动作。
* `actions.drag_and_drop()` 拖动动作
* `actions.perform()` 执行

## By方法
* `By.ID` 定位`ID`
* `By.CLASS_NAME` 定位`class`
* `By.CSS_SELECTOR` 通过CSS的`class(#idName)`、`id(.className)`、`tag(tagName)`属性查找元素。
* `By.LINK_TEXT` 通过链接文字查找。比如：`(By.LINK_TEXT, "Next")`，链接文字是`Next`的链接。
* `By.PARTIAL_LINK_TEXT` 与`LINK_TEXT`类似，只是通过部分链接文字来查找。
* `By.NAME` 标签的`name`属性查找。
* `By.TAG_NAME` 通过标签名称查找。
* `By.XPATH` 通过XPath表达式匹配。
> 1. 根节点和非根节点
> * `/div` 选择`div`节点，只有当它是文档的根节点时
> * `//div` 选择文档中所有的`div`节点（包括非根节点）
> 2. 通过属性选择节点
> * `//@href` 选择带`href`属性的所有节点
> * `//a[@href='http://google.com]` 选择页面中所有指向Google网站的链接
> 3. 通过位置选择节点
> * `//a[3]` 选择文档中的第三个链接
> * `//table[last()]` 选择文档中的最后一个表
> * `//a[position() < 3]` 选择文档中的前三个链接
> 4. 星号（*）匹配任意字符或节点，可以在不同条件下使用
> * `//table/tr/*` 选择所有表格行`tr`标签的所有的子节点
> * `//div[@*]` 选择带人意属性的所有`div`标签

* `WebDriverWait(driver, 10).until(EC.presence_of_element_located((By.ID, "loadedButton")))` 等待10秒，直到出现`ID`是`loadedButton`的按钮。
* `element.click()` 点击网页元素
* `element.click_and_hold()` 点击并按住网页元素
* `element.release()` 释放
* `element.double_click()` 双击网页元素
* `element.send_keys_to_element(string)` 字符串发送给网页元素（比如：字段）。


# 实例
* [等待页面完全加载](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_1.py)
* [通过检查某个元素是否存在，以确定页面是否已完全加载](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_2.py)
* [重定向页面获取](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_3.py)
* [设置cookies](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_4.py)
* [爬虫陷阱](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_5.py)
* [操作HTML页面元素（提交表单）](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_6.py)
* [截屏](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_7.py)
* [拖动操作](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_8.py)
* [拖动操作测试](https://github.com/qlqsh/Python-Notes/blob/master/Selenium/selenium_test_9.py)
* [注册、自动识别验证码](https://github.com/qlqsh/Python-Notes/blob/master/other/tesseract_test_3.py)

# 常用驱动
## phantomjs（没有GUI的浏览器）
* 安装 `brew install phantoms`
* 使用 `webdriver.PhantomJS(executable_path="/usr/local/Cellar/phantomjs/2.1.1/bin/phantomjs")`

## Safari（Mac系统自带浏览器）
* 使用（需要Safari设置“允许远程自动化”） `webdriver.Safari()`
* [可以使用Safari插件方式运行](http://blog.csdn.net/youxiansanren/article/details/48624709)