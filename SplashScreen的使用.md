## 启动画面：SplashScreen 
### 介绍
1. 使用 `windowSplashScreenBackground` 以特定的单色填充背景
2. 使用 `windowSplashScreenAnimatedIcon` 替换起始窗口中心的图标。如果对象通过 `AnimationDrawable` 和 `AnimatedVectorDrawable` 可呈现动画效果且可绘制，则也会在显示起始窗口的同时播放动画。
3. 使用 `windowSplashScreenAnimationDuration` 设置启动画面在关闭之前显示的时长。最长时间为 1000 毫秒。
4. 使用 `windowSplashScreenIconBackground` 设置启动画面图标后面的背景。当窗口背景与图标之间的对比度不够高时，这很有用。
5. 使用 `windowSplashScreenBrandingImage` 设置要显示在启动画面底部的图片。设计准则建议不要使用品牌图片。
<img width="3620" alt="splash-screen-composition (1)" src="https://user-images.githubusercontent.com/17263560/167583624-8dedcc0d-9329-41e3-8620-6c72002240c8.png">

>

> 注意上面提到的windowSplashScreenIconBackground和windowSplashScreenBrandingImage没有，这是与Android12的不同之一。

> 中心图标： 图标内容区域内边距2/3，防止元素被切 品牌名图标: 设计的尺寸比例为：2.5:1

>

### 如何接入
#### 1. 设置主题：
```xml
    <style name="App.SplashScreen" parent="Theme.SplashScreen.IconBackground">
        <item name="windowSplashScreenAnimatedIcon">@mipmap/shetj_logo</item>
        <item name="windowSplashScreenBackground">@color/white</item>
        <item name="windowSplashScreenIconBackgroundColor">@color/white</item>
    </style>
```
#### 2. 在启动页接入
```kotlin
class MainActivity : BaseBindingActivity<MainPresenter, ActivityMainBinding>() {
 
    private var splashScreen:  SplashScreen? =null
    private var isKeep = true
    override fun onCreate(savedInstanceState: Bundle?) {
        splashScreen = installSplashScreen()
        lifecycleScope.launch {
            delay(1000)
            isKeep = false
        }
        splashScreen!!.setKeepOnScreenCondition(SplashScreen.KeepOnScreenCondition {
            //指定保持启动画面展示的条件
            return@KeepOnScreenCondition isKeep
        })
        splashScreen!!.setOnExitAnimationListener { splashScreenViewProvider ->
            val splashScreenView = splashScreenViewProvider.view
            val slideUp = ObjectAnimator.ofFloat(
                splashScreenView,
                View.ALPHA,
                1f,
                0f,
            )
            slideUp.duration = 800
            slideUp.doOnEnd {
                splashScreenViewProvider.remove()
            }
            slideUp.start()
        }
        super.onCreate(savedInstanceState)
   
    }
}
```
#### 3. 可能遇到的问题
1. 图片选择，套了多层的图片，可能会有其他问题,动画除外
2. 因为一些原因需要其他主题兼容
解决方法：
```XML
    <style name="Base.Theme.SplashScreen" parent="AppTheme.NoActionBar"/>
    <style name="Base.Theme.SplashScreen.DayNight" parent="AppTheme.NoActionBar"/>
    <style name="Base.Theme.SplashScreen.Light" parent="AppTheme.NoActionBar"/>
    <style name="Base.v21.Theme.SplashScreen" parent="AppTheme.NoActionBar"/>
```
