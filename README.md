# Build-Stock-Conviction
Mô hình chứng khoán 
name: Build Stock Conviction v3 APK

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build-apk:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Verify repo layout
        run: |
          test -f assets/www/index.html
          test -f scripts/build_stock_conviction_v3_apk.sh

      - name: Setup JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Setup Android SDK (API 36)
        uses: android-actions/setup-android@v3

      - name: Prepare workspace & run build script
        env:
          ANDROID_JAR: /usr/local/lib/android/sdk/platforms/android-36/android.jar
          BUILD_TOOLS: /usr/local/lib/android/sdk/build-tools/36.0.0
        run: |
          set -euo pipefail
          SDK_ROOT="${ANDROID_SDK_ROOT:-${ANDROID_HOME:-/usr/local/lib/android/sdk}}"
          JAR_PATH="$(find "$SDK_ROOT/platforms" -name "android.jar" | sort -V | tail -n 1)"
          BT_PATH="$(find "$SDK_ROOT/build-tools" -maxdepth 1 -mindepth 1 | sort -V | tail -n 1)"

          mkdir -p "$HOME/StockConviction_v3_APK/assets" "$HOME/storage/shared/Download"
          cp -f assets/www/index.html "$HOME/StockConviction_v3_APK/assets/index.html"
          cp -f assets/www/index.html "$HOME/storage/shared/Download/Stock_Conviction_v3_Complete.html"

          chmod +x scripts/build_stock_conviction_v3_apk.sh
          ANDROID_JAR="$JAR_PATH" BUILD_TOOLS="$BT_PATH" bash scripts/build_stock_conviction_v3_apk.sh

          APK_OUT="$HOME/StockConviction_v3_APK/dist/Stock_Conviction_v3_Complete.apk"
          test -f "$APK_OUT"
          mkdir -p dist
          cp -f "$APK_OUT" dist/Stock_Conviction_v3_Complete.apk
          "$BT_PATH/apksigner" verify --verbose dist/Stock_Conviction_v3_Complete.apk

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: Stock-Conviction-v3-APK
          path: dist/Stock_Conviction_v3_Complete.apk
          if-no-files-found: error
