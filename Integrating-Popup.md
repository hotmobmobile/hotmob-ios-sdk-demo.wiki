# Popup Integration for iOS
This document describes the detail process of integrating the Hotmob Popup Ad into your mobile application.

# Prerequisites
* Integrated Hotmob iOS SDK into your application project.

# Sample Code
You can get the sample code from here.

# Basic Integration
1.) At the top of the App Delegate Header File, import HotmobManager.h.  
```objectivec
#import "HotMobBanner.h"
```
2.) In `application:didFinishLaunchingWithOptions:`, add the following codes.  
```objectivec
[HotmobManager getPopup:nil delegate:self identifier:@"identifier" adCode:@"hotmob_adcode" showWhenResume:YES autoRefresh:YES];
```

3.) Test whether HotmobBannerView can be shown properly.

# Best Practice
* Receiving Delegate Callbacks
* Handling Popup does not require show when resume