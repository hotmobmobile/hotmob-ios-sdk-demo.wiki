SDK Life-Cycle
===

![](http://download.hot-mob.com/cycle.png)
![](http://download.hot-mob.com/Hotmob%20SDK%20Life%20Cycle.png)

Functions Usage
===

```objectivec
+ (void)setDebug:(BOOL) 
```
Start the HotmobSDK service and turn-on or turn-off the debug mode

```objectivec
+ (UIView *)getBanner:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *) size:(CGRect)
```
Get the HotmobBanner object, and enable auto refresh as default.

```objectivec
+ (UIView *)getBanner:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *) size:(CGRect)rect autoRefresh:(BOOL)
```
Get the HotmobBanner object.

```objectivec
+ (void)getPopup:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *)adCode showWhenResume:(BOOL)
```
Get the HotmobPopup object, and enable auto refresh as default

```objectivec
+ (void)getPopup:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *) showWhenResume:(BOOL) autoRefresh:(BOOL)
```
Get the HotmobPopup object.

```objectivec
+ (void)setCurrentViewController:(UIViewController *)viewController
```
Notify HotmobManager the current viewController
Delegate method
===

```objectivec
- (void)didLoadBanner:(id)obj;
```
Calls if there is an advertisement return.

```objectivec
- (void)willShowBanner:(id)obj;
```
Calls before the advertisement content shown on the banner.

```objectivec
- (void)didShowBanner:(id)obj;
```
Calls after the advertisement content shown on the banner.

```objectivec
- (void)willHideBanner:(id)obj;
```
Calls when the advertisement is ready to hide.

```objectivec
- (void)didHideBanner:(id)obj;
```
Calls when the advertisement is hidden

```objectivec
- (void)openNoAdCallback:(id)obj;
```
Calls if there is no advertisement return, or the advertisement content cannot be loaded.

```objectivec
- (void)didClick:(id)obj;
```
Calls if user tap on the advertisement.

```objectivec
- (void)didLoadFailed:(id)obj;
```
Calls if the advertisement content cannot load successfully.

```objectivec
- (void)openInternalCallback:(id)obj url:(NSString*)url;
```
Calls if "Click to Interal" action detected.

```objectivec
- (void)willShowInAppBrowser:(id)obj;
```
Calls if In-App browser will be shown.

```objectivec
- (void)didShowInAppBrowser:(id)obj;
```
Calls if In-App browser was shown.

```objectivec
- (void)willCloseInAppBrowser:(id)obj;
```
Calls if In-App browser ready to close.

```objectivec
- (void)didCloseInAppBrowser:(id)obj;
```
Calls if In-App browser was closed.

```objectivec
- (void)hotmobBanner:(id)obj isReadyChangeSoundSettings:(BOOL)isSoundEnable;
```
Calls if Hotmob SDK need to change sound settings.

## Deprecated in v.4.2.0 release 

```objectivec
- (void)hotmobBanner:(id)obj isChangeToFullscreenMode:(BOOL)isChangeToFullscreenMode;
```

Calls if Hotmob SDK video content will change to full-screen mode. 
Suggest pausing another video content or audio streaming when Hotmob video content is playing on full-screen mode.
