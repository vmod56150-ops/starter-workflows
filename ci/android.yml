name: Build AuraCam Pro APK
on:
  workflow_dispatch:
  push:
    branches: [ main ]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -q AntiReflectionV6_Source.zip && bash setup.sh
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.9' }
      - run: gradle assembleDebug
        working-directory: AntiReflectionV6
      - uses: actions/upload-artifact@v4
        with: { name: AuraCam-Pro-DSLR-APK, path: AntiReflectionV6/app/build/outputs/apk/debug/app-debug.apk }
