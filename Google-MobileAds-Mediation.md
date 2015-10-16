# Introduction
This page shows how to implement Google Mobile Ads SDK with Hotmob SDK mediation support.

# Prerequisites
* Google Mobile Ads SDK v6.12.2 or below
* Google DFP account is needed.

# Installation
1. Install Google Mobile Ads SDK for iOS into your Xcode project.
2. Get the latest Hotmob SDK from Github.
3. Install Hotmob SDK into your project.

# Create Mediation Campaign in Google DFP
## Create Banner Campaign
1. In DFP control panel, go to “Inventory” and create Ad Unit on DFP  
  * Choose “Smart Banner” for “Size”  
  * After created ad unit, get the ad unit id from “Generate Tag”.  
2. Go to “Orders”, and create a new order.  
  * Use the ad unit created in step 1  
  * The inventory size should set to 320 x 50.  
3. Go to the order you have just created, and create a new line item.  
  * The inventory size should set to 320 x 50.  
  * Add the ad unit created in step 1 into targeting.  
4. Go to the line item you have just created, and create a new creative.  
  * Choose “SDK Mediation” at the first page.  
5. At the next page, fill in the following informations:  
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
6. Once the creative was created and and activated, the order will become in ready state. You need to wait for around 24 hours until the order was changed to delivering state.  
After the order was changed to delivering state, you can see the result of mediation.

## Create Interstitial Campaign
1. In DFP control panel, go to “Inventory” and create Ad Unit on DFP  
  * Choose “Smart Banner” for “Size”  
  * After created ad unit, get the ad unit id from “Generate Tag”.  
2. Go to “Orders”, and create a new order.  
  * Use the ad unit created in step 1  
  * The inventory size should set to 320 x 480.  
3. Go to the order you have just created, and create a new line item.  
  * The inventory size should set to 320 x 480.  
  * Add the ad unit created in step 1 into targeting.  
4. Go to the line item you have just created, and create a new creative.  
  * Choose “SDK Mediation” at the first page.  
5. At the next page, fill in the following informations:  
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
6. Once the creative was created and and activated, the order will become in ready state. You need to wait for around 24 hours until the order was changed to delivering state.  
After the order was changed to delivering state, you can see the result of mediation.

# Implementation
You can refer to Google Mobile Ads SDK for DFP Users on iOS for [banner](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/banner) and [popup](https://developers.google.com/mobile-ads-sdk/docs/dfp/ios/interstitial) implementation details.

[AKC.com](http://www.akc.com)