# Banner Integration for iOS
This document describes the detail process of integrating the Hotmob banner into your mobile application.

# Prerequisites
* Integrated Hotmob iOS SDK into your application project.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-ios-sdk/archive/master.zip).

# Basic Integration
1.) At the top of the Header File, import HotmobManager.h.  
```objectivec
#import "HotmobManager.h"  
```
2.) At the Header file, declare the HotmobManagerDelegate protocol.  
```objectivec
@interface MyViewController : UIViewController <HotmobManagerDelegate>  
```
3.) In `- (void)viewDidLoad`, Create an instance of HotmobManager.  
```objectivec
self.hotmobBanner = [HotmobManager getBanner:self delegate:self identifier:@"identifier" adCode:@"hotmob_adcode" size:CGRectMake(0, 0, self.view.frame.size.width, 50)];  
```
You can set any NSString value into `identifier`.  
For `adCode`, please contact Hotmob to obtain suitable ad code.

4.) Add the banner into the current view as a subview.  
```objectivec
[self.view addSubview:self.hotmobBanner];  
```

5.) In `- (void)viewWillAppear:(BOOL)animated`, Set the viewController to HotmobManager.
```objectivec
[HotmobManager setCurrentViewController:self];
``` 

6.) You can build the project and test whether the banner can be shown properly.

# Handle Dynamic Banner
For handling dynamic banner, you should implement the following delegate methods:

1.) `didLoadBanner:` - This function will be called when there is a banner ad returns.  
The application should adjust the user interface to fit the banner.  

To obtain the banner height, please use the following code:
```objectivec
    float bannerHeight = ((UIView *)obj).frame.size.height;
```

Usage:  
```objectivec
- (void)didLoadBanner:(id)obj {  
    // Add your implementation here.
}
```

For `didLoadBanner:` integration in Table View and Composer View, please refer to the FAQ.

2.) `openNoAdCallback:` - This function will be called when there is no banner ad returns.  
Tha application should adjust the user interface to handle hiding banner.  
Usage:  
```objectivec
- (void)openNoAdCallback:(id)obj {
    // Add your implementation here.
}
```

For `openNoAdCallback:` integration in Table View and Composer View, please refer to the FAQ.

3.) `didLoadFailed:` - This function will be called when the banner ad cannot be loaded properly.  
Tha application should adjust the user interface to handle hiding banner.  
Usage:
```objectivec
- (void)didLoadFailed:(id)obj {
    // Add your implementation here.
}
```

For `didLoadFailed:` integration in Table View and Composer View, please refer to the FAQ.

4.) `willHideBanner:` - This function will be called when the banner will hide immediately.
Tha application should adjust the user interface to handle hiding banner.  
Usage:
```objectivec
- (void)willHideBanner:(id)obj {
    // Add your implementation here.
}
```

For `willHideBanner:` integration in Table View and Composer View, please refer to the FAQ.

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
If your application contains third-party UI Framework which affects properties of UIViewController, you should handle additional settings.  
Please refer to FAQ for details.

# Best Practice
Every app developers should ensure that the Hotmob Banner must match the following requirements:

1. A correct ad code should be used in every Hotmob Banner / Popup.
2. Banner should be reloaded for the following situations:
  * Changing Tabs
  * Changing page
  * Refresh the page in any ways
  * When Hotmob in-app browser was closed
  * When the app was resumed from background or sleep mode.
3. Avoiding calling the same banner or popup ad code repeatly in a very short time range.
4. When changing page or tabs, the old banner must be removed / destroyed completely after page transition animation is finished.