# فال شیخ بهایی — Android rebuild

پروژه بازسازی‌شده به صورت WebView native Android، با ساخت APK از طریق GitHub Actions (بدون نصب Android Studio).

## ساخت APK آنلاین
1. فایل ZIP را استخراج کنید.
2. در GitHub یک repository جدید ایجاد کنید.
3. محتویات این پوشه را در repository آپلود کنید (پوشه `.github` نیز باید آپلود شود).
4. در repository به Actions بروید و workflow «Build Android APK» را اجرا کنید (یا پس از push اجرا می‌شود).
5. پس از پایان سبز workflow، در صفحه اجرا بخش Artifacts فایل `SheykhBahai-debug-apk` را دانلود و APK داخل ZIP را روی گوشی نصب کنید.

این APK در workflow به صورت debug امضا می‌شود و برای نصب شخصی مناسب است.
