# Introduction

This guide shows how to implement Hotmob Bannner into your application project.  
If you need the references of the functions and variables, you can find those information in API Documentation.

# Quick Implementation
## Prerequisites

Before implementing banner, make sure that you have installed Hotmob iOS SDK and build with no compilation error.

## Implementation

1. At the top of the Header File, import HotmobManager.h.  
`#import "HotmobManager.h"`  
2. At the Header file, declare the HotMobBannerDelegate protocol.  
`@interface MyViewController : UIViewController <HotmobManagerDelegate>`  
3. Create an instance of HotmobManager.  
`self.hotmobBanner = [HotmobManager getBanner:self delegate:self identifier:@"identifier" adCode:@"hotmob_adcode" size:CGRectMake(0, 0, self.view.frame.size.width, 50)];`  
4. Add the banner into the current view as a subview.  
`[self.view addSubview:self.hotmobBanner];`  
5. Test whether the banner can be shown properly.

# Additional Implementation
## Delegate Methods
Hotmob iOS SDK provides several callback methods derived in HotmobManagerDelegate. Developers can override some of these callback methods to fulfill your application requirements:

* Indicates there is banner advertisement returned from server.  
`- (void)didLoadBanner:(id)obj;`

* Indicates the banner advertisement is ready to show on the screen.  
`- (void)willShowBanner:(id)obj;`

* Indicates the banner advertisement was loaded and shown completely. You should adjust the display position of Hotmob Banner by overriding didShowBanner: method.  
`- (void)didShowBanner:(id)obj;`

* Indicates the banner advertisement is ready to hide.  
`- (void)willHideBanner:(id)obj;`

* Indicates the banner advertisement was hide completely.  
`- (void)didHideBanner:(id)obj;`

* Indicates the banner advertisement cannot be loaded successfully.  
`- (void)didLoadFailed:(id)obj;`

* Indicates the user tapped on the banner advertisement.  
`- (void)didClick:(id)obj;`

* Indicates the click action is an internal call.  
`- (void)openInternalCallback:(id)obj url:(NSString*)url;`

* Indicates there is no banner advertisement load from server.  
`- (void)openNoAdCallback:(id)obj;`

* Indicates the in-app browser is ready to show in the application.
`- (void)willShowInAppBrowser:(id)obj;`

* Indicates the in-app browser was shown in the application.  
`- (void)didShowInAppBrowser:(id)obj;`

* Indicates the in-app browser is ready to close in the application.  
`- (void)willCloseInAppBrowser:(id)obj;`

* Indicates the in-app browser was closed in the application.  
`- (void)didCloseInAppBrowser:(id)obj;`

* Calls if Hotmob SDK requires to change sound settings.  
`- (void)hotmobBanner:(id)obj isReadyChangeSoundSettings:(BOOL)isSoundEnable;`

## Refresh Banner
### Manual Refresh
If you need to manual refresh the banner, you should use the following function:  
`+ (void)refreshBanner:(UIView *)banner;`

Usage:  
`[HotmobManager refreshBanner:hotmobBanner];`

Once the function is called, the banner will refresh immediately.

### Auto Refresh
If you need to enable auto refresh for Hotmob Banner, you should set the auto refresh timer by using the following method:  
`+ (void)set:(id)param withDoubleValue:(double)value withObject:(id)object`  
Where `param` should be `HotmobBannerSetAutoRefreshDelay`, and the `value` should be a double value in seconds.

Example:  
`...`  
`self.hotmobBanner = [HotmobManager getBanner:self delegate:self identifier:@"identifier" adCode:@"hotmob_adcode" size:CGRectMake(0, 0, self.view.frame.size.width, 50)];`  
`[HotmobManager set:HotmobBannerSetAutoRefreshDelay withDouleValue:0.5 withObject:hotmobBanner];`  
`...`  

Once the function is called, the auto refresh function will be enabled.

## Fade-in
If you need to enable banner fade-in animation, you should set the following items:

* `HotmobBannerSetEnableFadeinAnimation` - Value: `YES`
* `HotmobBannerSetFadeinDirection` - Value: One of the following type:
  * `HotmobBannerFadeinDirectionNone` - Banner will fade-in without animation.
  * `HotmobBannerFadeinDirectionFromTop` - Banner will fade-in from top.
  * `HotmobBannerFadeinDirectionFromBottom` - Banner will fade-in from bottom.

Usage:  
`[HotmobManager set:HotmobBannerSetEnableFadeinAnimation withBooleanValue:YES withObject:hotmobBanner];`  
`[HotmobManager set:HotmobBannerSetFadeinDirection withIntegerValue:HotmobBannerFadeinDirectionFromTop withObject:hotmobBanner];`  

## Fade-out
If you need to enable banner fade-out animation, you should set the following items:

* `HotmobBannerSetFadeoutDirection` - Value: One of the following type:
  * `HotmobBannerFadeoutDirectionNone` - Banner will fade-out without animation.
  * `HotmobBannerFadeoutDirectionToTop` - Banner will fade-out to top.
  * `HotmobBannerFadeoutDirectionToBottom` - Banner will fade-out to bottom.
* `HotmobBannerSetFadeoutDelay` - Value: A double value in seconds (e.g. 0.5)

Usage:  
`[HotmobManager set:HotmobBannerSetFadeoutDirection withIntegerValue:HotmobBannerFadeoutDirectionToTop withObject:hotmobBanner];`  
`[HotmobManager set:HotmobBannerSetFadeoutDelay withDoubleValue:5.0 withObject:hotmobBanner];`  