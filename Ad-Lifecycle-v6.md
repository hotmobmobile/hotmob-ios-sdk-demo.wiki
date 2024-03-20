|Delegate            |Description|Next Delegate|
|--------------------|-----------|----------|
|`adDidStartLoading()`|Controller starts to request for ad from Hotmob ad server.|`adDidLoad()` or `noAd()`|
|`adDidLoad()`        |Controller receives an ad and is going to show it.|`adDidShow()`|
|`noAd()`             |Controller receives no ad from server. Interstitial will hide automatically after this delegate.|For Interstitial: `adDidHide()`|
|`adDidShow()`        |The ad is displaying||
|`adDidHide()`        |The ad is hidden and the ad view collapses.||

> Be noted that both Interstitial and Banner starts ad request only when it is first initialized or hidden. For Banner, you must call `.hide()` before loading an new ad when doing manual reloading.