# Native Video Ads Integration for iOS
This document describes the detail process of integrating the Hotmob Banner and Popup Ad with Native Video Ads into your mobile application.

# Prerequisites
* Integrated Hotmob iOS SDK into your application project.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-ios-sdk/archive/master.zip).

# Basic Integration
For Banner integration, please refer to "[Integrating Banner](https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Integrating-Banner)".

For Popup integration, please refer to "[Integrating Popup](https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Integrating-Popup)".

The [Integrating Banner](https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Integrating-Banner) can help to integrate the basic Native video Ads. If want to have the auto play or pause function when scroll-on or scroll-off screen can reference the following coding.

If the superview of the banner your added is the subclass of `UIScrollViewController` and the banner need to have the auto play or pause function. Can add the following code to ViewController. 

```objectivec
#pragma mark - UIScrollViewDelegate
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
  [HotmobManager calculateBannerPositionWithView:scrollView cellItems:self.tableView.visibleCells forVideoAdsBannerCell:_bannerViewCell andBanner:_bannerView];
}
```

`+ (void)calculateBannerPositionWithView:(UIScrollView *) cellItems:(NSArray *) forVideoAdsBannerCell:(UIView *) andBanner:(UIView *);` is going the calculate the banner is that fully showing on screen if not the manager will pause the video.

```objectivec
#pragma mark - HotmobManagerDelegate
- (void)didShowBanner:(id)obj {
      [self.tableView reloadRowsAtIndexPaths:@[[NSIndexPath indexPathForRow:11 inSection:0]] withRowAnimation:UITableViewRowAnimationFade];
      [HotmobManager calculateBannerPositionWithView:self.tableView cellItems:self.tableView.visibleCells forVideoAdsBannerCell:_bannerViewCell andBanner:_bannerView];
}
  ```

When the delegate `- (void)didShowBanner:` is fired need to though this function to check the video position and play or pause the video.



# Handling when Native Video Ads Play Sound
Hotmob Native Video Ads can play the Video Ads with sound playing. When there is other audio source playing sound, the sounds from Native Video Ads and the audio source will be overlapped.

When Native Video Ads need to play sound or stop play sound `- (void)hotmobBanner:(id)obj isReadyChangeSoundSettings:(BOOL);` will fired. Affiliate need to pause audio streaming in your application.

If that have any question on this part. Please contact us.