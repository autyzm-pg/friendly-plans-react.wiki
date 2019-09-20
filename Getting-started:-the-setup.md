# General steps needed to set up the project on Android
1. Clone repository. Make sure to use `yarn` instead of `npm`. This project has only `yarn.lock` lockfile.

2. Install Android Studio: https://developer.android.com. In Android Studio open `PROJECT_ROOT/android` directory.

3. Install IDE to develop React Native App and open `ROOT_DIRECTORY` with it.

4. Check out the official React Native (CLI version) tutorial: https://github.com/facebook/react-native and install required dependencies. If you have already installed Node on your system, make sure it is Node 8.3 or newer. If you already have a JDK on your system, make sure it is version 8 or newer.
* If you are developing on `macOS` we recommend installing `Node`, `Watchman`, and `JDK` using `Homebrew`. Run the following commands in a Terminal after installing `Homebrew`:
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

5. Install React Native CLI: `npm install -g react-native-cli`

6. Download all `npm` dependencies using `yarn` in the root of the project.

7. Run Virtual Device from AVD Manager (Android 5.1 or latest) in Android Studio.

8. Run from command line: `react-native run-android` in the root of the project.