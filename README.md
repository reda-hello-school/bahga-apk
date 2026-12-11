# بهجة — Android app

A Trusted Web Activity (TWA) wrapper around the garden at
https://reda-hello-school.github.io/bahga/ .

- Package: com.reda.bahga, version 1.0 (versionCode 1)
- Label: بهجة; launcher icon is the app's own plant-and-moon icon
- Only permission: INTERNET (normal, no prompt); minSdk 21, targetSdk 34
- It loads the live URL, so site updates reach installed copies without a rebuild.

## Releases

The signed APK is published as a release asset:
https://github.com/reda-hello-school/bahga-apk/releases/download/v1.0/Bahga-1.0.apk

## Rebuilding

1. JDK 17, Android SDK platform 34 and build-tools 34.0.0.
2. Decrypt the signing key: `signing/keystore.jks.enc` is AES-256-CBC, PBKDF2,
   200000 iterations, and its passphrase is the keystore store password held in
   the owner's vault entry "Bahga APK signing keystore" (agent entry).
   ```
   openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 \
     -in signing/keystore.jks.enc -out signing/keystore.jks -pass stdin
   ```
3. Build: `KS_PASS=<store password> gradle :app:assembleRelease`. The keystore
   alias is `bahga`; store and key passwords are the same value.
4. `.github/workflows/build.yml` is the same GitHub Actions build used for the
   other Hello School APKs; it needs the repository secret `KEYSTORE_PASS`.

## Source

The full source tree (Gradle files, manifest, resources, launcher icons,
workflow, and the encrypted keystore) is in `bahga-apk-source.zip` in this repo.

## Web assets

The matching manifest.webmanifest, 192/512 icons and og image live in the site
repo; this app's icon is generated from the same artwork so the browser install
and the APK agree.
