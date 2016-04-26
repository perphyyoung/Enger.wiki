# 词典列表管理界面
先上图：

![dict](https://github.com/perphyyoung/Enger/raw/master/src/main/res/drawable/dict.jpg "dict")

* 标题就将就着看吧（好像有点丑）
* 词典列表元素：
  + 最左边汉堡图标：排序按钮（coding...），目前只能看
  + 中间：上边为词典名，下边为词典中的单词（及短语）计数（这些信息都在.ifo文件中）
  + 右侧显示词典的启用状态（Disable时，在主界面查询时会忽略此词典）
* 也许注意到了，词典列表是可以向左滑动的，感谢[SwipeMenuRecyclerview](https://github.com/TUBB/SwipeMenuRecyclerView)
  + 信息图标：准备显示词典的更详细的信息（准备中）
  + 复选框：选中时表示启用
* FAB:在①词典列表仅包含内置词典时，或者②有新的词典加入（dic/）时，点击时可以扫描到词典列表中

## TODO
* 排序功能的实现
* 词典详情的实现
* 词典列表的更新（目前只能添加，不能删除 :disappointed_relieved: ）