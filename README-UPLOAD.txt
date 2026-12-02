Pointage Pro — نسخة جاهزة للرفع (Static build)
=============================================

هذا المجلد فيه الموقع مبني وجاهز. ما كاينش ما يت_install_ ولا يت_build_ —
غير ارفع الملفات بحالها على أي استضافة ثابتة (static host) وغادي يخدم.

طرق الرفع (اختار وحدة):
----------------------
1) Netlify (أسهل شي):
   - مشي لـ https://app.netlify.com/drop
   - جرّ المجلد كامل ولا الملفات كاملة واطرحهم هناك.
   - غادي يعطيك رابط مباشر.

2) cPanel / استضافة عربية (Hostinger, OVH, ...):
   - افتح File Manager → مجلد public_html
   - رفع الملفات كاملة (index.html، assets، config.js، sw.js، ...).

3) GitHub Pages:
   - اعمل repository جديد → رفع الملفات → Settings → Pages → فرّع main.

4) Vercel / Cloudflare Pages / S3:
   - اختار "Static / No build command" وخرج المجلد as-is.

مهم: الخاص يكون في جذر الاستضافة (root) ماشي داخل مجلد فرعي.
ملف index.html خاصو يكون في الجذر.

الإعدادات:
---------
- `config.js` فيه الإعدادات الأولية: CLOUD_URL (رابط Firebase)، BOT_TOKEN
  (توكن تيليجرام)، TG_CHAT_ID، APP_URL، ADMIN_PASSWORD.
  ممكن تبدّلهم يدوياً فـ config.js قبل الرفع، أو من داخل التطبيق:
  الإدارة → الإعدادات (كيطلب رمز تحقق من تيليجرام).
- CLOUD_URL خاصو يترعرع باش المزامنة بين الأجهزة تخدم
  (مثال: https://pointage-xxxx-default-rtdb.firebaseio.com).
- قاعدة Firebase خاصها تسمح بالقراءة والكتابة (Rules مفتوحة) إلا ما
  استعملتش مفاتيح أخرى.
- كلمة مرور المسؤول الافتراضية: admin1234 — بدّلها من الإعدادات.

الاشتغال بلا إنترنت (PWA):
-------------------------
- sw.js كيخدم غير على HTTPS (ولا localhost). على استضافة ثابتة بـ HTTPS
  التطبيق غادي يخدم بلا إنترنت وكيبدا يتثبت على الهاتف.
- بعد أي تعديل على config.js، عمل refresh مرة ولا مرتين باش الكاش يتحدّث.

تنبيه:
-----
- BOT_TOKEN فالملف مكشوف لأي واحد فتح التطبيق. إلا بغيتي، بدّلو من
  @BotFather وادخل توكن جديد من الإعدادات.

English summary
---------------
This folder is the production build. Upload the files as-is to any static
host (Netlify Drop, cPanel public_html, GitHub Pages, Vercel/Cloudflare
Pages with no build command). index.html must sit at the site root.
Edit config.js (or use Admin → Settings in the app) to set CLOUD_URL,
BOT_TOKEN, TG_CHAT_ID and APP_URL. Default admin password: admin1234.
The service worker (offline mode) activates on HTTPS hosts.
