Assume you are familiar with IBM worklight, and know how to add a cordova plugin to worklight project. If not yet, please read the [training material from IBM](http://public.dhe.ibm.com/software/mobile-solutions/worklight/docs/v620/07_03_iOS_-_Adding_native_functionality_to_hybrid_application_with_Apache_Cordova_plugin.pdf)

If you are not a big fan of worklight, try cordova CLI or Intel XDK, it will be much easier.

### Download the plugin ###

Download the [ZIP file from github](https://github.com/floatinghotpot/cordova-admob-pro/archive/master.zip).
Unzip and you will find following files:

* **plugin.xml**, the definition file to tell cordova or plugman CLI how to handle the contained files. (read this file, you will know where to copy related file)

* **www/AdMob.js**, the javascript API interface, wrapper to call cordova.exec()

* src/android/cordova-admob.jar, the java native code to implement the API.
* src/android/google-play-services.jar and version.xml, the google play service SDK.
* src/ios/CDVAdMob.*, the objective-C native code wrapper to call the APIs.
* src/ios/AdMobAds.framework, the AdMob SDK and native code to implement the API.

### Add plugin reference to config.xml ###

* Android, res/xml/config.xml:
```xml
    <feature name="AdMob">
        <param name="android-package" value="com.google.cordova.admob.AdMob" />
    </feature>
```

* iOS, config.xml is located in the native folder of the iOS environment.
```xml
    <feature name="AdMob">
        <param name="ios-package" value="CDVAdMob" />
    </feature>
```

## Add Android Native Code to Project ##

* Copy cordova-admob.jar and google-play-services.jar to libs/.

* Copy version.xml to res/values/.

## Add iOS Native Code to Project ##

* Copy CDVAdMob.h, CDVAdMob.m, and AdMobAds.framework to native folder.
* Open the project with Xcode, add AdMobAds.framework in frameworks (in Phase Settings).
* In Xcode, go to Build Settings, change the search paths for Library and Framework to:
$(SRCROOT)/** $(SRCROOT)/Frameworks"/** $(LOCAL_LIBRARY_DIR)/Frameworks/** $(PROJECT_DIR)/** $(PROJECT_DIR)/Frameworks/**

Then build and run.

### Call the javascript API ###

Check the AdMob.js, find cordova.exec() related code, for example:
```javascript
admobExport.createBanner = function(args, successCallback, failureCallback) {
	var options = {};
	if(typeof args === 'object') {
		for(var k in args) {
			if(k === 'success') { if(args[k] === 'function') successCallback = args[k]; }
			else if(k === 'error') { if(args[k] === 'function') failureCallback = args[k]; }
			else {
				options[k] = args[k];
			}
		}
	} else if(typeof args === 'string') {
		options = { adId: args };
	}
	cordova.exec( successCallback, failureCallback, 'AdMob', 'createBanner', [ options ] );
};
```
Comparing it with the training content, you will know how to call it in your javascript code.

### Credits ###

Thanks to [Kevin Gurden](https://github.com/KevinGurden), for fighting through the way using AdMob Plugin Pro in IBM worklight, as worklight does not support importing Cordova plugins directly.


