# Integrating Third Party Ad Network for iOS
This document describes the detail process of integrating the Third Party Ad Network with Hotmob Banner and/or Popup support.

We currently only support Google DFP (DoubleClick For Publisher) Mediation at the current release.

# Prerequisites
* Installed Google Mobile Ads SDK version 7.5.0 or above
* Integrated Hotmob iOS SDK into your application project.  
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-ios-sdk/archive/master.zip).

# Google DFP Mediation Banner Integration
1. Integrate [Google DFP banner](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/banner) into your project.
2. [Add Hotmob iOS SDK](https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Getting-Started) into your project.
3. Go to Google DFP control panel, go to “Inventory” and create Ad Unit on DFP  
  * Choose “Smart Banner” for “Size”  
  * After created ad unit, get the ad unit id from “Generate Tag”.  
4. Go to “Orders”, and create a new order.  
  * Use the ad unit created in step 1  
  * The inventory size should set to 320 x 50.  
5. Go to the order you have just created, and create a new line item.  
  * The inventory size should set to 320 x 50.  
  * Add the ad unit created in step 1 into targeting.  
6. Go to the line item you have just created, and create a new creative.  
  * Choose “SDK Mediation” at the first page.  
7. At the next page, fill in the following information:  
  * Name: [Any name you decided]  
  * Location data: Inactive  
  * Network timeout: [You can set any network timeout in milliseconds.]  
  * Ad networks:
    * Select network: Custom Event
    * Parameter: adCode=[adCode provided by Hotmob]
    * Label: [Leave blank]
    * Class Name: HotmobDFPCustomEventBanner
  * Orientation: Any
  * Custom fields: [Leave it empty]  
  ![](http://support.hot-mob.com/docs/wp-content/uploads/2015/01/Screen-Shot-2015-01-06-at-5.11.07-pm.png)
8. Once the creative was created and and activated, the order will become in ready state. You need to wait for around 24 hours until the order was changed to delivering state.  
After the order was changed to delivering state, you can see the result of mediation.

# Google DFP Mediation Popup Integration
1. Integrate [Google DFP Popup](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/interstitial) into your project.
2. Add Hotmob iOS SDK into your project.
3. In DFP control panel, go to “Inventory” and create Ad Unit on DFP  
  * Choose “Smart Banner” for “Size”  
  * After created ad unit, get the ad unit id from “Generate Tag”.  
4. Go to “Orders”, and create a new order.  
  * Use the ad unit created in step 1  
  * The inventory size should set to 320 x 480.  
5. Go to the order you have just created, and create a new line item.  
  * The inventory size should set to 320 x 480.  
  * Add the ad unit created in step 1 into targeting.  
6. Go to the line item you have just created, and create a new creative.  
  * Choose “SDK Mediation” at the first page.  
7. At the next page, fill in the following information:  
  * Name: [Any name you decided]  
  * Location data: Inactive  
  * Network timeout: [You can set any network timeout in milliseconds.]  
  * Ad networks:
    * Select network: Custom Event
    * Parameter: adCode=[adCode provided by Hotmob]
    * Label: [Leave blank]
    * Class Name: HotmobDFPCustomEventInterstitial
  * Orientation: Any
  * Custom fields: [Leave it empty]
  ![](http://support.hot-mob.com/docs/wp-content/uploads/2015/01/Screen-Shot-2015-01-06-at-5.11.07-pm.png)
8. Once the creative was created and and activated, the order will become in ready state. You need to wait for around 24 hours until the order was changed to delivering state.  
After the order was changed to delivering state, you can see the result of mediation.

# Handling on fixed size banner
If there is at least one banner requires fixed width, you must add the following line before calling Google Ads:
```objectivec
[HotmobManager setBannerWidth:width];
```
where `width` represents the banner width in float value.

If the banner need to display with screen width, you should set the width value to 0:
```objectivec
[HotmobManager setBannerWidth:0];
```

Code Fragment:  
```objectivec
    // Set fixed width banner
    [HotmobManager setBannerWidth:320];

    self.bannerView = [[DFPBannerView alloc] initWithAdSize:kGADAdSizeSmartBannerPortrait origin:CGPointMake(0, 0)];
    _bannerView.delegate = self;
    _bannerView.adSizeDelegate = self;
    
    _bannerView.adUnitID = @"adUnitID";
    _bannerView.rootViewController = self;
    [_bannerView loadRequest:[DFPRequest request]];
```

# Avoiding Audio Source Overlapping with Hotmob Video Ads
Hotmob can serve Native Video Ads through Google Mediation, which can play the Video Ads with sound playing. When there is other audio source playing sound, the sounds from Native Video Ads and the audio source will be overlapped if there is no additional handling.

In order to avoid sound overlapping, you should add the following handlings:

1. Create an observer in NSNotificationCenter to receive broadcasting from Hotmob Video Ads:
  Please note that the parameter `HotmobBannerReadyChangeSoundSettingsNotification` can be found in either `HotmobCustomEventBanner` or `HotmobCustomEventInterstitial`. 
  ```objectivec
    [[NSNotificationCenter defaultCenter] addObserver:self selector:@selector(hotmobBannerReadyChangeSoundSettings:) name:HotmobBannerReadyChangeSoundSettingsNotification object:nil];
  ```
2. Create a method for your sound handling:
```objectivec
- (void)hotmobBannerReadyChangeSoundSettings:(NSNotification *)notification
{
    if ([notification.object boolValue]) {
        // Add handling when Hotmob Video Ads is mute.
    } else {
        // Add handling when Hotmob Video Ads is unmute.
    }
}
```

# Best Practice
Every app developers should ensure that the Hotmob Banner and Popup must match the following requirements:

1. A correct ad code should be used in every Hotmob Banner / Popup.
2. Banner should be reloaded for the following situations:
  * Changing Tabs
  * Changing page
  * Refresh the page in any ways
  * When Hotmob in-app browser was closed
  * When the app was resumed from background or sleep mode.
3. Avoiding calling the same banner or popup ad code repeatedly in a very short time range.
4. When changing page or tabs, the old banner must be removed / destroyed completely after page transition animation is finished.