该库提供了AlignTextView与CBAlignTextView 2个widget。

前者是比较早的版本，完全重写TextView的onDraw方法，计算每行应该显示多少字符，进而进行绘制，所以很多原生的功能没有或者失效，例如选择复制(选择时错位)。后者则从另一角度进行操作，保留着原生TextView应有的功能，下面介绍一下CBAlignTextView的实现。
 
原生的TextView是以word进行分行的，为了能够依旧按照此规则进行，CBTextView则对TextView的内容进行了小幅度修改，增加了空格来使TextView看着像按照字符进行分行一样。在要换行的地方进行添加空格处理，这样就可以在合适的位置换行，同时也不会打乱原生的TextView的排版换行选择复制等问题，同时为了能够弥补右侧添加空格所占的空间，CBTextView自动给paddingLedt添加了空格所占的宽度。为了能够使右端尽可能的对齐，将右侧多出的空隙尽可能的分配到该行的标点(可以自定义)后面，达到两段对齐的效果。

![截图](./screenshot-small.png)

之前一直想修改原生TextView的换行规则，但是尚未找到方法，TextView的换行规则在StaticLayout里面，如下:

    private static native int[] nLineBreakOpportunities(String locale, char[] text, int length, int[] recycle);

怎么才能直接替换本地这个函数呢，看了一些java的动态代理以及cglib，想着用ndk重新打包生成一个so文件去替换该函数，但是发现如果本地函数有相同的话，android加载哪一个是不一定的，这个还有待研究。有兴趣的可以一起研究一下。