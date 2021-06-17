## [Tip](https://github.com/SheTieJun/BaseKit/tree/master/baseKit/src/main/java/me/shetj/base/tip)

1. 代替toast
2. 带任务的loading，取消，可以同时结束任务，任务完成时结束loading 

### 1.代替toast
```kotlin
 TipKit.normal(this,"这是一个toast")
 TipKit.info(this,"这是一个toast")
 TipKit.warn(this,"这是一个toast")
 TipKit.success(this,"这是一个toast")
 TipKit.error(this,"这是一个toast")
```

### 2.带任务的loading
```
   SimLoadingDialog().showWithAction(this) {
                doOnIO {
                    "开始".logi()
                    delay(5000)
                    "结束".logi()
                }
            }
```
[更多](https://github.com/SheTieJun/BaseKit/blob/master/baseKit/src/main/java/me/shetj/base/weight/AbLoadingDialog.kt)
