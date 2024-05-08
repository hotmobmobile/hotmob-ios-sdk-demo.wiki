## Cocoapod

### Add Hotmob SDK in your Pod file
```groovy
pod HotmobiOSSDK
```
> You need to request for accessing HotmobSDK private repository. Please contact Hotmob with your GitHub account.

### Import HotmobSDK dependency
```swift
import HotmobiOSSDK
```

### Initialization
It is recommended to initialize HotmobSDK in `AppDelegate.swift`
```swift
import HotmobiOSSDK
...
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    HotmobiOSSDK.startSDK()
    HotmobiOSSDK.enableDebugMode()    // Optional for debug
    ...
    return true
}
```

### Google Ad SDK
For HotmobSDK supports showing Google ads within Hotmob ad lifecycle, add the following parameters into the plist 

> Please contact Hotmob to give the GADApplicationIdentifier

```xml

<key>GADApplicationIdentifier</key>
<string>ca-app-pub-XXXXXXXXXXXXXXX~XXXXXXXXXX</string>
<key>SKAdNetworkItems</key>
<array>
    <dict>
      <key>SKAdNetworkIdentifier</key>
      <string>cstr6suwn9.skadnetwork</string>
    </dict>
</array>
```
And add `GADMobileAds.sharedInstance().start(completionHandler: nil)` in the AppDelegate to initialize Google Ad SDK.
```swift
import GoogleMobileAds
...
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    HotmobiOSSDK.startSDK()
    GADMobileAds.sharedInstance().start(completionHandler: nil)
    ...
}
```
Add `GADMobileAds.sharedInstance().applicationMuted = true` in the AppDelegate if you want the Google Ad to be muted.
Ref.: https://developers.google.com/admob/ios/global-settings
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

## Cocoapod Dependencies
HotmobSDK depends on the following libraries:
```groovy
s.dependency 'Alamofire', '~> 5'
s.dependency 'RxSwift', '~> 6'
s.dependency 'RxCocoa', '~> 6'
s.dependency 'RxDataSources', '~> 5.0'
s.dependency 'ObjectMapper', '~> 4.2'
s.dependency 'SwiftyJSON'
s.dependency 'SWRevealViewController', '2.3.0'
s.dependency 'RxWebKit', '~> 2.0'
s.dependency 'Google-Mobile-Ads-SDK', '~> 10.10.0'
```
Please inform us if there is any conflict or compatibility problems.

## Request App Tracking Transparency authorization
Starting from iOS 14, it is required for applications to request user for accessing IDFA. 

1. Update your `Info.plist` to add the `NSUserTrackingUsageDescription` key with a custom message describing your usage. Below is an example description text:
```xml
<key>NSUserTrackingUsageDescription</key>
<string>ANY MESSAGE HERE</string>
```
2. Present the authorization request.
```swift
if #available(iOS 14, *) {
    ATTrackingManager.requestTrackingAuthorization(completionHandler: { status in
        // custom code here
    })
}
```
Hotmob SDK will check for the availability of IDFA automatically behind the scene. It is recommended to request for the permission as soon as possible.

## Privacy manifests

Privacy manifests file is required in third-party SDK
The file is in HotmobiOSSDK/PrivacyInfo.xcprivacy
