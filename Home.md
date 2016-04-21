# Welcome to the Enger wiki!

# 概述
本应用主体为一个词典，选择[StarDict](http://www.stardict.org/)作为标准词典，同时支持创建自定义词典。

**说明**：
* 在开发中，本来将 *笔记* 和 *自定义词典* 分别设计，但越做越发现它们的功能相似，于是偷个懒，将二者“有机结合”。最后的实现结果是，用户可以在主界面中直接搜索自定义词典，如果自定义词典中有对应词条的话，结果会和标准词典的显示效果相同；如果没有的话，可以自己添加，然后回到上一场景。
* 本应用中内置了[牛津简明英汉袖珍辞典](http://download.huzheng.org/zh_CN/stardict-oxfordjm-ec-2.4.2.tar.bz2)
* 我同时上传了两本个人认为比较 *耐用* 的词典（[Oxford Advanced Learner's Dictionary][oald]，及[牛津英汉双解美化版][oxford]），可以在 Enger 文件夹中 dic 目录下找到，更多支持的词典请到 http://download.huzheng.org/ 下载
* 词典安装方式：安装程序后，会在**内置**存储根目录下生成 Enger 文件夹，词典需要解压到 dic 目录下，详情请参照 Enger.zip 解压后的目录结构（当前必须的文件有 *.dict, *.idx, *.ifo）
* Enger 文件夹中 note 目录下的 example.json 是一个示意的笔记文件，可以在 Note 界面通过 Import Note 导入

[oald]: http://download.huzheng.org/dict.org/stardict-oald-2.4.2.tar.bz2
[oxford]: http://download.huzheng.org/zh_CN/stardict-oxford-gb-formated-2.4.2.tar.bz2