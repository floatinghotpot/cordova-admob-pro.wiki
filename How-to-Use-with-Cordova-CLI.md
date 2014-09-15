Add the plugin to your cordova project with [Cordova CLI](https://cordova.apache.org/docs/en/edge/guide_cli_index.md.html#The%20Command-Line%20Interface):

```bash
cordova create <project_folder> com.<company_name>.<app_name> <AppName>
cd <project_folder>
cordova platform add android
cordova platform add ios

cordova plugin add com.google.cordova.admob

# copy the demo html file to www
rm -r www/*; 
cp plugins/com.google.cordova.admob/test/index.html www/

# connect device or run in emulator
cordova prepare; 
cordova run android; 
cordova run ios;

// or import into Xcode / eclipse
```
