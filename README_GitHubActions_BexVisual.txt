GITHUB ACTIONS — BEX VISUAL (APK AUTO BUILD)

1) Salin berkas ini ke repo-mu:
   - .github/workflows/android-debug.yml
   - .github/workflows/android-release.yml

2) (Opsional) Parameterisasi BASE_URL:
   - Di GitHub repo: Settings → Variables → Actions → New variable → BASE_URL
     (isi dengan URL server proxy Gemini kamu, mis. https://bex-visual.onrender.com/ )
   - Di app/build.gradle tambahkan, di dalam android { defaultConfig { ... } }:
       buildConfigField "String", "BASE_URL", ""${System.getenv('BASE_URL') ?: 'https://example.com/'}""
     Lalu di kode Kotlin pakai: BuildConfig.BASE_URL

3) Untuk build RELEASE (signed):
   - Buat keystore:
       keytool -genkeypair -v -keystore bex-release.jks -alias bex -keyalg RSA -keysize 2048 -validity 36500
   - Ubah ke base64 dan simpan sebagai Secret:
       KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD
   - Jalankan workflow "Build APK Release".

4) Hasil APK ada di tab Actions → Workflow → Artifacts (download).

TIPS:
- Pastikan proyek bisa dibuild dengan: ./gradlew assembleDebug (lokal atau CI)
- Jika butuh Gradle 8.x, cek gradle-wrapper.properties (distributionUrl).
- Jika butuh proguard, edit proguard-rules.pro.
