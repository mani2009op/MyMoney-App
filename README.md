# MyMoney — Personal Finance Manager (Signed APK via GitHub Actions)

## GitHub se Signed APK kaise banayein (Step-by-Step)

1. **Keystore (.jks) banayein:**
   Kisi bhi terminal / Termux / Java me yeh command chalayein:
   ```bash
   keytool -genkey -v -keystore mymoney-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias mymoney
   ```

2. **Keystore ko Base64 text me badlein:**
   - Linux / Mac / Termux: `base64 -w 0 mymoney-release.jks > keystore.txt`
   - Windows PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("mymoney-release.jks")) | Out-File -Encoding ascii keystore.txt`

3. **GitHub Repo me ZIP ki saari files upload karein:**
   - GitHub par ek naya repo banayein (e.g. `MyMoney-App`).
   - Is ZIP ko extract karke saari files (including `.github/workflows/build-apk.yml`) repo ke root me upload karein.

4. **GitHub Secrets add karein:**
   Repo ke **Settings -> Secrets and variables -> Actions -> New repository secret** me jaakar yeh 4 secrets daalein:
   - `KEYSTORE_BASE64`: `keystore.txt` ka poora text paste karein
   - `KEYSTORE_PASSWORD`: Aapka keystore password
   - `KEY_ALIAS`: `mymoney`
   - `KEY_PASSWORD`: Aapka key password

5. **Signed APK Download karein:**
   - GitHub repo ke **Actions** tab me jayein -> **Build Signed Release APK** workflow run hone dein (ya **Run workflow** dabayein).
   - Build complete hone ke baad **Artifacts** section se `MyMoney-Signed-Release-APK` download karein!
