مشروع بوابة مستر مصطفى يوسف - جاهز للنشر على Vercel

الروابط بعد النشر:
- الطلاب: https://YOUR-DOMAIN.vercel.app/
- الإدارة: https://YOUR-DOMAIN.vercel.app/admin
  ويمكن أيضًا استخدام /admin.html

طريقة النشر:
1) ارفع الملفات الأربعة إلى مستودع GitHub جديد.
2) افتح https://vercel.com/new واربط مستودع GitHub.
3) اختر Other كإطار العمل (Framework Preset) إن طُلب ذلك.
4) اترك Build Command و Output Directory فارغين/افتراضيين لموقع HTML ثابت.
5) اضغط Deploy.

مهم بعد النشر:
- من Firebase Console > Authentication > Settings > Authorized domains
  أضف نطاق Vercel الذي حصلت عليه (مثل YOUR-DOMAIN.vercel.app).
- لا تغيّر إعدادات Firebase الحالية لمجرد النشر.
- تأكد من ضبط قواعد Realtime Database لحماية بيانات الطلاب، ولا تجعل القراءة والكتابة عامة.
- صفحة الإدارة تعتمد على حساب Firebase Authentication الموجود للبريد
  admin@mostafa-yousef.com؛ يجب أن يكون الحساب موجودًا وكلمة المرور صحيحة.
- استخدام الكاميرا لمسح الباركود يتطلب HTTPS، وVercel يوفر HTTPS تلقائيًا.
