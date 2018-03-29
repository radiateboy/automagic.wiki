# 简介
AutoMagic 是一个基于WebUI的自动化管理平台。为什么叫AutoMagic呢？因为自动化（Automation）在执行起来的时候是一个很神奇的事情，它可以无人值守的模拟人的操作，就像魔术（Magic）一样。 所以我给她取名叫AutoMagic。

**AutoMagic从其工作分工应该分两部分：**

 1. Web管理平台，它是基于Python Django框架+Mysql开发，主要用来管理自动化测试用例和设计自动化测试场景、存放界面元素标识，通过界面录入存放在数据库中进行管理，它是一个纯粹基于Selenium关键字自动化原件管理平台。

 2. 客户端执行脚本（seleniumkeyword ），AutoMagic的执行效果展示主要靠它来体现，它的执行依附于web平台存储的用例和场景数据，seleniumkeyword可以不需要部署在服务器端，只要它能够连接到服务器端的数据库，部署在任何平台都可以执行。（这样也方便我们做分布式执行测试用例）

## 系统预览
![图片](https://coding.net/api/project/484874/files/3474925/imagePreview)
## 执行日志
![图片](https://coding.net/api/project/484874/files/3474918/imagePreview)