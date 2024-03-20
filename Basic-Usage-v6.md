## Interstitial

### Create an Interstitial
To create an Interstitial instance for Interstitial control:
```swift
let interstitial = HotmobController(type: .Interstitial, identifier: "IDENTIFIER", adCode: "ADCODE")
```
It is required to set a unique identifier for all Interstitial for better control of each instance. You can change the ad code of the interstitial anytime before calling an ad request.

### Set Resume Interstitial
To make an Interstitial appear automatically when app launch or app resume, it is recommended to set resume Interstitial in `AppDelegate.swift`:
```swift
class AppDelegate {
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
        HotmobiOSSDK.startSDK()
        ...
        let interstitial = HotmobController(type: .Interstitial, identifier: "IDENTIFIER", adCode: "ADCODE")
        HotmobReloadManager.sharedInstance.setResumeInterstitial(controller: interstitial)
    }
}
```
> See more for Hotmob SDK auto-reload function for resume Interstitial: [Auto Reload](https://github.com/hotmobmobile/hotmob-ios-sdk-demo/wiki/Ad-Reloading-v5).

### Load an Interstitial
If you need to load an interstitial, call `loadAd()` to load an Interstitial:
```swift
interstitial.loadAd()
// or
interstitial.loadAd(allowGoogleCreative: false) // to avoid getting Google Ad in this call
```
Hotmob Interstitial will show automatically after successful ad request. The same Interstitial cannot be loaded again before it is closed by user.

## Banner

### Create a Banner
Create a Banner instance and add it to view:
```swift
var banner: HotmobController? = nil
override func viewDidLoad() {
    banner = HotmobController(type: .Banner, identifier: "IDENTIFIER", adCode: "ADCODE")
    self.adContainerView.addSubview(banner?.displayView())
}
```
It is required to set a unique identifier for all Banner for better control of each instance. You can change the ad code of the Banner anytime before calling an ad request.

_**It is recommended to insert Banners to each individual page instead of using one Banner instance across different pages.**_

_**The latter breaks SDK's reload handling and you will need to implement Banner reload logic on your own. It is hard to maintain the code and Hotmob Technical Team cannot provide any useful support on your own code.**_

For supporting interactive ads, you need to add the GestureRecognizer to the banner as below;
```
override func viewDidLoad() {
    banner = HotmobController(type: .Banner, identifier: "IDENTIFIER", adCode: "ADCODE")
    self.adContainerView.addSubview(banner?.displayView())
    let panGestureRecognizer = UIPanGestureRecognizer(target: self, action: #selector(didPan(_:)))
    banner?.displayView().addGestureRecognizer(panGestureRecognizer)
}
```

And add action method to the parent view to prevent scrolling when gesturing the interactive ad
```
@objc private func didPan(_ panGesture: UIPanGestureRecognizer) {
     self.scrollView.isScrollEnabled = panGesture.state != .began && panGesture.state != .changed
}
```

### Load a Banner
By default, Hotmob Banner shall control ad loading and showing itself. There is no need to do the followings.

If you need to load a banner, call loadAd() to load a Banner:
```swift
banner.loadAd()
```
Hotmob Banner will show automatically after successful ad request.
> If you want to use Hotmob SDK auto-reload function for Banner reload, please read section [Auto Reload](https://github.com/hotmobmobile/hotmob-ios-sdk-demo/wiki/Ad-Reloading-v5).

### Hide a Banner
By default, Hotmob Banner shall control ad loading and showing itself. If you need to hide a Banner, call `hide()`:
```swift
banner.hide()
```
A Banner needs to be hidden before loading another ad.

## Floating Banner

### Create a Floating Banner

Create a Banner instance and add it to view:

```swift
var banner: HotmobController? = nil
override func viewDidLoad() {
    banner = HotmobController(type: .Floating, identifier: "IDENTIFIER", adCode: "ADCODE")
    banner.animated = false
    banner.containsInView = self.view
    self.adContainerView.addSubview(banner?.displayView())
}
```

It is required to set a unique identifier for all Banner for better control of each instance. You can change the ad code of the Banner anytime before calling an ad request.

_**It is recommended to insert Banners to each individual page instead of using one Banner instance across different pages.**_

_**The latter breaks SDK's reload handling and you will need to implement Banner reload logic on your own. It is hard to maintain the code and Hotmob Technical Team cannot provide any useful support on your own code.**_

### Load a Floating Banner

By default, Hotmob Banner shall control ad loading and showing itself. There is no need to do the followings.

If you need to load a banner, call loadAd() to load a Banner:

```swift
banner.loadAd()
```

Hotmob Banner will show automatically after successful ad request.

> If you want to use Hotmob SDK auto-reload function for Banner reload, please read section [Auto Reload](https://github.com/hotmobmobile/hotmob-ios-sdk-demo/wiki/Ad-Reloading-v5).

### Hide a Floating Banner

By default, Hotmob Banner shall control ad loading and showing itself. If you need to hide a Banner, call `hide()`:

```swift
banner.hide()
```

A Banner needs to be hidden before loading another ad.

## HotmobController Delegate Protocol
Extend `HotmobControllerDelegate` to register Ad events.
```swift
HotmobControllerDelegate {
    public func adDidStartLoading(_ ad: HotmobController) {}
    public func adDidLoad(_ ad: HotmobController) {}
    public func noAd(_ ad: HotmobController) {}
    public func adDidShow(_ ad: HotmobController) {}
    public func adDidHide(_ ad: HotmobController) {}
    public func adDidClick(_ ad: HotmobController) {}
    public func videoAdDidMute(_ ad: HotmobController) {}
    public func videoAdDidUnmute(_ ad: HotmobController) {}
    public func adDidResize(_ ad: HotmobController) {}
    
    public func deepLinkDidClick(_ ad: HotmobController, _ url: String) {}
}
```
Recommend to adjust the size of view containing the Banner when:
* Banner shows / hides
* Banner resizes for some user interaction
```swift
public func adDidShow(_ ad: HotmobController) {
    self.adContainerView.frame.size = ad.displayView().frame.size
}
public func adDidHide(_ ad: HotmobController) {
    self.adContainerView.frame.size = ad.displayView().frame.size
}
public func adDidResize(_ ad: HotmobController) {
    self.adContainerView.frame.size = ad.displayView().frame.size
}
```
