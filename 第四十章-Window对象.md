Window对象（是全局对象）是所有客户端JS特性和API的主要接入点。表示浏览器的一个窗口或窗体，可以用标识符window来引用。

Window对象的一些属性：

1.指代Location对象的location属性。Location指定当前显示在窗口中的URL，并允许脚本王窗口载入新的URL。

2.引用Document对象的document属性。

Window对象的一个重要属性为document，它引用Document对象（表示显示在窗口中的文档）。

3.Element对象。

4.history引用的是该窗口的History对象

History对象用来把窗口的浏览历史用文档和文档状态列表的形式表示。

js代码封装在onload事件处理程序里。

tips:内容（HTML）和行为（JS）尽量保持分离。

在HTML里嵌入脚本的形式中，有引用外部文件脚本的方法，就是`<script src=""></script>`。这个方法有一个优点就是可以让我们更好的利用缓存。可以让浏览器只缓存一份副本，网络上的任意站点都可以使用。

### HTML中的事件处理程序

为了可交互，js程序必须定义事件处理程序，web浏览器先注册js函数，并在之后调用它作为事件的响应（也就是注册onclick或onmouseover等事件来注册事件处理程序）。

### JavaScript程序的执行

js程序的执行有2个阶段：1.载入文档内容，2.事件驱动阶段（异步）。

下面详细介绍：

1.载入文档内容，并执行`<script>`元素里的代码（内联和外部脚本）。所有js代码都是自上而下的顺序执行。

2.事件驱动阶段的第一个事件是load事件，只是文档已完全载入，并可以操作。

重要的来了：核心js和客户端js都有一个单线程执行模型，脚本和事件处理程序（无论如何）都在同一个时间内只能only执行一个，并且没有并发性。

### 浏览器兼容性 

功能测试：解决不兼容问题的强大技术。

示例：

`  if(element.addEventListener) {`

    `element.addEventListener('keydown', handler, false);`

    `element.addEventListener('keypress', handler, false);`

  `}`

  `else if(element.attachEvent) {`

    `element.attachEvent('keydown', handler);`

    `element.attachEvent('keypress', handler);`

  `}`

  `else {`

    `element.onkeydown = element.onkeypress = handler;`

  `}`
