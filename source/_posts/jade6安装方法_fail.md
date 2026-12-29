---
title: jade安装（注册表导入失败）无法使用
date: 2021-11-25 00:09:37
tags: jade 6
categories: nothing
---

# Jade 6安装方法

## 更改兼容性

点击exe先进行下载，然后找到jade6.exe将兼容性改为Windows 7。



## 安装缺失控件

comdlg32.ocx

MSCOMCT2.OCX

MSCOMCTL.OCX

THREED32.OCX

将这几个控件和批处理程序移动到**C:\Windows\SysWOW64\**

然后运行一下批处理程序，即可。



## PS：

文件在Onedrive上有备份。



安装后由于注册表导入的用户名一直出错，导致pdf卡片无法导入，放弃该版本下载，改用其他下载。



