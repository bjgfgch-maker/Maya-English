# Maya English

Aplikasi belajar bahasa Inggris. `appId` aplikasi Android: `com.mayaenglish.app`.

## Mengunduh APK

Setelah workflow **Build APK** berhasil, buka tab **Actions**, pilih run yang selesai, lalu unduh artifact **Maya-English-APK**. Ekstrak artifact ZIP untuk mendapatkan `Maya-English.apk`.

## Membuat rilis

Buat dan dorong tag versi yang diawali `v`, misalnya:

```sh
git tag v1.0.0
git push origin v1.0.0
```

Workflow akan membangun APK dan melampirkan `Maya-English.apk` ke GitHub Release untuk tag tersebut.
