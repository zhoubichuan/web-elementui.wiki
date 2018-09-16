# 1.ajax的10中跨域方式

* 1.降级浏览器的方式

解除浏览器的屏蔽作用

谷歌浏览器： --user-data-dir=C:\MyChromeDevUserData

前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/1.free-fall/index.html)

后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/1.free-fall/server.js)

* 2.cors
服务端开放权限

前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/2.cors/cors.html)

后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/2.cors/server.js)

[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/2.cors/static.js)

* 3.nginx

第三方代理服务器

前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/3.nginx/nginx.html)

后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/3.nginx/server.js)

[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/3.nginx/static.js)

* 4.http-proxy-middleware

* 5.jsonp

利用script标签里src不受跨域限制的原理

前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/5.jsonp/jsonp.html)

后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/5.jsonp/server.js)

* 6.domain

前端代码：[父页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/6.domain/a.html)

[子页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/6.domain/b/b.html)

后端代码：[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/6.domain/static.js)

* 7.name
前端代码：[页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/a.html)

[页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/b.html)

[页面c](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/c.html)

后端代码：[静态服务器1](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/static.1.js)

[静态服务器2](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/static.js)

* 8.hash

前端代码：[页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/a.html)

[页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/b.html)

[页面c](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/c.html)

后端代码：[静态服务器1](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/static.js)

[静态服务器2](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/static.1.js)

* 9.postMessage

前端代码：[父页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/9.postMessage/a.html)

[子页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/9.postMessage/b/b.html)

后端代码：[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/9.postMessage/static.js)

h5新特性

* 10.websocket

前端代码：[父页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/10.webSocket/a.html)

[子页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/10.webSocket/b/b.html)

后端代码：[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/10.webSocket/static.js)
