 YJHPopupView 是一个用于展示各种弹窗的背景视图，省去一些重复代码。

<h1>安装</h1>

<h4>一、cocoapods集成</h4>

1、需安装cocoapods

2、在podfile文件中加入 pod 'YJHPopupView',

3、podfile文件夹所在目录执行 pod install

<h4>二、将 YJHPopupView 文件夹拖入本地项目即可使用</h4>


<h1>使用</h1>

<h4>一、视图展示 (视图默认提供了渐隐式动画)</h4>

<h5>1、不需要传入动画模式直接展示</h5>

+ (instancetype)showToWindowWithSubView:(UIView *)subView;

调用以上方法传入子视图，这个子视图的 frame 必须是视图完全展示时候的frame，不然显示不出来。

<h5>2、需要传入动画模式直接展示</h5>

+ (instancetype)showToWindowWithSubView:(UIView *)subView popShowAnimation:(id<YJHPopupCoder>)animationCoder;

调用以上方法传入遵守 YJHPopupCoder 协议的动画对象

<h5>3、背景视图和子视图都是自己定义的</h5>

+ (instancetype)showToView:(UIView *)view subView:(UIView *)subView;

调用以上方法可以实现 view是背景视图，subview是view的子视图的效果，当然 也可以调用以下方法传入动画的模式

+ (instancetype)showToView:(UIView *)view subView:(UIView *)subView popShowAnimation:(id<YJHPopupCoder>)animationCoder;

<h5>4、自定义动画展示</h5>

如果 YJHPopupView 提供的两种动画不能满足需求，那么完全可以遵循 YJHPopupCoder 协议自己定义视图的展示动画

此协议需要实现视图的展示和隐藏动画；当然，视图展示和隐藏完成时候的回调也需要自己实现。详情可以参考Demo中的

YJHCustomTransform类。

- (void)showPopViewAnimation;

- (void)hiddenView;



<h4>二、视图隐藏</h4>

1、对于展出的视图如果想隐藏，如果没有特殊需求直接点击背景即可隐藏视图。

2、也可以调用 - (void)hiddenView; 方法将其隐藏



<h4>三、展示完成或者隐藏完成回调</h4>

YJHPopupView 提供了视图展示完成或者隐藏完成的回调方法，均为 block 方式回调。

1、视图展示完成可以调用 showFinish 完成后续任务。

2、视图隐藏完成可以调用 hiddenFinish 完成后续任务。



<h4>四、视图交互</h4>

默认这个视图的背景是可点击的（点击效果即隐藏视图），如果不想点击可以使用 isUseBackTapGesture 属性将其设置不可交互状态
