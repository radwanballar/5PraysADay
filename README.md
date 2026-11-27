# متابعة الصلوات الأسبوعية — مشروع التطبيق الأصلي (Android & iOS)

هذا المشروع مبني باستخدام **Capacitor** مع إضافة **Local Notifications** لتعمل إشعارات الصلوات يومياً **خارج التطبيق وبدون إنترنت تماماً**.

## الطريقة 1: استخراج ملف APK لأندرويد مجاناً عبر GitHub (بدون Android Studio)
1. أنشئ مستودعاً جديداً (Repository) على GitHub وارفع فيه جميع ملفات هذا المجلد (بما فيها مجلد `.github`).
2. افتح تبويب **Actions** في المستودع.
3. اختر **Build Android APK** ثم اضغط **Run workflow** (أو سيعمل تلقائياً بعد الرفع).
4. بعد نحو 3 دقائق، اضغط على التشغيل المكتمل وحمّل الملف **weekly-prayer-tracker-apk** (يحتوي على `app-debug.apk`).
5. أرسل ملف `app-debug.apk` للطلاب عبر واتساب أو تيليجرام ليثبتوه مباشرة على هواتف أندرويد.

## الطريقة 2: البناء محلياً (للمطورين)
```bash
npm install
npx cap add android
npx cap sync
npx cap open android
```
لبناء نسخة **iOS** (يتطلب جهاز Mac و Xcode):
```bash
npm install
npx cap add ios
npx cap sync
npx cap open ios
```
