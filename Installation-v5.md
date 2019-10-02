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

## Cocoapod Dependencies
HotmobSDK depends on the following libraries:
```groovy
s.dependency 'Alamofire'
s.dependency 'RxSwift', '~> 5.0'
s.dependency 'RxCocoa', '~> 5.0'
s.dependency 'RxDataSources', '~> 4.0'
s.dependency 'ObjectMapper', '~> 3.4'
s.dependency 'SwiftyJSON'
s.dependency 'SWRevealViewController', '2.3.0'
s.dependency 'RxWebKit', '~> 1.0'
```
Please inform us if there is any conflict or compatibility problems.