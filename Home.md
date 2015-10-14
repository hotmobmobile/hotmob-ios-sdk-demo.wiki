# Welcome to the hotmob-ios-sdk wiki!
This page introduces the features and requirements for implementing Hotmob iOS SDK.

## Features
* **Ordinary Banner with Dynamic height**
  * Support HTML and Image
  * Support Direct Click Functions
* **Popup**
  * Support HTML and Image
  * Support Direct Click Functions
  * Support Video Ad
* **Direct Click Functions**
  * Click to External Browser
  * Click to Google Play Store
    * With optional message prompt
  * Click to Dial
    * With optional message prompt
  * Click to SMS
    * With optional message prompt
  * Click to In-app Browser
  * Click to Video (With In-app video player)
  * Click to YouTube
* **In-app Browser**
  * Support Direct Click Functions
  * Share the In-app Browser web page through:
    * E-mail
    * SMS
    * Facebook
  * Open the In-app Browser web page in External Browser
* **Video Ad**
  * Support mp4 and 3gp (mp4 is recommended)
  * A Square-size campaign view
    * Support HTML and image
    * Support Direct Click Functions
  * Video is sound off in default
  * Share the video ad through:
    * E-mail
    * SMS
    * Facebook

## System Requirements
* iOS 6.0 or above
* Xcode 6.0 or above (Xcode 7.0 or above is recommended)

## User Requirements
Every app developers should ensure that the Hotmob Banner and Popup must match the following requirements:
* A correct ad code should be used in every Hotmob Banner / Popup.
* Banner should be reloaded for the following situations:
  * Changing Tag
  * Changing page
  * Refresh the page in any ways
  * When Hotmob in-app browser was closed
  * When the app was resumed from background or sleep mode.
* Avoiding calling the same banner or popup ad code repeatly in a very short time range.
* When changing page or tags, the old banner must be removed / destroyed completely after page transition animation is finished.
* Hotmob Popup or In-app Browser must be removed when the app is in background state.
* Hotmob Popup must be called when the app was resumed in any situation