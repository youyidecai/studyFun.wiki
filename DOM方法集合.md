* createElement方法  -创建新的文档节点

`var para = document.createElement("p");`

变量para包含一个指向刚创建出来的p元素的引用。这个p元素虽然已经存在，还不是任何一棵DOM节点数的组成部分，这被成文**文档碎片**，不过它已经向任何其他的节点那样有了自己的DOM属性。

* appendChild方法  -把节点插入某个文档的节点树

`var testdiv = document.getElementById("testdiv")
var para = document.createElement("p");
testdiv.appendChild(para);`

* createTextNode方法  -创建一个文本节点

`var txt = document.createTextNode("Hello World")`

* insertBefore方法  -将一个元素插入到一个现有元素的前面

`parentElement.insertBefore(newElement, targetElement)`

