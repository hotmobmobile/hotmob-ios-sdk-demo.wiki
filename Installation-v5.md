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

## Cocoapod Dependencies
HotmobSDK depends on the following libraries:
```groovy
s.dependency 'Alamofire'
s.dependency 'RxSwift', '~> 5'   // tested 5.1.1
s.dependency 'RxCocoa', '~> 5'   // tested 5.1.1
s.dependency 'RxDataSources', '~> 4.0'
s.dependency 'ObjectMapper', '~> 3.4'
s.dependency 'SwiftyJSON'
s.dependency 'SWRevealViewController', '2.3.0'
s.dependency 'RxWebKit', '~> 1.0'
s.dependency 'Google-Mobile-Ads-SDK', '~> 7.55'
```
Please inform us if there is any conflict or compatibility problems.

### Known Dependency Issue
#### Compiling for iOS 8.0, but module 'Alamofire' has a minimum deployment target of iOS 10.0...
Hotmob SDK only support Alamofire v4 to compatible with iOS 8, please add the following line in pod file to avoid Alamofire v5
```groovy
pod 'Alamofire', '~> 4.9.1'
```