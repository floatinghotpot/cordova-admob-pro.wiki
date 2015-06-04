Add plugin:

```bash
meteor add cordova:com.google.cordova.admob
```

Run the simluator (iOS): ```bash
meteor run ios
```

or (Android), ```bash
meteor run android
```

Also, make sure that your code is in Meteor.startup(), to ensure that the Cordova plugin is available.

```javascript
eteor.startup(function () {
  if (Meteor.isCordova) {
    if (AdMob) {
      AdMob.createBanner( {
        adId: 'ca-app-pub-xxx/xxx',
        position: AdMob.AD_POSITION.BOTTOM_CENTER,
        isTesting: true,
        autoShow: true,
        success: function() {
          console.log("Received ad");
        },
        error: function() {
          console.log("No ad received");
        }
      });
    } else {
      console.log("No Admob");
    }
  } else {
    console.log("No Cordova ");
  }
}
```