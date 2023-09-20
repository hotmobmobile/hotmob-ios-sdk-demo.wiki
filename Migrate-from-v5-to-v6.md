It is highly recommended to integrate SDK with the new integration guide to fully benefit from the new SDK bug fixes. The followings are the simplest way to upgrade to the latest SDK v5 from v4 with fewest code change.

## Assumption
1. The existing implementation is a normal SDK v5 integration using interface HotmobManager.

## Steps of Migration

SDK v6 Beta only upgraded target iOS version and plugins' version, there is no change in SDK classes.

### SDK Installation

Follow this guide to install the new SDK.

[https://github.com/hotmobmobile/hotmob-ios-sdk-demo/wiki/Installation-v6](https://github.com/hotmobmobile/hotmob-ios-sdk-demo/wiki/Installation-v6)

#### For integration with latest Google Mobile Ads SDK, update the params as the following

In `info.plist`:
```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-3940256099942544~1458002511</string>
<key>SKAdNetworkItems</key>
<array>
  <dict>
    <key>SKAdNetworkIdentifier</key>
    <string>cstr6suwn9.skadnetwork</string>
  </dict>
</array>
```



