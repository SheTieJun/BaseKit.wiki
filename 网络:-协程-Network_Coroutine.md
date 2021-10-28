## [Network_Coroutine](https://github.com/SheTieJun/BaseKit/tree/master/baseKit/src/main/java/me/shetj/base/network_coroutine)


### 例子：post
```
class RequestOption {
    var cacheKey: String? = null //缓存的key
    var cacheTime: Long = CACHE_NEVER_EXPIRE //缓存的时间 单位:秒
    var cacheMode: CacheMode = CacheMode.DEFAULT //不使用自定义缓存 cacheKey,cacheTime 无效，默认缓存规则，走OKhttp的Cache缓存
    var timeout :Long = -1L // <= 0 表示不处理; 单位：毫秒；自定义超时处理,走的是协程的超时处理
    var repeatNum :Int = -1// <= 0 表不处理； 重试次数
}
```

```kotlin
     KCHttpV2.get<ResultMusic>(testUrl, option = {
            this.cacheKey = "testUrl"
            this.cacheTime = 10
            this.cacheMode = CacheMode.ONLY_NET
            this.repeatNum = 10
            this.timeout = 5000L
        })
```



### 例子：下载功能

```
  KCHttpV2.download(inputUrl, "$outputFile/$fileName", onProcess = { _, _, process ->
            setForeground(createForegroundInfo("${(process * 100).toInt()}%"))
        }, onSuccess = {
            it.absolutePath.logi()
            setForeground(createForegroundInfo("download ok"))
        },onError = {
            it.message.logi()
        })
```

```
 suspend fun download(url: String, outputFile: String,
                         onError: DOWNLOAD_ERROR = {},
                         onProcess: DOWNLOAD_PROCESS = { _, _, _ -> },
                         onSuccess: DOWNLOAD_SUCCESS = { }) {
        val body = apiService.downloadFile(url)
        flow {
            try {
                val contentLength = body.contentLength()
                val ios = body.byteStream()
                val file = File(outputFile)
                val ops = FileOutputStream(file)
                var currentLength = 0
                val bufferSize = 1024 * 8
                val buffer = ByteArray(bufferSize)
                val bufferedInputStream = BufferedInputStream(ios, bufferSize)
                var readLength: Int
                while (bufferedInputStream.read(buffer, 0, bufferSize)
                                .also { readLength = it } != -1
                ) {
                    ops.write(buffer, 0, readLength)
                    currentLength += readLength
                    emit(HttpResult.progress<File>(currentLength.toLong(), contentLength, currentLength.toFloat() / contentLength.toFloat()))
                }
                bufferedInputStream.close()
                ops.close()
                ios.close()
                emit(HttpResult.success(file))
            } catch (e: Exception) {
                emit(HttpResult.failure<File>(ApiException.handleException(e)))
            }
        }.flowOn(Dispatchers.IO)
                .collect {
                    it.fold(onFailure = { e ->
                        e?.let { it1 -> onError(it1) }
                    }, onSuccess = { file ->
                        onSuccess(file)
                    }, onLoading = { progress ->
                        onProcess(progress.currentLength, progress.length, progress.process)
                    })
                }
    }
```