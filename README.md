# تطبيق أكاديمية إتقان | Itqan English Academy (PWA + Capacitor)

مشروع متكامل يحوّل منصة **أكاديمية إتقان** لتعليم الإنجليزية (منظومة أكسفورد + كامبريدج + بيرليتز) إلى:
- **تطبيق ويب تقدمي (PWA)** يعمل بدون إنترنت (Offline-First) ويُثبَّت مباشرة على الهاتف والكمبيوتر.
- **تطبيق موبايل أصلي باستخدام Capacitor 7** مع مشروعي **Android** و **iOS** جاهزين للبناء والنشر.

## محتويات المشروع

```text
itqan-english-app/
├── www/                   # ملفات تطبيق الويب التقدمي (PWA) — 100% أوفلاين
│   ├── index.html         # التطبيق الكامل (عربي RTL + محتوى إنجليزي LTR + وضع ليلي/نهاري)
│   ├── manifest.json      # تعريف التطبيق واختصارات الشاشة الرئيسية
│   ├── sw.js              # Service Worker للتخزين المؤقت والعمل بدون إنترنت
│   ├── css/tailwind.css   # Tailwind CSS v4 مضغوط ومحلي (بدون أي CDN خارجي)
│   └── icons/             # أيقونات التطبيق (192, 512, maskable, apple-touch-icon)
├── src/input.css          # مصدر الأنماط ومتغيرات الألوان (Light / Dark)
├── android/               # مشروع Android الجاهز لبناء ملف APK / AAB
├── ios/                   # مشروع iOS الجاهز للفتح عبر Xcode على macOS
├── capacitor.config.json  # إعدادات Capacitor (appId: com.itqan.academy)
└── package.json           # أوامر البناء والمزامنة
```

## 1. تشغيل وتثبيت نسخة PWA (الهاتف أو الكمبيوتر)

```bash
npm run build:css
npm run serve
```

- افتح الرابط المعروض محليًا أو ارفع مجلد `www/` على أي استضافة HTTPS مجانية (مثل **Netlify** أو **Vercel** أو **Cloudflare Pages** أو **GitHub Pages**).
- **على Android (Chrome):** اضغط زر **"تثبيت التطبيق على جهازك"** من القائمة الجانبية أو `Add to Home screen`.
- **على iPhone (Safari):** اضغط زر **مشاركة (Share)** ← **"إضافة إلى الشاشة الرئيسية"**.

## 2. بناء تطبيق Android (`APK`)

```bash
npm run cap:sync
npm run android:debug
```

سينتج ملف APK جاهز للتثبيت في:
`android/app/build/outputs/apk/debug/app-debug.apk`

ولفتحه في Android Studio:
```bash
npm run cap:android
```

## 3. فتح وبناء تطبيق iOS

على جهاز **Mac** مثبت عليه **Xcode** و **CocoaPods**:
```bash
npm run cap:sync
cd ios/App && pod install && cd ../..
npm run cap:ios
```

## المزايا المضافة في نسخة التطبيق
- يعمل **بدون إنترنت بالكامل** عبر Service Worker وملفات CSS محلية 100%.
- **وضع ليلي / نهاري** يتزامن تلقائيًا مع لون شريط الحالة في الهاتف (`StatusBar` & `theme-color`).
- **شريط تنقل سفلي أصلي (Bottom App Bar)** على الهواتف لسهولة الاستخدام بيد واحدة.
- **أيقونة وشاشة بداية (Splash Screen)** مخصصة باللون الكحلي الملكي `#112756`.
- **اختصارات سريعة** عند الضغط المطوّل على أيقونة التطبيق: أكسفورد، كامبريدج، بيرليتز.
- **حفظ تلقائي محلي** عبر `localStorage` مع إمكانية تصدير نسخة احتياطية `JSON`.
