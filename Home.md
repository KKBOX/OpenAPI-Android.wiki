# KKBOX OpenAPI Developer SDK for Android 說明文件
專案相關的資訊

## 發行工程
我們會用 jenkins 自動上傳到 bintray，所以要設 `autoPublish=false`，等到改版時再把版本 publish 出去。

    $ ./gradlew clean build bintrayUpload -PbintrayUser=BINTRAY_USERNAME -PbintrayKey=BINTRAY_KEY -PdryRun=false -PautoPublish=false