## Basic Ad Reload Requirements
Hotmob requires Banner load and reload ads with the following rules to maximise inventory:
1. Load ad when ad space it available on screen.
2. Hide ad when user leaves the page (change page or leave the app).
3. Load another ad when ad space is back on screen again.

**By default, Hotmob Banners control ad loading, showing and reloading itself. There is no need to implement the reload logic.**

The followings are guidelines to implement ad reloading if you required to use `HotmobReloadManager` for some reason.

## Auto Reload Manager
Hotmob SDK **HotmobReloadManager** is designed for helping application developers to do Banner and Interstitial reloading easily.

### Resume Interstitial
A Resume Interstitial is required to show on every application launch and resume from background. Besides calling the Interstitial on your own, you can pass the Interstitial to `HotmobReloadManager` in AppDelgate.
```swift
let interstitial = HotmobController(type: .Interstitial, identifier: "IDENTIFIER", adCode: "ADCODE")
HotmobReloadManager.sharedInstance.setResumeInterstitial(controller: interstitial)
```

If there is some situation that does not need to show Interstitial when resume app. Just pick one of the following options:
```swift
// for one resume action only
HotmobReloadManager.sharedInstance.disableResumeInterstitialOnce()

// for a period of time
HotmobReloadManager.sharedInstance.disableResumeInterstitial()
HotmobReloadManager.sharedInstance.enableResumeInterstitial() // remember to enable back when finished
```

### Banner Auto Reload (Old Feature)
```swift
HotmobReloadManager.sharedInstance.setCurrentViewController(to: UIViewController)
HotmobReloadManager.sharedInstance.setCurrentView(to: String) // If you need String form indication instead of UIViewController
```

It is recommended to put the line in `viewWillAppear()`, but NOT a must.

```swift
override func viewDidLoad() {
    super.viewDidLoad()

    // Create Banner Controller Object...
    // NO NEED to call loadAd() as HotmobReloadManager will handle it

    HotmobReloadManager.sharedInstance.addBanner(controller: bannerController, viewController: self)
}

override func viewWillAppear(_ animated: Bool) {
    HotmobReloadManager.sharedInstance.setCurrentViewController(to: self) // must match with "addBanner()"
}
```

### Destroy Banner in a ViewController
You can destroy all Banners that is assigned to a ViewController by calling this:
```swift
deinit {
    HotmobReloadManager.sharedInstance.removeViewController(viewController: self)
}
```

# Google AdEx Adaption
The above reload scenario does not comply with Google Interstitial restrictions. Another Interstitial reloading flow is needed to be implemented in order to support showing Google ads on Interstitials.

## Launch App with Preloading

Remove Resume Interstitial settings and add the following code to disable `HotmobReloadManager` from handling Launch App Interstitial in AppDelgate.
```swift
// let interstitial = HotmobController(type: .Interstitial, identifier: "IDENTIFIER", adCode: "ADCODE")
// HotmobReloadManager.sharedInstance.setResumeInterstitial(controller: interstitial)
HotmobReloadManager.sharedInstance.doNotHandleLaunchAppInterstitial()
```

Implement Interstitial show in your app's loading page / splash screen.

Create an Interstitial without auto showing
```swift
var popup: HotmobController = HotmobController(type: .Interstitial, identifier: "IDENTIFIER", adCode: "ADCODE", autoShow: false)
```
Call `loadAd()` when the loading page / splash screen is showing.

Check the Interstitial status when loading of app resources is done.
* If it is `.Loaded`, call `show()` to display the ad.
* If it is `.Fail`, jump to main content page directly as no ad is going to show.
* If it is `.Loading`, wait for the Interstitial loaded.

Listen to the following Interstitial delegate:
```swift
func adDidStartLoading(_ ad: HotmobController) {}
func adDidLoad(_ ad: HotmobController) {
    // Check for app resources loading status before showing the Interstitial
}
func noAd(_ ad: HotmobController) {
    // Check for app resources loading status before going to main content page
}
func adDidShow(_ ad: HotmobController) {}
func adDidHide(_ ad: HotmobController) {
    // Go to main content page
    // If your app support Hotmob Internal Ad, go to the saved deep link address instead of normal main page
}
func adDidClick(_ ad: HotmobController) {}
func videoAdDidMute(_ ad: HotmobController) {}
func videoAdDidUnmute(_ ad: HotmobController) {}
func adDidResize(_ ad: HotmobController) {}

func deepLinkDidClick(_ ad: HotmobController, _ url: String) {
    // If your app support Hotmob Internal Ad, handle the deep link by saving the address first
    deepLinkUrl = url
}
```
[Here](https://github.com/hotmobmobile/hotmob-ios-sdk/blob/master/Swift/HotmobPreloadDemo/HotmobReloadDemo/Classes/HMSplashViewController.swift) is an example showing the events to be handled in a `ViewController`.

## Resume Interstitial

Set Resume Interstitial back when the loading page / splash screen is finished.
Set `loadNow` to `false` to ensure `HotmobReloadManager` show Interstitial only when resume app.
```swift
let popup = HotmobController(type: .Interstitial, identifier: "IDENTIFIER", adCode: "ADCODE")
HotmobReloadManager.sharedInstance.setResumeInterstitial(controller: popup, loadNow: false)
```