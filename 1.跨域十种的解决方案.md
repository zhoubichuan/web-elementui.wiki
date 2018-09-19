### 1.ajax的10中跨域方式

**什么是域？**

域，本义是指范围：领域，地域，区域

每个网站都有自己的域名：例如：www.baidu.com

主域名可以解析出二级域名，例如：map.baidu.com

二级域名与主域名是两个独立的域，每个域有自己单独的领域空间

不同域之间不可以互相操作Dom，发送请求获取数据，以及互相操作Cookie

所以很多项目都把自己的前端和后端项目部署到同一域名下

但是随着项目的发展，你需要对静态资源做合理的优化，需要对后台接口服务化，来实现较高的复用性

这样的场景下，就需要在a域下引用b域的js，img，css等静态资源，以及在a域下调用b域的接口获取数据。

相信你绝对遇到过这样的现象：跨域引用静态文件时没有一点问题，但是跨域发送请求时却总是异常。

为什么呢？这就涉及到同源策略了

**同源策略**

同源策略是web应用的一个重要的安全策略。它也是web浏览器最核心最基本的安全策略。

同源策略可以防止恶意脚本访问另一个网页的敏感数据。

同源策略指的是：协议、域名、端口全部相同的网页

**跨域请求：**

**1.允许跨域写操作**

例如连接，重定向以及表单提交，由a页面点击a标签跳转到b页面，那么浏览器允许b页面数据覆盖a页面原有的数据。重定向以及表单提交都会有这样的效果。

**2.不允许跨域读操作**

但可以通过内嵌资源巧妙的进行读取访问，例如可以读取嵌入图片的高度和宽度，调用内嵌脚本的方法。a源不能获取b源下任何信息。可以将b源下的资源嵌入当前源进行读取。

**3、允许跨域资源嵌入**

1.<script>标签嵌入跨域js脚本。当前域的语法错误信息只能在同域脚本中捕捉到，在嵌入的跨域脚本中是获取不到的

2.<link>标签嵌入跨域css文件

3.<img>标签嵌入跨域图片文件

4.<video>和<audio>嵌入多媒体资源

5.<object>,<embed>和<applet>等插件的嵌入

6.@font-face等引入的字体。视浏览器而定，一些浏览器允许跨域字体，一些只允许同源字体。

7."<frame>"和"<iframe>"载入的任何资源。站点可以使用X-Frame-Options消息头来阻止这种形式的跨域交互


**1. 降级浏览器的方式**

   解除浏览器的屏蔽作用

   谷歌浏览器： --user-data-dir=C:\MyChromeDevUserData

   前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/1.free-fall/index.html)

   后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/1.free-fall/server.js)

**2. cors**

   服务端开放权限

   前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/2.cors/cors.html)

   后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/2.cors/server.js)

   [静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/2.cors/static.js)

**3. nginx**

   第三方代理服务器

   前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/3.nginx/nginx.html)

   后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/3.nginx/server.js)

   [静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/3.nginx/static.js)

**4. http-proxy-middleware**

**5. jsonp**

   利用script标签里src不受跨域限制的原理

   前端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/5.jsonp/jsonp.html)

   后端代码：[点击查看](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/5.jsonp/server.js)

**6. domain**

   前端代码：[父页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/6.domain/a.html)

   [子页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/6.domain/b/b.html)

   后端代码：[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/6.domain/static.js)

**7. name**

http://localhost:3000/a.html

想要拿取

http://localhost:4000/c.html上的数据

启动静态服务器1：http://localhost:3000

启动静态服务器2：http://localhost:4000

   前端代码：[页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/a.html)

   [页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/b.html)

   [页面c](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/c.html)

   后端代码：[静态服务器1](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/static.1.js)

   [静态服务器2](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/7.name/static.js)

**8. hash**

   前端代码：[页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/a.html)

   [页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/b.html)

   [页面c](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/c.html)

   后端代码：[静态服务器1](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/static.js)

   [静态服务器2](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/8.hash/static.1.js)

*** 9. postMessage**

   h5新特性
   前端代码：[父页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/9.postMessage/a.html)

   [子页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/9.postMessage/b/b.html)

   后端代码：[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/9.postMessage/static.js)



**10. websocket**

   前端代码：[父页面a](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/10.webSocket/a.html)

   [子页面b](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/10.webSocket/b/b.html)

   后端代码：[静态服务器](https://github.com/huipaodejitui/ajax/blob/master/1.cross-domain/10.webSocket/static.js)
