# 复习界面
![review](https://github.com/perphyyoung/Enger/raw/master/src/main/res/drawable/review.jpg "review")

主要包含2个标签页

1. 真正的复习界面
  * 进度条：用于显示此次的复习进度
  * 数字区：格式为（记住的个数/已复习的个数/要复习的总数），其中的复习总数可以在设置中修改
  * 单词区：最开始为一个背景透明的按钮，点击后会显示对应的单词
  * 释义区：单词的具体释义（数据源为内置词典）
  * FAB：对号表示记住，叉号表示不记得
  * 工具栏里的重载按钮：当在设置中改变了复习总量时，或者想重新复习时，点击后会重新加载此界面
2. 复习曲线界面，感谢[MPAndroidChart](https://github.com/PhilJay/MPAndroidChart)，目前仅供*欣赏*，数据为随机生成的，以后可以改为一段时间内每日的复习量