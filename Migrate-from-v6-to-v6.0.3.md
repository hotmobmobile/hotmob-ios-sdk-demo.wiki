It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK bug fixes. The followings are the simplest way to upgrade to the latest SDK v6 from v6.0.3 with fewest code change.

## Assumption
1. The existing implementation is a normal SDK v6 integration using interface HotmobManager.

## Steps of Migration

SDK v6.0.3 only upgraded target iOS version and Google Ads SDK version, there is no change in SDK classes.

### SDK Installation

Follow this guide to install the new SDK.

[https://github.com/hotmobmobile/hotmob-ios-sdk-demo/wiki/Installation-v6.0.3](https://github.com/hotmobmobile/hotmob-ios-sdk-demo/wiki/Installation-v6.0.3)

#### Google Ads SDK Syntax Update

In `AppDelegate.swift`, update the Google Ads initialization from:
```swift
import GoogleMobileAds
...
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    HotmobiOSSDK.startSDK()
    GADMobileAds.sharedInstance().start(completionHandler: nil)
    GADMobileAds.sharedInstance().applicationMuted = true
    ...
}
```
To:
```swift
import GoogleMobileAds
...
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    HotmobiOSSDK.startSDK()
    MobileAds.shared.start(completionHandler: nil)
    MobileAds.shared.isApplicationMuted = true
    ...
}
```



