# Banner Integration for iOS
This document describes the detail process of integrating the Hotmob banner into your mobile application.

# Prerequisites
* Integrated Hotmob iOS SDK into your application project.

# Sample Code
You can get the sample code from here.

# Basic Integration
1.) At the top of the Header File, import HotmobManager.h.  
```objectivec
#import "HotmobManager.h"  
```
2.) At the Header file, declare the HotMobBannerDelegate protocol.  
```objectivec
@interface MyViewController : UIViewController <HotmobManagerDelegate>  
```
3.) In `- (void)viewWillAppear:`, Create an instance of HotmobManager.  
```objectivec
self.hotmobBanner = [HotmobManager getBanner:self delegate:self identifier:@"identifier" adCode:@"hotmob_adcode" size:CGRectMake(0, 0, self.view.frame.size.width, 50)];  
```
4.) Add the banner into the current view as a subview.  
```objectivec
[self.view addSubview:self.hotmobBanner];  
```
5.) You can build the project and test whether the banner can be shown properly.

# Handle Dynamic Banner
For handling dynamic banner, you should implement the following delegate methods:
1.) `didLoadBanner:` - This function will be called when there is a banner ad returns.  
The application should adjust the user interface to fit the banner.  
Usage:  
```objectivec
- (void)didLoadBanner:(id)obj {  
    // Add your implementation here.
}
```

2.) `openNoAdCallback:` - This function will be called when there is no banner ad returns.  
Tha application should adjust the user interface to handle hiding banner.  
Usage:  
```objectivec
- (void)openNoAdCallback:(id)obj {
    // Add your implementation here.
}
```

3.) `didLoadFailed:` - This function will be called when the banner ad cannot be loaded properly.  
Tha application should adjust the user interface to handle hiding banner.  
Usage:
```objectivec
- (void)didLoadFailed:(id)obj {
    // Add your implementation here.
}
```

# Ads Reloading
Hotmob SDK handles banner reload for the following situation:
* Resuming the application
* After Closing Hotmob Popup
* After Closing Hotmob In-app Browser

For refreshing the banner outside the above situation, you should add the following lines at the place you wish to reload banner.
```objectivec
[HotmobManager refreshBanner:hotmobBanner];  
```

Once the function is called, the banner will reload immediately.

Hotmob suggests reload the banner in the following situation:
* Refresh the page
* Changing between tabs
* Changing categories by pressing button.

# Implementation with Third-party UI Framework

# Best Practice
* Banner Fade-in
* Banner Fade-out
* Banner Auto Refresh
* Receiving Delegate Callbacks
* Optional Message Prompt for Click Functions