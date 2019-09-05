# General steps needed to set up the project
Check out the official React Native (CLI version) tutorial:
https://facebook.github.io/react-native/docs/getting-started

1. Install Android studio (I have pretty old 3.1 version ). In Android studio open `PROJECT_ROOT/android directory`.
2. Instal visual studio code or other IDE to develop React Native app (I use Pycharm which has support for it, I guess all JetBrains tools with payed subscription should have) and open `ROOT_DIRECTORY` with it.
3. install `react-native tools`
4. Install Node.js: https://nodejs.org/en/download
5. Instal yarn: `npm install -g yarn`
6. create file `keystore.properties` in `PROJECT_ROOT/android` with (exactly those strings):  
`storePassword=<password>`   
`keyPassword=<password>`   
`keyAlias=<key-alias>`  
`storeFile=firebase-admin.json`

7. Create/update `local.properties` in `PROJECT_ROOT/android` with (put path to Android sdk in place of mine):
`sdk.dir=/Users/username/Library/Android/sdk/`
8. Get `google-services.json` file and put it into `PROJECT_ROOT/android/app`
9. Get `firebase-admin.json` and put it into `PROJECT_ROOT/`
10. Run emulator from avd manager in Android studio, api 24
11. Run from command line: `react-native run-android`
12. Metro bundler should start, app is installed
13. Run test: `yarn test`