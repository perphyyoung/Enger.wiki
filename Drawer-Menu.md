# 抽屉菜单介绍
先上图：

![Drawer](https://github.com/perphyyoung/Enger/raw/master/src/main/res/drawable/drawer.jpg)
## 头部区
* 头像区：使用CircleImageView显示为圆形（与标准保持一致哈），点击后会让用户选择一张图片作为头像，然后使用picasso加载到对应区域，并且保存到SharedPreference中，下次打开后还在哟（如果图片位置没变的话）。
* 用户姓名区及邮件区：可以在Settins中设置
* 月亮区：点击后可以实现部分的夜晚模式，再次点击后恢复到日间模式

## 界面区
* Dictionaries: 管理词典界面
* Notes： 查看及管理笔记界面
* Review： 复习界面
* Stars： 收藏界面，目前包括三大部分，即笔记（Notes），复习用的单词（Words）和每日一句（Daily）

## 功能区
* Settings：设置界面
* Tutorial：引导界面（即初次使用时出现的界面）
* About： 项目的图标，名称，以及对应的GitHub地址
* Quit： 退出本应用