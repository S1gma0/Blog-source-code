---
title: GET&POST请求
date: 2021-12-05 20:46:39
tags: [Web,HTTP协议,请求方式]
categories: CTF
---

# GET请求

使用GET方式提交一个名为a，值为1的变量。

```
GET /?a=1 HTTP/1.1
```



# POST请求

使用POST方式提交一个名为b，值为2的变量。

将请求方式改为POST，然后将下列代码写在最后

```
Content-Type: application/x-www-form-urlencoded
```

然后**空一行**输入需要提交的变量

例如：

```
Content-Type: application/x-www-form-urlencoded

b=2
```



