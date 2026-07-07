# Kronolojik Kayıt Defteri - Android APK Projesi

Bu paket, HTML uygulamasını Android WebView içinde çalıştıran APK üretime hazır Android Studio projesidir.

## APK üretme

1. Android Studio'yu açın.
2. `kronolojik-kayit-defteri-android` klasörünü proje olarak açın.
3. Gradle senkronizasyonunun bitmesini bekleyin.
4. Menüden: `Build > Build Bundle(s) / APK(s) > Build APK(s)`
5. APK dosyası genelde şu klasörde oluşur:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Notlar

- Uygulama verileri cihazda WebView `localStorage` içinde saklanır.
- JSON içe aktarma desteklenir.
- JSON dışa aktarma Android tarafında uygulamanın dosya alanına kaydedilir.
- Tasarım Tailwind CDN kullandığı için ilk açılışta internet gerekebilir.
- Tam offline sürüm istenirse Tailwind sınıfları sade CSS'e çevrilmelidir.

## Paket bilgisi

- Application ID: `com.semih.kronolojikkayitdefteri`
- Minimum Android: API 23
- Target SDK: 35
- Sürüm: 1.0
