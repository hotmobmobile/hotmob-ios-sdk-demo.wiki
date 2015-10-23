Life Cycle
===

![](http://download.hot-mob.com/Hotmob%20SDK%20Life%20Cycle.png)

Functions Usage
===

**+ (void)setDebug:(BOOL) :** 

Start the HotmobSDK service and turn-on or turn-off the debug mode

**+ (UIView *)getBanner:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *) size:(CGRect) :** 

Get the HotmobBanner object, and enable auto refresh as default.

**+ (UIView *)getBanner:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *) size:(CGRect)rect autoRefresh:(BOOL) :** 

Get the HotmobBanner object.

**+ (void)getPopup:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *)adCode showWhenResume:(BOOL) :** 

Get the HotmobPopup object, and enable auto refresh as default

**+ (void)getPopup:(UIViewController *) delegate:(id<HotmobManagerDelegate>) identifier:(NSString *) adCode:(NSString *) showWhenResume:(BOOL) autoRefresh:(BOOL) :** 

Get the HotmobPopup object.

Delegate method
===

**- (void)didLoadBanner:(id)obj;**

Calls if there is an advertisement return.

**- (void)willShowBanner:(id)obj;**

Calls before the advertisement content shown on the banner.

**- (void)didShowBanner:(id)obj;**

Calls after the advertisement content shown on the banner.

**- (void)willHideBanner:(id)obj;**

Calls when the advertisement is ready to hide.

**- (void)didHideBanner:(id)obj;**

Calls when the advertisement is hidden

**- (void)openNoAdCallback:(id)obj;**

Calls if there is no advertisement return, or the advertisement content cannot be loaded.

**- (void)didClick:(id)obj;**

Calls if user tap on the advertisement.

**- (void)didLoadFailed:(id)obj;**

Calls if the advertisement content cannot load successfully.

**- (void)openInternalCallback:(id)obj url:(NSString*)url;**

Calls if "Click to Interal" action detected.

**- (void)willShowInAppBrowser:(id)obj;**

Calls if In-App browser will be shown.

**- (void)didShowInAppBrowser:(id)obj;**

Calls if In-App browser was shown.

**- (void)willCloseInAppBrowser:(id)obj;**

Calls if In-App browser ready to close.

**- (void)didCloseInAppBrowser:(id)obj;**

Calls if In-App browser was closed.

**- (void)hotmobBanner:(id)obj isReadyChangeSoundSettings:(BOOL)isSoundEnable;**

Calls if Hotmob SDK need to change sound settings.