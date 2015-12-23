# JSHINT

## 简介
Grunt 发现错误和潜在问题的社区驱动的工具


## .jshintrc 文件
|Code|Value|Desc|
|----|:---:|----|
|bitwise|boolean|禁用位运算符，位运算符在 JavaScript 中使用较少，经常是把 && 错输成 &|
|node|boolean|NodeJS中定义全局变量,并带有警告提示,但该提示不会出现在use strict中|
|devel|boolean|定义用于调试的全局变量console,alert|
|browser|boolean|预定义全局变量 document,navigator,FileReader 等|
|curly|boolean|循环或者条件语句必须使用花括号包围|
|eqeqeq|boolean|强制使用三等号|
|es3|boolean|兼容低级浏览器 IE 6/7/8/9|
|indent|boolean|代码缩进|
|latedef|'nofunc'|禁止定义之前使用变量，忽略 function 函数声明|

API : http://jshint.com/docs/options/

http://www.tuicool.com/articles/AzIRviR

use strict : JavaScript严谨模式 (http://ourjs.com/detail/52f572bf4534c0d806000024)
***


## Grunt
command : jshint