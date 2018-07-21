* 1 ===代表完全等于，意味着连指和类型都是相等的
* 2 ！==只要有一个不同就是不一样
* 3 var null, 此时null被当成变量；但是undefined无论何时都不会当成对象* 
* 4 undefined指的是最开始赋初值，而null是对变量清空
* 5 typeof是用来检测数据类型的,[,,]表示数组，{x:,y:}表示对象，如果用null清空对象，则值为null，类型为对象；undefined的话，值和类型都为undefined
* 6 检测是否为某个属性，return varName.constructor.toString().indexof("varType")>-1;
* 7 String(11+1),将“11+1”表达式转换成字符串
* 8 Number这种类型有几个函数能转成顶点数
* 9 “5”+1返回“51”，但是“5”-1返回4
*10 类型转换时候字符串，数值型和布尔型是不一样的，很难记，用的时候百度
*11 正则表达式为了让子串匹配，具体查资料 
*12 generator和yield两个的用法是， function * fun(){body} 调用的时候，var g=fun();e.next();
 body 里边会有数组或其他，以及yield，然后每次调用的时候遇到yield停止，返回之前的东西，然后done=false,直到没有了返回true，https://blog.csdn.net/yiifaa/article/details/77872086这个blog的yield写的很好
https://www.cnblogs.com/pigtail/p/3447660.html这一篇写的就很高深，之后学习呗
*13 for of遍历元素或者利用键名遍历有键值对的对象， for in 遍历数组索引，而且不一定按顺序，不能是数字字符串
*14 回调函数，以参数形式传递给另一个函数的函数
