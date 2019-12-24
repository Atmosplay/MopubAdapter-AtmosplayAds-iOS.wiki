Welcome to the MopubAdapter-AtmosplayAds-iOS wiki!

# OverView
The following instructions apply to publishers looking to mediate their Mopub inventory to the Atmosplay ad platform.   
This document provides instructions on how to integrate the Atmosplay SDK via Mopub.   
The Atmosplay SDK provides ad formats including Interstitial, Banner and Rewarded Video.  

# Get Started
Before integrating the Atmosplay SDK via Mopub, please follow the instructions below:

1. For Mopub SDK integration instructions, please refer to Mopub SDK integration [documentation](https://developers.mopub.com/publishers/ios/).  
2. Please read Atmosplay's [publisher document](https://github.com/Atmosplay/Help-Center-for-Publisher/blob/master/guides.md). There introduces how to create App ID, AdUnitID in Atmosplay.

## Install the Mopub-Atmosplay-iOS Adapter using CocoaPods

- The simplest way to import the SDK into an iOS project is to use CocoaPods. Open your project's Podfile and add this line to your app's target:  
```
pod 'MoPub-AtmosplayAds-Adapters'
```

- Then from the command line run:  
```
pod install --repo-update
```

- Finally open your app's .xcworkspace file to launch Xcode. Use this file for all development on your app.

# Configure MoPub to use Atmosplay  

To specify a custom event using the mopub.com webpage, please complete the following steps:  

1. Go to the Networks tab, then click New network.

<img src='resources/new_network.png'>

2. Select Custom SDK network and enter the network creation interface.

<img src='resources/custom_sdk_network.png'>

3. Configure Class Name And Parameters.
	- For the Class Name, Please enter Atmosplay Adapter Class Name.
		- Banner
		```
		AtmosplayBannerCustomEvent
		```
		- Interstitial
		```
		AtmosplayInterstitialCustomEvent
		```
		- rewardedVideo
		```
		AtmosplayRewardedVideoCustomEvent
		```

	- The parameters are in Json format. Please keep in mind that the parameters cannot contain spaces and is case sensitive. The parameters for each ad format can be found in the descriptions following this section.

	```
	{"AppID":"YOUR_APP_ID","AdUnitID":"YOUR_ADUNIT_ID"}
	```

<img src='resources/app_adunit_setup.png'>

# TestID
| Ad Format     | App_ID                               | Ad_Unit_id                           |
| ------------- | ------------------------------------ | ------------------------------------ |
| RewardedVideo | A650AB0D-7BFC-2A81-3066-D3170947C3DA | BAE5DAAC-04A2-2591-D5B0-38FA846E45E7 |
| Interstitial  | A650AB0D-7BFC-2A81-3066-D3170947C3DA | 0868EBC0-7768-40CA-4226-F9924221C8EB |
| Banner        | A650AB0D-7BFC-2A81-3066-D3170947C3DA | A49521F3-339D-994F-FC80-F9C4170AA0CF |





