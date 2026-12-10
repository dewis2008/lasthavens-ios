# LastHavens for iPhone

Play [LastHavens](https://lasthavens.com/play) in a full-screen, landscape app for iPhone. The app loads the web game in a `WKWebView` and requires an internet connection. If the game fails to load, you can retry or open it in your browser.

## Build and run locally

Use a Mac with Xcode and XcodeGen. The app targets iOS 18.0 or later.

```sh
brew install xcodegen
xcodegen generate
open LastHavens.xcodeproj
```

In Xcode, select the `LastHavens` scheme and an iPhone simulator, then press **⌘R**. To run on a physical iPhone, select your signing team under **Signing & Capabilities** and choose your device as the destination.

## Download the build artifact

The [Build iPhone IPA workflow](../../actions/workflows/build-ipa.yml) runs on pushes and can also be started manually. Open a successful run and download the `LastHavens-iPhone` artifact to get `LastHavens.ipa`.

The IPA is unsigned. Sign the app with an appropriate provisioning profile before installing it on an iPhone.
