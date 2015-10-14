# Installation

This guides shows you how to install Hotmob iOS SDK into your project.

## Prerequisites

* Xcode 6.0 or above is required
* Developing for iOS 6.0 or above

## Installation

### Install Hotmob SDK

1. Download Hotmob iOS SDK from Github.

2. Import the SDK into Xcode
 * Open the project. Right click on your project, and then choose “Add Files to <your project name>”.
 * Select “HotmobSDK.bundle” and “hotmob” folder, choose “Copy items into destination group’s folder (if needed)” and “Create groups for any added folders”.  And then click “Add”.
 * You will see the following files were imported into your project.

### Modify Project Settings

1. Select the project target. In “App Icons and Launch Images” section, set a new launch images source

2. Add the launch images for the following devices:
 * Retina HD 5.5 for iPhone Portrait – iOS 8, 9
 * Retina HD 4.7 for iPhone Portrait – iOS 8, 9
 * Retina HD 5.5 for iPhone Landscape – iOS 8, 9
 * Retina 4 for iPhone Portrait – iOS 7, 8, 9

 If your application supports iOS 6, also add the launch images for the following item:
 * Retina 4 for iPhone Portrait – iOS 5, 6

3. In “Info” tab, add “View controller-based status bar appearance” key, set the type to “Boolean”, and set the value to “NO”.

4. Under “Copy Bundle Resources”, please verify “HotmobSDK.bundle” exists.
 If it does not exist, please make sure that you have done the step in “Install Hotmob SDK“.

5. Under “Link Binary With Library”, you should able to see “HotmobSDK.a” exists.
 If it does not exist, please make sure that you have done the step in “Install Hotmob SDK“.

6. Go to “Build Settings” and enable Automatic Reference Counting (ARC).

7. If your project contains any execution files do not compiled with ARC, please add the additional compiler flags.
 * Select the files do not compiled with ARC and then press Enter key.
 * Add the following string into Compiler Flags:
 `-fno-objc-arc`

8. If you are using Xcode 6.0 or above in your development, the Hotmob iOS SDK is incorporated into the project, you should now be able to rebuild your project without any error.

### Additional Settings for using Xcode 5.1

_**Remarks: If you are using Xcode 6.0 or above in your development, you can ignore the actions in this section.**_

1. Go to “Build Settings” and set the Build Architectures to the following item instead of “Standard Architectures”:
 * armv7
 * arm64

2. Now the Hotmob iOS SDK is incorporated into the project, you should now be able to rebuild your project without any error.

## What’s next?

When the above process succeed, you can implement Hotmob Banner or Popup.

