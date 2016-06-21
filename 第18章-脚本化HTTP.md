超文本传输协议： 规定Web浏览器如何从Web服务器获取文档和向Web服务器提交表单内容，以及Web服务器如何响应这些请求和提交。
浏览器在XMLHttpRequest类上定义它们的HTTP API。



一个HTTP请求由4部分组成：
* HTTP请求方法或“动作”
* 正在请求的URL
* 一个可选的请求头集合，其中可能包含身份验证信息
* 一个可选的请求主体

服务器返回的HTTP响应包含3部分：
* 一个数字和文字组成的状态码，用来显示请求的成功和失败
* 一个响应头集合
* 响应主体

1.使用HTTP API的第一步是实例化XMLHttpRequest对象：

`var request = new XMLHttpRequest();`

2.第二步是调用XMLHttpRequest对象的open()方法去指定这个请求的两个必要部分:方法和URL。

`request.open('GET', \\\\开始一个HTTP GET请求 

"data.csv");          \\\\URL的内容`


### 取得响应 

一个完整的HTTP响应有状态码、响应头集合和响应主体组成。

* status和statusText属性以数字和文本的形式返回HTTP状态码。这些属性保存标准的HTTP值， 像200和‘OK’表示请求成功，404和‘Not Fiund’表示URL不能匹配服务器上的任何资源。

* 使用getReponseHeader()和getAllResponseHeaders()能查询响应头。

* 响应主体可以从reponseText属性中得到文本形式的，从reponseXML属性中得到Document形式的。

因为XMLHttpRequest对象通常异步的被使用，为了在响应准备就绪时得到通知，必须监听XMLHttpRequest对象上的readystatechange事件。

readyState是一个整数，制定了HTTP请求的状态。



