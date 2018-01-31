Python Shell 交互环境。非常强大、便利、直观。

## 初始配置
`brew install ipython` 安装
`ipython` 当前目录启动ipython。
`ipython -pylab` Pylab模式启动IPython，可以绘制图片。 

## 

## 键盘命令
| 命令             | 描述 |
| ----            | --- |
| Ctrl-P          | 后向搜索命令 |
| Ctrl-N          | 前向搜索命令 |
| Ctrl-R          | 执行读取的反向历史搜索(部分匹配) |
| Ctrl-Shift-v    | 从剪贴板粘贴文本 |
| Ctrl-C          | 中止当前正在执行的代码 |
| Ctrl-A          | 将光标移动到行首 |
| Ctrl-E          | 将光标移动到行尾 |
| Ctrl-K          | 删除从光标开始至行尾的文本 |
| Ctrl-U          | 清除当前行的所有文本 |
| Ctrl-F          | 将光标向前移动一个字符 |
| Ctrl-b          | 将光标向后移动一个字符 |
| Ctrl-L          | 清屏 |



## 配置
`!ipython profile create` 建立默认配置文件。
`.ipython > profile_default > ipython_config.py` 默认配置文件位置。

### 配置第三方
`pip3 install line-profiler` IPython扩展，可以对一个或多个函数进行逐行性能分析。
`c.TerminalIPythonApp.extensions = ['line_profiler']` 配置IPython第三方类库。


## jupyter notebook