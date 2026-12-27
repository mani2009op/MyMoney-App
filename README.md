# MyMoney v1.3.1 — Complete Edition (Old + New Combined)

## GitHub se Signed APK & In-App OTA Update Kaise Chalayein
1. Is ZIP ko extract karke saari files (`www/`, `assets/`, `version.json`, `package.json`, `capacitor.config.json`, `README.md`, `.github/workflows/build-apk.yml`) apni GitHub repository (`mani2009op/MyMoney-App`) ke root me upload/push karein.
2. GitHub Secrets verify karein: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
3. **Actions** tab me **Build Signed Release APK & OTA Bundle** run hone dein -> **Artifacts** se `MyMoney-Signed-Release-APK` download karke phone me install karein.
4. **Future In-App Updates:** Jab bhi `www/index.html` me koi change karein, bas `version.json` me `"version"` badha kar commit karein (jaise `"1.3.1"` -> `"1.3.2"`). Phone me app kholte hi update pop-up aayega aur app ke andar hi update ho jayega!
