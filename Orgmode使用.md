* orgmode
** 快捷键
| 快捷键            | 功能                |
|-------------------+---------------------|
| C-i               | 展开imenu目录       |
| C-c ~             | 在org中使用table.el |
| ｜-<TaB>          | 可以生成分割栏      |
|                   |                     |
|-------------------+---------------------|
| latex预览         |                     |
| 首先 $数学公式$   |                     |
| <C-c> <C-x> <C-l> | latex预览           |
|                   |                     |

** 图片
#+begin_src org
#+attr_html: :width 100px
#+attr_latex: :width 100px
#+ATTR_ORG: :width 10%
#+BEGIN_SRC
[[图片路径]]
#+END_SRC
#+end_src

在GUI模式下
| 快捷键          | 功能     |
|-----------------+----------|
| <C-c><C-x><C-v> | 显示图片 |

** 画图
*** ditaa
[[https://www.bilibili.com/video/BV1oJ411Y7af][Poor Man's UML Emacs Artist Mode and Ditaa Demo]]
[[https://orgmode.org/worg/org-contrib/babel/languages/ob-doc-ditaa.html][Ditaa Code Blocks in Org]]

*** graphviz/dot

** 执行代码
#+BEGIN_SRC org
*** 执行emace-lisp
#+begin_src emacs-lisp
(message "Hello YBX")
#+end_src

*** 执行C语言
#+BEGIN_SRC C
  printf("Hello world\n");
#+END_SRC

*** 执行python
**** 返回值的形式
#+begin_src python
  def my_sum(r):
    sum = 0
    for i in range(r):
      sum +=i
    return sum

  return my_sum(100)
#+end_src

#+RESULTS:
: 4950

**** 输出结果
#+BEGIN_SRC python :results output
from time import time
s = time() #以浮点数形式返回当前时间
print(s )
#+END_SRC

#+RESULTS:
: 1679150218.093725

#+END_SRC

** 导出
*** 导出pdf的配置
#+BEGIN_SRC org
#+STARTUP:overview ::启动时默认显示overview级别
# 导出pdf的设置
#+LATEX_COMPILER: xelatex
#+LATEX_CLASS: article
#+LATEX_CLASS_OPTIONS: [a4paper, 12pt]
#+LATEX_HEADER: \usepackage{xeCJK}
#+LATEX_HEADER: \setCJKmainfont{SimSun}
#+END_SRC