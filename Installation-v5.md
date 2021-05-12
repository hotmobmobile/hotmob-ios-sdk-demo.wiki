## Cocoapod

### Add Hotmob SDK in your Pod file
```groovy
pod HotmobiOSSDK
```
> You need to request for accessing HotmobSDK private repository. Please contact Hotmob with your GitLab account.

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

### Google Ad SDK (after 5.2.0)
Starting from 5.2.0 HotmobSDK supports showing Google ads within Hotmob ad lifecycle, add the following parameter into the plist.
```xml
<key>GADIsAdManagerApp</key>
<true/>
```
Or if you are using Admob, just keep your `GADApplicationIdentifier` without adding `GADIsAdManagerApp`.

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

### Build failed with error "Multiple commands produce ..."
This is a known issue since HotmobSDK includes Google Ad SDK in 5.2.0. Please go to "Workspace Settings" and change "Build System" to `Legacy Build System`. If you cannot use the legacy one, please contact us.

**This issue should be fixed in SDK v5.4.0.**

## Cocoapod Dependencies
HotmobSDK depends on the following libraries:
```groovy
s.dependency 'Alamofire', '~> 5'
s.dependency 'RxSwift', '~> 5'
s.dependency 'RxCocoa', '~> 5'
s.dependency 'RxDataSources', '~> 4.0'
s.dependency 'ObjectMapper', '~> 3.4'
s.dependency 'SwiftyJSON'
s.dependency 'SWRevealViewController', '2.3.0'
s.dependency 'RxWebKit', '~> 1.0'
s.dependency 'Google-Mobile-Ads-SDK', '~> 8.3'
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