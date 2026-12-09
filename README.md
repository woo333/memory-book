# دفتر الذكريات — نسخة GitHub Pages

## 1) قاعدة البيانات (Supabase)
1. أنشئ مشروعًا على supabase.com.
2. افتح **SQL Editor**، والصق محتوى `schema.sql` بعد استبدال `admin@example.com` ببريدك في السطرين الأخيرين، ثم Run.
3. **Authentication > Users > Add user**: أنشئ مستخدمًا ببريدك وكلمة مرور قوية (فعّل Auto Confirm).
4. **Authentication > Sign In / Providers**: عطّل خيار السماح بالتسجيل الجديد (Allow new users to sign up).
5. **Settings > API**: انسخ **Project URL** و **anon public key**.

## 2) الإعداد
افتح `index.html` وضع القيمتين في قسم `CONFIG` أعلى السكربت. مفتاح anon عام بطبيعته والحماية في صلاحيات القاعدة. لا تضع مفتاح `service_role` هنا أبدًا.

## 3) النشر على GitHub Pages
1. أنشئ مستودعًا **عامًا** على GitHub وارفع `index.html` (و`schema.sql` و`README.md` إن أردت).
2. **Settings > Pages**: المصدر Deploy from a branch، الفرع main والمجلد root، ثم Save.
3. بعد دقيقة يظهر الرابط: `https://اسم-المستخدم.github.io/اسم-المستودع/`
- لوحة التحكم: أضف `#/admin` لنهاية الرابط.
