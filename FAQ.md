# Temporally to pause the Popup reload since the third-party account process suck as Facebook login.

If your application is using the third party login solution like Facebook Login and the application will enter background and resumed when the logic process was finished.

On the Hotmob SDK auto-reload mechanism there will reload the Popup and reload the banner. The following instruction is about how to prevent the Popup reload in this situation.

1.) When your application will enter background since third-party account solution process. Please call
```objc
[HotmobManager enablePopupRefresh:NO];
```

2.) When the application is resumed active and the logic process is finished. Please resume the this setting.
```objc
[HotmobManager enablePopupRefresh:YES];
```