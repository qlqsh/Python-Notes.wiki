Python Shell 交互环境。非常强大、便利、直观。

## 初始配置
* `brew install ipython` 安装
* `ipython` 当前目录启动ipython。
* `ipython -pylab` Pylab模式启动IPython，可以绘制图片。 

## IPython辅助（Tab键）
* `an<Tab>` 文件自动完成
* `b.<Tab>` 内置函数列表
* `b?` 显示通用信息
* `b??` 显示源代码
* `np.*load*?` 通配符匹配。>>> np.load np.loads ...
* `!变量名` 当前变量信息。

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

## 常用IPython魔术命令
| 魔术命令 | 描述 |
| ------- | --- |
| %quickref           | 显示IPython的快速参考。 |
| %magic              | 显示所有魔术命令的详细文档。 |
| %debug              | 从最新的异常跟踪的底部进入交互式调试器。 |
| %hist               | 打印命令的输入(可选输出)历史。 |
| %pdb                | 在异常发生后自动进入调试器。 |
| %paste              | 执行剪贴板中的Python代码。 |
| %cpaste             | 打开一个特殊提示符以便手工粘贴待执行的Python代码。 |
| %reset              | 删除interactive命名空间中的全部变量/名称。 |
| %page OBJECT        | 通过分页器打印输出OBJECT。 |
| %run script.py      | 在IPython中执行一个Python脚本文件。 |
| %prun statement     | 通过cProfile执行statement，并打印分析器的输出结果。 |
| %time statement     | 报告statement的执行时间。 |
| %timeit statement   | 多次执行statement以计算系综平均执行时间。对那些执行时间非常小的代码很有用。 |
| %who %who_ls %whos  | 显示interactive命名空间中定义的变量，信息级别/冗余度可变。 |
| %xdel variable      | 删除variable，并尝试清除其在IPython中的对象上的一切引用。 |

* `%python3 -m cProfile -s cumulative xxx.py` 计算整个程序各函数的执行时间。
* `%prun %run -p` 分析任意代码块的性能。
* `%lprun -f add_and_sum add_and_sum(x, y)` 逐行分析。
> `%prun(cProfile)`做“宏观的”性能分析。`%lprun(line_profiler)`做“微观的”性能分析。

## 跟系统相关的IPython魔术命令
| 魔术命令 | 描述 |
| ------- | --- |
| !cmd                    | 在系统shell中执行cmd。 |
| output=!cmd args        | 执行cmd，并将stdout存放在output中。 |
| %alias alias_name cmd   | 为系统shell命令定义别名。 |
| %bookmark               | 使用IPython的目录书签系统。 |
| %cd directory           | 将系统工作目录更改为directory。 |
| %pwd                    | 返回系统的当前工作目录。 |
| %pushd directory        | 将当前目录入栈，并转向目标目录。 |
| %popd                   | 弹出栈顶目录，并转向该目录。 |
| %dirs                   | 返回一个含有当前目录栈的列表。 |
| %dhist                  | 打印目录访问历史。 |
| %env                    | 以dict形式返回系统环境变量。 |

## IPython调试器（ipdb）命令
| 命令 | 描述 |
| --- | --- |
| h(elp)                      | 显示命令列表。 |
| help command                | 显示command的文档。 |
| c(ontinue)                  | 恢复程序的执行。 |
| q(uit)                      | 退出调试器，不再执行任何代码。 |
| b(reak) number              | 在当前文件的第number行设置一个断点。 |
| b path/to/file.py:number    | 在指定文件的第number行设置一个断点。 |
| s(tep)                      | 单步进入函数调用。 |
| n(ext)                      | 执行当前行，并前进到当前级别的下一行。 |
| u(p)/d(own)                 | 在函数调用栈中向上或向下移动。 |
| a(rgs)                      | 显示当前函数的参数。 |
| debug statement             | 在新的（递归）调试器中调用语句statement。 |
| l(ist) statement            | 显示当前行，以及当前栈级别上的上下文参考代码。 |
| w(here)                     | 打印当前位置的完整栈跟踪（包括上下文参考代码）。 |

## 配置
* `!ipython profile create` 建立默认配置文件。
* `.ipython > profile_default > ipython_config.py` 默认配置文件位置。

### 配置第三方
* `pip3 install line-profiler` IPython扩展，可以对一个或多个函数进行逐行性能分析。
* `c.TerminalIPythonApp.extensions = ['line_profiler']` 配置IPython第三方类库。

## jupyter notebook（交互式笔记本）
* `sudo pip3 install jupyter` 安装
* `jupyter notebook` 启动