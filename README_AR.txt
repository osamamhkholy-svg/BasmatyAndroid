مشروع تطبيق بصمتي للحضور والانصراف - Android

مهم:
- هذا مشروع Android Studio جاهز لفتحِه وبناء APK، وليس ملف APK مبنياً بالفعل.
- لا يمكن بناء APK داخل بيئة التجهيز الحالية لعدم توفر Android SDK / Android build tools.
- افتح المجلد BasmatyAndroid من Android Studio، وانتظر Gradle Sync، ثم:
  Build > Build Bundle(s) / APK(s) > Build APK(s)
- ستجد الناتج عادةً في:
  app/build/outputs/apk/debug/app-debug.apk

ملاحظات تشغيل:
- الصفحة الأصلية مضمنة محلياً داخل التطبيق.
- يحتاج التطبيق إلى الإنترنت لتحميل Tailwind وGoogle Fonts وأيقونات Lucide من الروابط الموجودة أصلاً في HTML.
- بيانات الموظفين والسجلات تحفظ محلياً على الجهاز باستخدام LocalStorage.
- كود البصمة الحالي في HTML يستخدم WebAuthn مع وضع محاكاة احتياطي. تغليف HTML داخل WebView لا يضمن عمل WebAuthn كبصمة أندرويد أصلية؛ لذلك لا تعتبر المحاكاة إثبات هوية حقيقياً.
- لا تزل بيانات التطبيق أو تمسح التخزين قبل أخذ نسخة من السجلات.
