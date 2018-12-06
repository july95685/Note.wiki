Welcome to the Note wiki!
addEventListener 接收的第三个参数为指定事件是否在捕获或冒泡阶段执行
默认为false 指事件句柄在冒泡阶段执行
那么问题来了原生事件的过程是先冒泡还是先捕获 （先捕获，后冒泡）
react中，冒泡的时候，冒泡到body层，再执行事件
原生中，先执行事件，然后再网上冒泡
这是因为啥呢 关于react的事件

在react中，不能使用返回false的方式阻止默认事件，必须明确使用preventDefault

这里的e.stopPropagation就是阻止react的冒泡事件
那么 e.nativeEvent.stopPropagation()是啥呢
它是阻止原生的事件冒泡，说白了就是在body => document时杀掉
但我们使用时往往被其他监听影响
e.nativeEvent.stopImmediatePropagation
stopImmediatePropagation可以让事件立即停止，如果有事件绑定到了document上，辣么就需要用到他来阻止body => document上的冒泡
但这些都是对原生的事件来说的