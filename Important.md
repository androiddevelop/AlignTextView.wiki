####CBAlignTextView注意事项:

1. 自动增加了paddingLeft，增加量为一个空格的宽度
2. 最右侧均添加了一个空格(最后一行可能没有添加)
3. 不要使用getText()获取文本，使用getRealText()代替getText()

####CBAlignTextView优化：
1. 适当调整paddingLeft与paddingRight去消除边缘空白
2. 在宽度较大时使用更好，因为这样可能存在更多的标点，更好的将右侧多余空间进行均分。


