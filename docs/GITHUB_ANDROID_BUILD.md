# GitHub Actions — signed APK & AAB (Quick eBazaar Customer)

Workflow: `.github/workflows/android-build.yml`  
Package: `com.pt.quickebazaar`  
Keystore (local): `prt.jks` — **never commit** the `.jks` file.

## 1. GitHub secrets (this repo)

**Settings → Secrets and variables → Actions → New repository secret**

| Secret name | Value |
|-------------|--------|
| `ANDROID_KEYSTORE_BASE64` | Base64 of `prt.jks` (see below) |
| `ANDROID_KEYSTORE_PASSWORD` | Keystore password |
| `ANDROID_KEY_PASSWORD` | Key password (often same as store password) |
| `ANDROID_KEY_ALIAS` | Alias from `keytool -list -keystore prt.jks` |

Encode keystore on Mac:

```bash
base64 -i /Users/amityadav/Projects/prt.jks | pbcopy
```

Paste into `ANDROID_KEYSTORE_BASE64` (no line breaks).

## 2. Run build

- Push to `main` / `master`, or  
- **Actions → Build Customer Android APK + AAB → Run workflow**

## 3. SHA-1 / SHA-256 (Firebase)

After a successful workflow run, open the job log step **Print release SHA-1 and SHA-256**.

Copy `SHA1:` and `SHA256:` into **Firebase Console** → project **quick-ebazaar** → each Android app (`com.pt.quickebazaar`, vendor, delivery) → **Add fingerprint**.

Same values for all three apps if you sign with the same `prt.jks`.

Then download an updated `google-services.json` if Google Sign-In OAuth clients are regenerated.

## 4. Download

**Actions → latest run → Artifacts**

- `quickebazaar-customer-release-aab` → Play Store  
- `quickebazaar-customer-release-apk` → direct install / testing  

## 5. Local release build (optional)

```bash
cp /path/to/prt.jks android/upload-keystore.jks
cp android/key.properties.example android/key.properties
# Edit android/key.properties with real passwords and alias
flutter build appbundle --release
flutter build apk --release
```

Same four secrets must be added to **Quick-eBazaar-Vendor** and **Quick-eBazaar-Delivery** repos (each repo has its own Actions secrets).