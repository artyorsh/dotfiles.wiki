## Zed

- `ln -s ~/repositories/dotfiles/.config/zed/settings.json ~/.config/zed/settings.json`

## React Native

[See instructions](https://reactnative.dev/docs/set-up-your-environment).

- [Install NVM](https://github.com/nvm-sh/nvm?tab=readme-ov-file#install--update-script)
- `nvm version-remote` > `nvm install {version}`
- `ln -s ~/repositories/dotfiles/Brewfile.dev ~/Brewfile.dev`
- `brew bundle --file=~/Brewfile.dev`
- The `JAVA_HOME` should automatically become available (via .zprofile)
- `sudo xcodebuild -license accept`
- Check that the .zprofile contains [required env vars](https://reactnative.dev/docs/set-up-your-environment?platform=android#installing-dependencies)

### Settings

- Android Studio > Settings > Appearance & Behavior > System Settings > Updates
  - Check for IDE updates (No)
  - Check for JDK updates (No)

### Test

- `g clone git@github.com:artyorsh/expo-template ~/repositories/expo-template`
- `cd ~/repositories/expo-template`
- Follow the setup instructions and run the build.
  - `cd android && ./gradlew assembleDebug`
  - `open ios/expotemplate.xcworkspace` > `⌘ + R`

## *

### Settings

- Docker Desktop > Settings > Update > Automatically check for updates (No)