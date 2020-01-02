# Build failed with error "Multiple commands produce ..."
This is a known issue since HotmobSDK includes Google Ad SDK in 5.2.0. Please go to "Workspace Settings" and change "Build System" to `Legacy Build System`. If you cannot use the legacy one, please contact us.

# To Handle the iPhone X Layout visible area and the Hotmob Banner display issue.

Apple has released the new Human Interface Guidelines for iPhone X an iOS 11. With the iPhone X, this new device layout affects the current Bottom Banner and Interstitial (Popup) on your app.

According to the new design guideline (see link below), all content would be suggested to stay in the "safe area" which is approximately 34 points above the bottom in portrait mode. Details refer to the link below:

https://developer.apple.com/ios/human-interface-guidelines/overview/iphone-x/

If your app using Auto Layout to place the Bottom Banner may not be affected during out testing.

For the Bottom banner, the banner will contain 34-pixel margin which adds by the system level and caused by the 
Safe Area. [Safe Area of Xcode 9](https://stackoverflow.com/a/45334411)

Please refer to the sample code as below to handle the safe area issue on iPhone X which will release at early Nov 2017.

1.) Handle the safe area offset in didShowBanner:, didHideBanner: and didResizeBanner: callback.
```objc
- (void)didShowBanner:(id)obj
{
    NSLog(@"%@ - didShowBanner : %@",NSStringFromClass([self class]), obj);
    
    int offset = 0;
    if (@available(iOS 11.0, *)) {
        UIEdgeInsets newSafeArea = self.view.safeAreaInsets;
        offset = newSafeArea.bottom;
    }
    
    self.bannerView = obj;
    self.bannerView.frame = CGRectMake(0, CGRectGetHeight(self.view.frame) - CGRectGetHeight(self.bannerView.frame) - offset, CGRectGetWidth(self.bannerView.frame), CGRectGetHeight(self.bannerView.frame));
    
    self.tableView.frame = CGRectMake(0, 0, self.view.frame.size.width, self.view.frame.size.height - self.bannerView.frame.size.height - offset);
    [self.view addSubview:self.bannerView];
}

...

- (void)didHideBanner:(id)obj{
    NSLog(@"%@ - didHideBanner : %@",NSStringFromClass([self class]), obj);
    UIView *view = obj;
    
    int offset = 0;
    if (@available(iOS 11.0, *)) {
        UIEdgeInsets newSafeArea = self.view.safeAreaInsets;
        offset = newSafeArea.bottom;
    }
    
    self.bannerView.frame = CGRectMake(0, CGRectGetHeight(self.view.frame) - CGRectGetHeight(view.frame) - offset, CGRectGetWidth(view.frame), CGRectGetHeight(view.frame));
    
    self.tableView.frame = CGRectMake(0, 0, self.view.frame.size.width, self.view.frame.size.height - view.frame.size.height - offset);
}

...

- (void)willResizeBanner:(id)obj toRect:(CGRect)rect{
    NSLog(@"%@ - willResizeBanner : %@",NSStringFromClass([self class]), obj);
    UIView *view = obj;
    
    int offset = 0;
    if (@available(iOS 11.0, *)) {
        UIEdgeInsets newSafeArea = self.view.safeAreaInsets;
        offset = newSafeArea.bottom;
    }
    
    self.bannerView.frame = CGRectMake(0, CGRectGetHeight(self.view.frame) - CGRectGetHeight(view.frame) - offset, CGRectGetWidth(view.frame), CGRectGetHeight(view.frame));
    
    self.tableView.frame = CGRectMake(0, 0, self.view.frame.size.width, self.view.frame.size.height - view.frame.size.height - offset);
}

```

# Temporally to pause the Popup reload since the third-party account process suck as Facebook login.

If your application is using the third party login solution like Facebook Login and the application will enter background and resumed when the logic process was finished.

On the Hotmob SDK auto-reload mechanism, there will reload the Popup and reload the banner. The following instruction is about how to prevent the Popup reload in this situation.

1.) When your application will enter background since third-party account solution process. Please call
```objc
[HotmobManager enablePopupRefresh:NO];
```

2.) When the application is resumed active and the logic process is finished. Please resume this setting.
```objc
[HotmobManager enablePopupRefresh:YES];
```

# To handle the status bar visible problem without edit the info.plist.

If affiliate application cannot add “View controller-based status bar appearance” key, set the type to “Boolean”, and set the value to “NO”. Affiliate can add the observer to observe the local notification to handle the status bar visible problem.

1.) Add the observer to handle the status bar should change event.
```objc
[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(shouldHideStatusBar) name:@"kHotmobShouldHideStatusBarNotification" object:nil];

[[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(shouldResumeStatusBar) name:@"kHotmobShouldResumeStatusBarNotification" object:nil];
```

2.) Add the handler to hide or resume the status bar
```objc

@interface MyViewController : UIViewController  {
    BOOL shouldHideStatusBar;
}
@end

@implementation

- (void)viewWillAppear:(BOOL)animated{
    [super viewWillAppear:animated];
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(shouldHideStatusBar) name:@"kHotmobShouldHideStatusBarNotification" object:nil];
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(shouldResumeStatusBar) name:@"kHotmobShouldResumeStatusBarNotification" object:nil];
}

- (void)viewDidDisappear:(BOOL)animated{
    [super viewDidDisappear:animated];
    [[NSNotificationCenter defaultCenter] removeObserver:self];
}

- (void)shouldHideStatusBar{
    [self setPrefersStatusBarHidden:true];
}

- (void)shouldResumeStatusBar{
    [self setPrefersStatusBarHidden:false];
}

- (BOOL)prefersStatusBarHidden {
    return shouldHideStatusBar; // backed by your instance variable
}

- (void)setPrefersStatusBarHidden:(BOOL)hidden {
    shouldHideStatusBar = hidden;

    // Don't call this on iOS 6 or it will crash since the 
    // `setNeedsStatusBarAppearanceUpdate` method doesn't exist
    [self performSelector:@selector(setNeedsStatusBarAppearanceUpdate)];

    // [self setNeedsStatusBarAppearanceUpdate]; // (if Xcode 5, use this)
}

@end
```

# To mute the video banner by notification
Our SDK will observe this key to trigger the action to mute video banner. And Affiliate should call.
```objc

- (void)muteVideoBanner{
    [[NSNotificationCenter defaultCenter] postNotificationName:@"kHotmobVideoAdsBannerShouldMuteNotification" object:nil];
}

```

