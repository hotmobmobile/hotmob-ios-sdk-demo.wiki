It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK bug fixes. The followings are the simplest way to upgrade to the latest SDK v5 from v4 with fewest code change.

## Assumption
1. The existing implementation is a normal SDK v4 integration using interface HotmobManager.
2. The existing implementation provides correct reload behaviour. 

If there is any issue regarding to ad reloading, it is recommended to integrate SDK with the new integration guide.

## Steps of Migration

### SDK Installation
Follow this guide to install the new SDK.

[https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Installation-v5](https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Installation-v5)

In `AppDelegate`:
```objective-c
@interface AppDelegate () // <HotmobManagerDelegate>
// [HotmobManager setDebug:NO];
// [HotmobManager setAudioHandleMode:HotmobAudioHandleByHotmob];
```

### Resume Interstitial
```objective-c
// [HotmobManager getPopup:nil delegate:self identifier:@"IDENTIFIER" adCode:@"ADCODE" showWhenResume:YES autoRefresh:YES];
HotmobController *interstitial = [[HotmobController alloc] initWithType:AdDisplayTypeInterstitial identifier:@"IDENTIFIER" adCode:@"ADCODE" delegate:nil];
[HotmobReloadManager.sharedInstance setResumeInterstitialWithController:interstitial];
```

### Banners
```objective-c
// CGRect bannerRect = CGRectMake(0, 0, self.view.frame.size.width, 0);
// UIView *bannerView = [HotmobManager getBanner:self
//                                     delegate:self
//                                     identifier:@"IDENTIFIER"
//                                     adCode:@"ADCODE"
//                                     size:bannerRect];
// [self.view addSubview:bannerView];
HotmobController *banner = [[HotmobController alloc] initWithType:AdDisplayTypeBanner identifier:@"IDENTIFIER" adCode:@"ADCODE" delegate:self];
[HotmobReloadManager.sharedInstance addBannerWithController:banner viewController:self];
UIView *bannerView = [_banner displayView];
[self.view addSubview:bannerView];
```

### HotmobManagerDelegate
```objective-c
// Change to use HotmobControllerDelegate
- (void)adDidStartLoading:(HotmobController * _Nonnull)ad {
    
}

- (void)adDidLoad:(HotmobController * _Nonnull)ad {
    // Relevant to didLoadBanner
}

- (void)noAd:(HotmobController * _Nonnull)ad {
    // Relevant to openNoAdCallback and didLoadFailed
}

- (void)adDidShow:(HotmobController * _Nonnull)ad {
    // Relevant to didShowBanner
}

- (void)adDidHide:(HotmobController * _Nonnull)ad {
    // Relevant to didHideBanner
}

- (void)adDidClick:(HotmobController * _Nonnull)ad {
    // Relevant to didClick
}

- (void)adDidResize:(HotmobController * _Nonnull)ad {
    // Relevant to didResizeBanner
}

- (void)videoAdDidMute:(HotmobController * _Nonnull)ad {
    // Relevant to isReadyChangeSoundSettings
}

- (void)videoAdDidUnmute:(HotmobController * _Nonnull)ad {
    // Relevant to isReadyChangeSoundSettings
}

- (void)deepLinkDidClick:(NSString * _Nonnull)url {
    // Relevant to openInternalCallback
}
```

### Set Current ViewController
```objective-c
// [HotmobManager setCurrentViewController:self];
[HotmobReloadManager.sharedInstance setCurrentViewControllerTo:self];
```

### Video Auto-pause
```objective-c
// Remove the following line:
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    // [HotmobManager calculateBannerPositionWithView:scrollView cellItems:self.tableView.visibleCells forVideoAdsBannerCell:_bannerViewCell andBanner:_bannerView];
}
```

### Manual Banner Reload
```objective-c
// [HotmobManager refreshBanner:banner];
[banner hide];
[banner loadAd];
```

### Data Collection
```objective-c
// [HMDataCollection captureEvent: ...];
[HotmobiOSSDK captureEventWithEvent: ...];
```
