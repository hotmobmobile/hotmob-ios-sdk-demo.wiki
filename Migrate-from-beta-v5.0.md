## Interface Changes
```swift
// Resume Interstitial
// HotmobiOSSDK.getHotmobPopup(adCode: "hotmob_ios_popup_inapp", delegate: self)
let interstitial = HotmobController(type: .Interstitial, identifier: "IDENTIFIER", adCode: "ADCODE")
HotmobReloadManager.sharedInstance.setResumeInterstitial(controller: interstitial)

// Banner
// let con = HotmobiOSSDK.getHotmobBannerController("ADCODE", needAutoReload: true, delegate: self, identifier: "IDENTIFIER")
// self.bannerView = con.returnDisplayView()
// self.adContainerView.addSubview(self.bannerView!)
let banner = HotmobController(type: .Banner, identifier: "IDENTIFIER", adCode: "ADCODE")
self.adContainerView.addSubview(banner.displayView())   // OR adding to ReloadManager as below:
HotmobReloadManager.sharedInstance.addBanner(controller: banner, viewController: self)

// Delegate
// func didLoadBanner(_ banner: UIView){}
// func didDisplayBanner(_ banner: UIView){}
// func willDisplayBanner(_ banner: UIView){}
// func willHideBanner(_ banner: UIView){}
// func didHideBanner(_ banner: UIView){}
// func didLoadFailed(){}
// func openInternalCallback(url: String){}
// func didResizeBanner(_ banner: UIView) {}
// func videoAdMute() {}
// func videoAdUnmute() {}
public func adDidStartLoading(_ ad: HotmobController) {}
public func adDidLoad(_ ad: HotmobController) {}
public func noAd(_ ad: HotmobController) {}
public func adDidShow(_ ad: HotmobController) {}
public func adDidHide(_ ad: HotmobController) {}
public func adDidClick(_ ad: HotmobController) {}
public func videoAdDidMute(_ ad: HotmobController) {}
public func videoAdDidUnmute(_ ad: HotmobController) {}
public func adDidResize(_ ad: HotmobController) {}
public func deepLinkDidClick(_ url: String) {}

// Banner Reload
// HotmobiOSSDK.setCurrentViewController(viewController: viewController)
HotmobReloadManager.sharedInstance.setCurrentViewController(to: UIViewController)
```

## Interface Removed
```swift
// HotmobiOSSDK.calculateBannerPositionWithView(scrollView: self.mainTableView, cellItems: self.mainTableView.visibleCells, bannerCell: self.bannerCell!, banner: self.bannerView!, con: con!)
```
