# MacBook如何删除"CloudApp"？

## 背景

昨日使用Mardown记录一些操作电脑的方法，碰到图片插入不太会，于是上网找了一篇介绍Markdown的文章[《Markdown——入门指南》](http://www.jianshu.com/p/1e402922ee32/)，作者Te_Lee，文章写得不错，但这里无暇细评，主要想说明参照其推荐的上传图片获取url的工具（如下图），尝试了CloudApp，不好用，之后删除的故事。

<img src="https://d.pr/i/8hWLRZ+" width="30%" height="30%" />

## CloudApp的障

尝试了几种工具，决定使用[droplr](https://droplr.com)，然后删除**CloudApp**。一般软件很好删除，比如，从**Finder**下找到应用程序文件夹，将相关应用程序移到废纸篓即可；或从**LaunchPad**长按对应软件的图标(类似手机App的删除模式)，看到“X”后点击删除。

但是，删除**CloudApp**时，遇到障碍，系统提示，“不能将cloudapp移入废纸篓，因为它已打开”。原因是**CloudApp**每次开机自动运行，这样，需要强力删除。

## 强力删除**CloudApp**的方法
1. 上网搜索“不能将cloudapp移入废纸篓，因为它已打开”；
2. 发现毛毛虫羽的一篇简书[《MAC不能将项目移到废纸篓 因为它已打开》](http://www.jianshu.com/p/298423e58577)几乎完美地回答了这个问题。
3. 按照说明：

第一步，在 **Launchpad** 找到 **其他** ：
第二步，点击 **其他** ，找到 **活动监视器** ；
第三步，选择 **活动监视器** 里不要的程序，如此处的 **CloudApp**，点击左上角的 **x** ，关闭进程；

<img src="https://d.pr/i/irSa1M+" width="50%" height="50%" />

第四步，恢复正常删除程序，或在 **Finder** 状态下，或在 **LaunchPad** 状态下。

## 遗留问题
1. droplr如何截取LaunchPad的画面？此处不会，故减少了截图；
2. 如何顺畅地使用google.com进行搜索，还在寻找中...