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

