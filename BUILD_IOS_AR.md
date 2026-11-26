# دليل بناء تطبيق TFARAJ لأجهزة iPhone و iPad (.ipa)

تم تحويل مشروع **TFARAJ** إلى مشروع **Xcode** أصلي بلغة **Swift** يعتمد على `WKWebView` مع دعم التشغيل المدمج للفيديو، Picture-in-Picture، حظر الإعلانات، وإيماءة السحب للخلف.

---

## الطريقة 1: عبر Xcode (على جهاز Mac)
1. فك الضغط عن الملف المحمل.
2. افتح ملف **TFARAJ.xcodeproj** ببرنامج **Xcode**.
3. من قائمة المشروع اختر **TFARAJ → Signing & Capabilities** وحدد حساب Apple الخاص بك (Team).
4. وصّل جهاز iPhone أو اختر **iOS Simulator** ثم اضغط تشغيل (**⌘R**).
5. لتصدير ملف `.ipa` أو الرفع إلى App Store اختر **Product → Archive**.

---

## الطريقة 2: بناء ملف IPA سحابياً بدون Mac (عبر GitHub Actions)
1. أنشئ مستودعاً جديداً على GitHub وارفع ملفات هذا المجلد إليه.
2. افتح تبويب **Actions** وشغّل مهمة **Build TFARAJ iOS IPA**.
3. ستعمل خوادم macOS السحابية تلقائياً وتنتج ملف **TFARAJ-unsigned.ipa** جاهزاً للتوقيع والتثبيت على جهازك عبر **AltStore** أو **Sideloadly** أو **TrollStore**.
