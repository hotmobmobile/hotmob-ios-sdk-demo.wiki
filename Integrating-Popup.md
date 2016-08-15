# Popup Integration for iOS
This document describes the detail process of integrating the Hotmob Popup Ad into your mobile application.

# Prerequisites
* Integrated Hotmob iOS SDK into your application project.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-ios-sdk/archive/master.zip).

# Basic Integration
1.) At the top of the App Delegate Header File, import HotmobManager.h.  
```objectivec
#import "HotmobManager.h"
```
2.) In `application:didFinishLaunchingWithOptions:`, add the following codes.  
```objectivec
[HotmobManager getPopup:nil delegate:self identifier:@"identifier" adCode:@"hotmob_adcode" showWhenResume:YES autoRefresh:YES];
```

You can set any NSString value into `identifier`.  
For `adCode`, please contact Hotmob to obtain suitable ad code.

3.) Test whether HotmobBannerView can be shown properly.