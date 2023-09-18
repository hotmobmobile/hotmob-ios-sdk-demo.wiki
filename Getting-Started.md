# Getting Started
This document describes the detailed process of integrating the Hotmob SDK with your mobile application. If you have any questions, don't hesitate to email us at sdk.support@hot-mob.com  

Here are the basic integration steps:  
1. Download the Hotmob SDK  
2. Add the SDK into your Xcode project.  
3. Create and enable banner and/or popup ads.  

# Download the Hotmob iOS SDK
The current version of the SDK is v6.0.0
Download the latest SDK [here](https://github.com/hotmobmobile/hotmob-ios-sdk/archive/master.zip).

# Integrate the Hotmob iOS SDK
1. Import the SDK into Xcode  
  * Open the project. Right click on your project, and then choose “Add Files to [Your project name]”.  
  * Select “HotmobSDK.bundle”, "HotmobSDK.a" and "HotmobManager.h". Choose “Copy items into destination group’s folder (if needed)” and “Create groups for any added folders”.  And then click “Add”.  
  * You will see the following files were imported into your project.  
2. In “Info” tab, add “View controller-based status bar appearance” key, set the type to “Boolean”, and set the value to “NO”.  
3. In "Build Settings", add `-ObjC` into "Other Linker Flags".  
  ![](http://wap.hot-mob.com/githubimg/screencap_other_linker_flags.png)  


# Settings for Non-ARC projects
Hotmob iOS SDK only supports projects with Automatic Reference Counting (ARC).  

If your mobile application does not support ARC, you should enable ARC.  

1. In "Build Settings", set the value to "NO" for "Objective-C Automatic Reference Counting".  
  ![](http://wap.hot-mob.com/githubimg/image017.png)  
2. If your application contains file does not support ARC, add `-fno-objc-arc` to those files.  
  * In "Build Phases", choose "Compile Sources".  
  * Double click on the files does not support ARC. Add `-fno-objc-arc` in the dialog.  
    ![](http://wap.hot-mob.com/githubimg/image018.png)