# PICO APP — بسته آغاز ساخت اندروید

این بسته یک پروژه Flutter اولیه با رابط فارسی RTL است. این نسخه هنوز به ESP32، دوربین، کارت SD یا حسگرها متصل نیست و کنترل موتورها فعال نیست.

## ساخت APK با GitHub Actions

1. محتوای پوشه `pico_app` را در ریشه مخزن GitHub بارگذاری کنید.
2. فایل گردش‌کار موجود در `.github/workflows/android.yml` نیز باید در همان مسیر مخزن قرار گیرد.
3. در زبانه Actions، اجرای گردش‌کار `Build PICO APP APK` را بررسی کنید.
4. پس از موفقیت، APK در بخش Artifacts همان اجرای workflow قرار می‌گیرد.

برای ساخت محلی: `flutter pub get` سپس `flutter build apk --release`.
