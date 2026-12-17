name: Build APK
on:
  push:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.5

      - name: ZIP ni ochish
        run: unzip -q iOSLauncher.zip

      - name: APK yig'ish
        working-directory: iOSLauncher
        run: gradle assembleDebug --no-daemon

      - uses: actions/upload-artifact@v4
        with:
          name: iOSLauncher-apk
          path: iOSLauncher/app/build/outputs/apk/debug/app-debug.apk
