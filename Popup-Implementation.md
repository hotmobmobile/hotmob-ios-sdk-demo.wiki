# Introduction
This guide shows how to implement Hotmob Popup into your application project.  
If you need the references of the functions and variables, you can find those information in API Documentation.

# Quick Implementation
## Prerequisites
Before implementing banner, make sure that you have installed Hotmob iOS SDK and build with no compilation error.

## Implementation
This implementation guide shows how to implement a popup with automatically refresh when resuming the application.

1. At the top of the App Delegate Header File, import HotmobManager.h.  
`#import "HotMobBanner.h"`  
2. In `application:didFinishLaunchingWithOptions:`, declare `getPopup:delegate:identifier:adCode:showWhenResume:autoRefresh:`.  
Usage:  
`[HotmobManager getPopup:nil delegate:self identifier:@"identifier" adCode:@"hotmob_adcode" showWhenResume:YES autoRefresh:YES];`  
3. Test whether HotmobBannerView can be shown properly.

# Additional Implementation
