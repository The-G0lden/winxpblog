
# 引言

之前就已经在做题的时候就已经遇到过 XSS 这种类型漏洞，但是太蠢，也没接触过 html 这种东西，一直没整
今天我们就来整理一下这个 XSS


参考文献: [What is cross-site scripting (XSS) and how to prevent it? | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting)
[XSS漏洞的原理&利用&防御 - shinianyunyan - 博客园](https://www.cnblogs.com/priv/p/19295773)

# 什么是 XSS

`XSS (Cross Site Scripting)` 攻击全称跨站脚本攻击，是为不和层叠样式表 `(Cascading Style Sheets, CSS) `的缩写混淆，故将跨站脚本攻击缩写为 `XSS`

`XSS` 是一种经常出现在 `Web` 应用中的计算机安全漏洞，它允许恶意 `Web` 用户将代码植入到提供给其它用户使用的页面中，用于窃取用户数据、cookie 等

`XSS` 是让目标站点把你的代码当成网站自己的一部分来执行。所有 XSS 都依赖网站做两件事：接收了攻击者可能构造过的输入，以及把这个输入放进页面时没有做消毒，即没有确保它不会被当作 `JavaScript` 执行

> Reflected XSS exploits (Type 1) occur when an attacker causes a victim to supply dangerous content to a vulnerable web application, which is then reflected back to the victim and executed by the web browser. The most common mechanism for delivering malicious content is to include it as a parameter in a URL that is posted publicly or e-mailed directly to the victim.

中文要点是：反射型是 Type 1，攻击者让受害者自己把危险内容交给应用，应用再把它反射回受害者，由浏览器执行；投递方式是 URL 参数，把这些 URL 贴到公开场合，或者直接发邮件给受害者。存储型是 Type 2，DOM 型是 Type 0



以反射型 XSS 为例，原理图如下


![](assets/XSS/file-20261124204017674.png)

用我自己的博客文件，我做了以下示例

![](assets/XSS/file-20261124204258635.png)

第一句起了作用，但第二句不起作用
对于 md 文件的读取，在 `note.js` 里是这样写的
```js
..
    container.innerHTML = marked.parse(text ,{ breaks: true });
..
```
我 CDN 了个读取 Md 文件的插件

`innerHTML` 干的事是「把字符串解析成节点摆进去」，这条通道对 `<script>` 明确不启动
也就是说理论上两条都能起作用，但 `<script` 被 `innerHTML` 按住了

**XSS 根据效果不同主要分为三种类型**
反射型 XSS，存储型 XSS，DOM 型 XSS

# 反射型 XSS

**反射型：你送进去的东西，在这一次的响应里被原样吐了回来，于是被当成代码执行了**

**最小形态**：`/search?q=xxx`，页面上显示「没有找到 xxx」。那个 xxx 被原样写回页面的位置，就是能塞东西的地方。

**判据**：那段字有没有被原样写进 HTML

反射型 XSS 的 Payload 如下：

```HTML
<script>alert(1)</script>
```

[Lab: Reflected XSS into HTML context with nothing encoded | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)
BP 有关于反射型 XSS 的靶场，可以去试试

[Lab: Reflected XSS into attribute with angle brackets HTML-encoded | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-attribute-angle-brackets-html-encoded)
这份是进阶版本，意图区分造新标签跟事件属性
payload 是
```html
" autofocus onfocus = "alert(1)
```


# DOM 型 XSS

我自己写了份 html 文件来尝试

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
    </head>
    <body>
        <div id ="out">
        </div>
        <script>
            let q = new URLSearchParams(location.search).get('q');
            let q2 = decodeURIComponent(q);
            document.querySelector('#out').innerHTML = q2;
        </script>
    </body>
</html>
```

Payload 实验:
```
?q=<b>粗体</b>
?q=<img src=x onerror=alert(1)>
?q=<svg onload=alert(1)>
?q=<script>alert(2)</script>
```

一\~三都正常
四不显示

跟我们之前遇到 `innerhtml` 不执行 `script` 的说法相照应
属于 **DOM 型**：客户端脚本从不可信来源取值、又写回 DOM。而反射型（Type 1）的定义里明确要求：**服务端把这些内容拼进响应，再发回给受害者**


基于 DOM 的 XSS 漏洞通常出现在 JavaScript 从可攻击的来源（如 URL）获取数据，并将其传递到支持动态代码执行的接收器时，这使攻击者能够执行恶意 JavaScript，通常可以劫持其他用户的账户

要在 HTML 汇中测试 DOM XSS，请在源代码中放置一个随机的字母数字字符串 例如 ，然后使用开发工具检查 HTML，找出字符串出现的位置。请注意，浏览器的“查看源代码”选项无法用于 DOM XSS 测试，因为它不会考虑 JavaScript 对 HTML 所做的更改。在 Chrome 的开发者工具中，你可以使用（或在 macOS 上）搜索 DOM 中的字符串。`location.search``Control+F``Command+F`

对于 DOM 中字符串出现的每个位置，你需要识别上下文。基于这个背景，你需要细化你的输入，看看它是如何被处理的。例如，如果你的字符串出现在一个双引号属性中，就尝试在字符串中注入双引号，看看能否跳出该属性。


> **edge 浏览器不会对注入进行URL 编码，其他例如火狐以及 google 会**

## 用 DOM Invader 测试 DOM XSS

在实际环境中识别并利用 DOM XSS 可能是一个繁琐的过程，通常需要你手动翻查复杂且缩小的 JavaScript。不过，如果你使用 Burp 的浏览器，可以利用其内置的 DOM Invader 扩展，它会帮你完成大量繁琐的工作。

## dom 型实验室

这里有一份专门的实验室
[Lab: DOM XSS in document.write sink using source location.search | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)


payload 是
```
" onload=alert(1) "
```

前后两个引号是为了闭合源码的引号
`onload` 是在图片加载成功时候进行 `alert(1)`

[Lab: DOM XSS in innerHTML sink using source location.search | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink)

这关用的是 `innerhtml`，源码里，它是按照一份 `id` 来找并填入数据
因为是 `innerhtml` 所以我们用不了 `scriipt`
转而可以试试事件属性


```
<svg onload=alert(1)>
<img src=x onerror=alert(1)>
```

两个 payload 都可以 solve

[Lab: DOM XSS in document.write sink using source location.search inside a select element | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink-inside-select-element)

payload
```
&storeId=</select><svg%20onload=alert(1)>
```

这题可能会找不到输入的点，但你去点开一份商品后就可以找到

![](assets/XSS/file-20261128142819847.png)

**这商品，物超所值**


## 第三方

#### Query 中的 DOM XSS

如果正在使用像 jQuery 这样的 JavaScript 库，请留意那些可能更改页面上 DOM 元素的 sink。例如，jQuery 函数可以更改 DOM 元素的属性。如果数据是从用户控制的源（如 URL）读取的，然后传递给函数，那么可能可以操作发送的值以导致 XSS。

`href` 不是“引用一个 JS”，它是**地址**，浏览器看的是这个地址的**协议**。如果是 `http://`，就跳转；如果是 `javascript:`，就把冒号后面那一段当作代码执行

![](assets/XSS/file-20261128151001915.png)


再这个 feedback 页面寻找源码

`.attr("href", 结果)`：给元素设置 `href` 属性
`$('#backLink')` 则是选中 id 为 `backLink` 的那个元素
`$` 是 jQuery 的函数名，库作者故意起得这么短；它最常见的用法就是：你把选择器字符串交给它，它返回匹配到的元素
`'#backLink'` 是 CSS 选择器语法：`#` 表示 id，所以整句意思是“id 等于 `backLink` 的那个元素”。同理，`.xxx` 找 class，`div` 找标签名。


它跟 `document.getElementById('backLink')` 干的是同一件事，只不过用 jquery 可以进行更多的操作


在 `?returnPath=` 后
加
```
javascript:alert(1)
```



# 存储型 XSS


存储的跨站脚本（也称为二阶或持久 XSS）是指应用程序从不受信任的来源接收数据，并在后续 HTTP 响应中以不安全的方式包含这些数据时产生的

假设一个网站允许用户在博客文章下提交评论，这些评论会显示给其他用户。用户通过类似 HTTP 请求提交评论：

```HTTP
POST /post/comment HTTP/1.1 Host: vulnerable-website.com Content-Length: 100 postId=3&comment=This+post+was+extremely+helpful.&name=Carlos+Montoya&email=carlos%40normal-user.net
```

在提交此评论后，访问该博客文章的用户将在申请回复中收到以下内容：

`<p>This post was extremely helpful.</p>`

假设应用程序不对数据进行其他处理，攻击者可能会提交如下恶意评论：

`<script>/* Bad stuff here... */</script>`

在攻击者的请求中，这条评论会被 URL 编码为：

`comment=%3Cscript%3E%2F*%2BBad%2Bstuff%2Bhere...%2B*%2F%3C%2Fscript%3E`

任何访问该博客文章的用户现在都会在应用程序的回复中收到以下内容：

`<p><script>/* Bad stuff here... */</script></p>`

攻击者提供的脚本随后会在受害者用户的浏览器中执行，以配合其与应用程序的会话情境。


[Lab: Stored XSS into HTML context with nothing encoded | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)

payload

```
<script>alert(1)</script>
```

在 comment 中提交


[Lab: Stored DOM XSS | Web Security Academy](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-dom-xss-stored)

这题的源码部分有替换，但它只进行了一次替换，所以可以写成这样的 payload

```
<<img src=x onerror=alert(1)>>
```

