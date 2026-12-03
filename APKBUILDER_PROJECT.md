# مشروع APK Builder

تم ترتيب هذا المشروع تلقائياً بواسطة APK Builder.

## معلومات المشروع
- **الاسم:** ICT-Academy-5.5-Professional-Tools-Source
- **النوع:** android
- **الحجم:** 35689262 بايت
- **عدد الملفات:** 1726
- **لغات البرمجة:** Java, JavaScript, TypeScript, Shell, HTML, CSS
- **درجة التحليل الذكي:** 100%
- **نظام البناء المختار:** Android build.sh
- **سبب الاختيار:** تم العثور على build.sh مخصص للمشروع

## خطة الفحص قبل البناء
- التحقق من نوع المشروع وملفات التعريف
- التحقق من AndroidManifest.xml وإعدادات Gradle
- تحديد نسخة Java وGradle وAndroid SDK المناسبة
- البناء ثم التحقق من سلامة APK
- استبعاد أسماء ملفات الاعتماد المعروفة قبل الرفع

## التنظيم
- `APKBUILDER_PROJECT.md`: ملخص المشروع وطريقة تنظيمه.
- `.apkbuilder/project-info.json`: بيانات قابلة للقراءة آلياً.
- `.apkbuilder/analysis-report.md`: تقرير الفحص والاعتماديات والاختبارات.
- `.github/workflows/apk-builder.yml`: سير عمل البناء على GitHub Actions.

## أمر البناء المقترح
`bash build.sh`
