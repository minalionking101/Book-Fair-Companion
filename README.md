# رفيق معرض الكتاب — مشروع التغليف (Android / iOS)

التطبيق نفسه موجود في `www/index.html` (يعمل بدون إنترنت). المشروع ده بيغلّفه بـ Capacitor في تطبيق حقيقي.

## الطريقة الأسهل: GitHub يبني الملفات لك (من غير Android Studio ولا Mac)
1. اعمل حساب على github.com وأنشئ Repository جديد (Private أو Public).
2. ارفع كل محتويات الفولدر ده (بما فيه فولدر `.github`).
3. من تبويب **Actions**:
   - شغّل **Build Android APK** ← بعد دقايق تنزّل ملف `BookFair-APK` (جواه `app-debug.apk`).
   - شغّل **Build iOS IPA (unsigned)** ← تنزّل `BookFair-iOS-unsigned-IPA`.
4. **أندرويد:** انقل الـ APK للموبايل وافتحه (فعّل "التثبيت من مصادر غير معروفة").
5. **آيفون:** الملف غير موقّع (آبل بتشترط توقيع). لتثبيته:
   - مجاناً: برنامج AltStore أو Sideloadly بحساب Apple ID عادي (الصلاحية 7 أيام وتتجدد).
   - أو على App Store / TestFlight: محتاج حساب Apple Developer مدفوع ($99 في السنة) وجهاز Mac أو خدمة بناء.

## البناء على جهازك
```
npm install
npx cap add android      # Android Studio + JDK 17
npx cap sync
npx cap open android     # Build > Build APK(s)
# iOS (على Mac فقط):
npx cap add ios && npx cap sync && npx cap open ios
```

## ملاحظات
- البيانات (القائمة والميزانية والحصّالة…) بتتحفظ جوه التطبيق على الجهاز.
- لتحديث التطبيق: استبدل `www/index.html` بالنسخة الجديدة وأعد البناء.
- الـ APK ده Debug (موقّع بمفتاح تجريبي) ومناسب للتثبيت المباشر، مش للنشر على Google Play.
