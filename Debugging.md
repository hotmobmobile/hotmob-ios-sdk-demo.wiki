## FAQs
### How to check for ad double calls / hidden call?
Filter Logcat with `[NETWORK]` to trace all Hotmob SDK network request.
Ad requests are shown as `[NETWORK] new request: ...`. Check the number of ad request against the number of ads that is expected to show on that page.

If there is extra ad request, check the ad code or the identifier parameters in the request to trace which Hotmob object is the source of the calling.

If you are using auto-reload, check for the times of calling `setCurrentView()` and the show of `[RELOAD] change view (ViewA) -> (ViewB)` in Logcat as Hotmob SDK performs auto-reload only when page change is detected.

## SDK Debug Log

|Tag        |Description|
|-----------|-----------|
|`[RELOAD]` |Ad loading lifecycle and Auto-reload logic|
|`[NETWORK]`|Ad network requests|
|`[IDFA]`   |IDFA related logic|

### Log Examples

#### Ad Request
```
[NETWORK] new request: hotmob_ios_popup_internal, 33B75196-0F51-493C-92C7-7AF552401860, IDFA false, Google true, Preload true
```

#### Ad Display

##### Interstitial
```
[LaunchPopup] [RELOAD] load ad
```
##### Banner
```
[banner2] [RELOAD] load ad
```

#### Auto-reloading

##### Set Interstitial auto-reload
```
[RELOAD] Interstitial Popup is set to load when resume app
```

##### Set Banner auto-reload
```
[RELOAD] Banner DetailBanner is added to view (DetailPage))
```

##### Change Page
```
[RELOAD] change view (list) -> (detail)
[RELOAD] hide Banners in view (list)
[RELOAD] load Banners in view (detail)
```