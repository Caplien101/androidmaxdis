# Alarm Maxdis (Android)

Aplikasi native Android (Kotlin + Jetpack Compose) dari desain Stitch "Alarm Maxdis".

- **Alarm**: 4 jadwal default (09:00, 13:00, 20:00, 03:00), toggle aktif/nonaktif tersimpan, berbunyi tepat waktu (AlarmManager.setAlarmClock), berulang setiap hari, dijadwalkan ulang setelah reboot.
- **Timer PLU**: menit = PLU ÷ 12, preset 12/24/36/60, mulai/jeda/reset, cincin hitung mundur, notifikasi berbunyi saat selesai walau app ditutup.
- Tema terang & gelap sesuai design system (cobalt + amber).

## Cara build APK
**Android Studio**: File > Open folder ini > tunggu sync > Build > Build APK(s).
Hasil: `app/build/outputs/apk/debug/app-debug.apk`

**Command line** (butuh JDK 17 + Android SDK): `gradle assembleDebug` (Gradle 8.10+)

**Tanpa install apa pun**: upload folder ini ke repo GitHub; workflow `Build APK` akan membuat APK di tab Actions > Artifacts.

Min Android 8.0 (API 26).
