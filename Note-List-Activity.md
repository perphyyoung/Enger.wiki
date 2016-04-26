# 笔记列表界面
![note](https://github.com/perphyyoung/Enger/raw/master/src/main/res/drawable/note.jpg "note")

* 列表元素
  + 点击列表可以查看并编辑笔记
  + 左上：笔记标题，自定义词典搜索时需要用到
  + 左下：笔记内容（单行模式，太长会显示省略号）
  + 右上：是否收藏（收藏后可以在Stars->Notes中查看）
  + 右下：最后一次的编辑时间
* 左划后的菜单
  + 信息按钮：显示笔记的详细内容（还在想需要显示啥 :question: ）
  + 删除按钮：（不解释了吧）
* FAB：添加笔记
* Overflow：
  + Import Note：导入笔记（在note/目录下的json文件），**注意：** 当要导入的笔记的标题与当前存在的相同时会出现导入失败，以后准备改为覆盖或者忽略 :grey_question: 
  + Export Note：导出笔记（以 yyyy-MM-dd HH:mm 的格式保存，相同时会**覆盖**）
  + Settings：跳转到设置界面