# راه‌اندازی GitHub برای UltraFastNG

## ایجاد مخزن
1. در GitHub یک repository خصوصی با نام `UltraFastNG-Android` بسازید.
2. فایل ZIP پروژه را استخراج کنید.
3. تمام محتویات پوشه را در مخزن بارگذاری کنید؛ پوشه `.github/workflows` باید در ریشه باشد.
4. روی شاخه `main` commit کنید.

## ساخت خودکار APK
پس از push، از تب Actions اجرای `Android CI` را باز کنید. Workflow با JDK 17، Android SDK 35 و Gradle 8.9 فرمان `assembleDebug` را اجرا می‌کند.
اگر build موفق شود، فایل `UltraFastNG-debug-apk` در بخش Artifacts همان اجرای workflow قابل دریافت است.

## نکته مهم درباره وضعیت موتور
این workflow فقط ساخت APK نسخه فعلی را انجام می‌دهد. نسخه فعلی هنوز شامل باینری libXray و آداپتور عملیاتی آن نیست؛ بنابراین موفقیت CI به معنی آماده بودن اتصال VPN نیست.
برای نسخه عملیاتی باید نسخه دقیق libXray pin، AAR رسمی همان نسخه ساخته و API آن به آداپتور XrayEngine متصل شود. پس از آن تست روی دستگاه واقعی لازم است.

## حریم خصوصی مخزن
مخزن را Private نگه دارید. کانفیگ‌ها، UUIDها، کلیدها و لینک‌های اشتراک واقعی را در GitHub commit نکنید.
