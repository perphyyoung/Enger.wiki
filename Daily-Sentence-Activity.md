# 每日一句界面
![daily](https://github.com/perphyyoung/Enger/raw/master/src/main/res/drawable/daily.jpg "daily")

* 说明：每日一句数据源为[金山词霸](http://open.iciba.com/?c=api)
* 工具栏
  + 标题：日期
  + 重载图标：用于改变网络情况时手动刷新
  + 加号图标：添加到note，标题格式：day_yyyy-MM-dd，内容：英文原文 + `\n` + 对应翻译
* 主体部分
  + 图片，感谢[picasso](https://github.com/square/picasso)
  + 英文原文
  + 对应翻译
  + 分享按钮 :disappointed_relieved: 
  + Star按钮：添加到 Stars -> Daily，可以在以后查看
  + 喇叭按钮：英文的发音（仅限在联网状态下的初次加载，有待改进）
* 词霸小编当天的评论

## 分情况加载
因为加载每日一句需要耗费浏览，因此在一开始就考虑了联网情况
* 无网络状态：会以SnackBar的形式提醒无网络连接，点击后可以调转至系统的网络设置界面
* WIFI状态：直接加载
* 移动网络状态：
  + WiFi Only 启用时，需要在设置中禁用后才可以继续加载
  + WiFi Only 禁用时，会弹出对话框提醒正在使用移动网络加载，点击 *Continue* 后会正常加载
* **说明**：在正常加载后，会将界面上的元素保存在 note/ 目录下，以便当天再次回到该页面时直接在本地加载

## TODO
* 加载之前日期的 sentence
* 发音的完善