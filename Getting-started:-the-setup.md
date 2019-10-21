# General steps needed to set up the project on Android
1. Clone repository. 

2. Check out the official React Native (CLI version) tutorial and install required [dependencies](https://facebook.github.io/react-native/docs/getting-started). 

* If you have already installed Node on your system, make sure it is Node 8.3 or newer. If you already have a JDK on your system, make sure it is version 8 or newer.

* If you are developing on `macOS` we recommend installing `Node`, `Watchman`, and `JDK` using [Homebrew](https://brew.sh/). Run the following commands in a Terminal after installing `Homebrew`:
```
brew install yarn
brew install node
brew install watchman
brew tap AdoptOpenJDK/openjdk
brew cask install adoptopenjdk8
```
* If you are developing on `Windows` we recommend installing `Node` and `Python2` via `Chocolatey`, a popular package manager for `Windows`. Open an Administrator Command Prompt, then run the following command:
```
choco install -y nodejs.install python2 jdk8 yarn
```

* Install React Native CLI: `npm install -g react-native-cli`


* Install Android Studio: https://developer.android.com. In Android Studio import project from `friendly-plans-react/android` directory. [In case of problem with "manifestOutputDirectory"](https://stackoverflow.com/questions/56033532/android-studio-3-4-0-3-4-2-gradle-error-no-value-has-been-specified-for-propert)

3. Install your favourite IDE to develop React Native App and open `friendly-plans-react` with it.

4. Download all dependencies by executing `yarn install` in the terminal in the root of the project. Make sure to use `yarn` instead of `npm`. This project has only `yarn.lock` lockfile.

5. Run Virtual Device from [AVD Manager](https://developer.android.com/studio/run/managing-avds) (Android 5.1 or latest) in Android Studio. 
* If you have a problem and do not see Tools->AVD Manager, then create a new dummy android project through "Start a new Android Studio Project". It will download the needed tools.

6. Run from command line: `react-native run-android` in the root of the project.


In case of problems check this: https://facebook.github.io/react-native/docs/0.60/troubleshooting