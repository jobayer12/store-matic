STORE MATIC - APK / PLAY STORE BANANOR DHAPE DHAPE
===================================================

A. BIKRIR AGE (ZARURI)
1. www/index.html e FB_CONFIG er moddhe nijer Firebase config boshao (apiKey sudhu fnaka thakle DEMO mode cholbe,
   tahole online backup kaj korbe na). Firebase Authentication e Email/Password chalu, Firestore rules set korte hobe
   (rules index.html er upore comment e lekha ache).
2. Ei file ta android/app/src/main/assets/public/index.html te o copy koro, ba GitHub Actions e `npx cap sync android`
   nijei copy kore dibe.
3. Privacy Policy page banao (Play Store e lage, karon app phone number o customer er hisab rakhe).

B. TEST APK (debug)
   GitHub e project push koro -> Actions -> "Build Android APK" -> Run workflow -> StoreMatic-APK download.
   Eta shudhu test er jonno, Play Store e hobe na.

C. SIGNING KEY BANANO (ekbar-i, ar kokhono hariyo na!)
   keytool -genkey -v -keystore release.keystore -alias storematic -keyalg RSA -keysize 2048 -validity 10000
   Ei file ar password HARALE app update dewa jabe na. Onno jayegay backup rekho. GitHub e commit koro na.
   Base64 banao:  base64 -w0 release.keystore   (Mac: base64 -i release.keystore)

D. GITHUB SECRETS (Settings -> Secrets and variables -> Actions)
   KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS (storematic), KEY_PASSWORD

E. RELEASE BUILD
   Actions -> "Build Release (signed AAB + APK)" -> Run workflow (version_code protibar baro: 1, 2, 3...)
   Download: app-release.aab (Play Store er jonno), app-release.apk (nijer phone e test / sidhe dewar jonno)

F. PLAY STORE E DEWA
   1. play.google.com/console e Developer account (ekbar ~$25 fee).
   2. Create app -> .aab upload -> store listing: naam, description, 512x512 icon, 1024x500 banner, screenshots.
   3. Privacy policy link, Data safety form, Content rating, Target audience.
   4. Review er por publish. Prothombar kichu din lagte pare.
   Onno marketplace (Samsung, Huawei, Bangladeshi store) e shadharonoto .apk dile hoy.

G. KICHU JINIS
   - App icon ekhono Capacitor er default. Nijer logo diye replace koro (android/app/src/main/res/mipmap-*).
   - Google Fonts ekhon internet theke ashe; offline e default font dekhabe.
   - Bikrir ageh onno kono phone e bhalo kore test koro (register, login, backup, restore).
