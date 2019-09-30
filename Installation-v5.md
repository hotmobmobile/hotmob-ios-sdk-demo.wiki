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

