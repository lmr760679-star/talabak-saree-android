# تطبيق طلبك سريع (Talabak Saree) - البناء السحابي عبر GitHub Actions

هذا المشروع مهيأ لبناء ملف **APK** سحابياً تلقائياً عبر **GitHub Actions** من الهاتف أو الحاسوب دون الحاجة لتثبيت Android Studio محلياً.

## خطوات البناء السحابي من الهاتف:

1. أنشئ مستودعاً جديداً على **GitHub** (يفضل أن يكون باسم `talabak-saree-android`).
2. ارفع محتويات مجلد `talabak-saree-android` (بما في ذلك مجلد `.github/workflows/build.yml` ومجلد `www` وملفي `package.json` و`capacitor.config.json`) إلى جذر المستودع.
3. ادخل إلى تبويب **Actions** في المستودع.
4. اختر سير العمل **Build Talabak Saree Android APK**، ثم اضغط **Run workflow** (أو سيتم تشغيله تلقائياً عند الرفع إلى فرع `main`).
5. بعد انتهاء البناء (يستغرق غالباً بضع دقائق)، افتح عملية البناء المكتملة ومن قسم **Artifacts** حمّل حزمة `talabak-saree-apk` ثم استخرج منها ملف `app-debug.apk` وثبّته على هاتفك.
