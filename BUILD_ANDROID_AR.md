# ملف البناء لنظام Android

تم وضع ملفات Gradle في جذر المستودع حتى تتعرف أدوات البناء التي تفحص الجذر على المشروع:
- `settings.gradle`
- `build.gradle`
- `gradle.properties`
- `app/build.gradle`
- `app/src/main/AndroidManifest.xml`

## ملاحظة مهمة
المصدر الأصلي لتطبيق الويب محفوظ داخل `webapp/` دون حذف. غلاف Android الحالي يفتح عنوان نسخة الويب المنشورة. قبل إنتاج APK فعلي يعمل مع بيانات الطلاب، غيّر `WEB_APP_URL` داخل `app/build.gradle` إلى رابط التطبيق المنشور والمتصل بخادمه وقاعدة بياناته.
