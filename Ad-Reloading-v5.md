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
A Resume Interstitial is required to show on every application launch and resume from background. Besides calling the Interstitial on your own, you can pass the Interstitial to **HotmobReloadManager** in AppDelgate.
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