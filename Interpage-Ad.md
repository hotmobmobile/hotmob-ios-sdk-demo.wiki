Starting from version 5.3.0 SDK supports showing Interstitial between content pages. The requirements are:
1. Interstitials are preloaded before showing
2. Interstitials are shown before the app changing to the landing page of the action

SDK `HotmobController` is fully compatible with the above rules by providing `autoShow` to false and calling `loadAd()` afterwards. You can implement customized coding to suit your app. Or you can use helper functions provided by the SDK.

### Preload Interpage Ad
Add the following code in AppDelegate.
```swift
HotmobReloadManager.sharedInstance.setPreloadInterstitial(key: "KEY", adCode: "ADCODE")
```
`HotmobReloadManager` will handle preloading of the Interstitial behind the scene.

### Show Preloaded Ad
Add the following function call to all events that will trigger showing Interpage Ad. The **KEY** must be the same as calling `setPreloadInterstitial()`.
```swift
HotmobReloadManager.sharedInstance.showPreloadInterstitial(key: "KEY") { event, deeplink in
    switch (event) {
    case .Show:
        // do nothing to wait for ad show
        break
    case .Showing:
        // do nothing as ad is already showing
        break
    case .Fail, .NoAd, .Hide:
        // no ad or ad is closed, can change page now
        break
    case .DeepLink:
        // Do deep link change page here if your app support Hotmob Internal Ad
        break
    }
}
```
`HotmobReloadManager` has a build in frequency control on showing Interpage Ad. By default Interpage Ad will show on every `showPreloadInterstitial()` call. Please contact us to control the frequency.