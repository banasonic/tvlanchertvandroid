# لانشر Android TV — بناء APK عبر GitHub

هذا المستودع يحتوي على مشروع Expo/React Native ووحدة Kotlin محلية للـAndroid. يعرض التطبيق واجهة اللانشر المعتمدة نفسها داخل WebView أفقي، ويجلب قائمة التطبيقات القابلة للإطلاق من Android PackageManager عند التشغيل. يبني GitHub Actions نسخة Release مستقلة تتضمن JavaScript bundle، ويصدر APK منفصلاً لكل من ARM32 وARM64.

## البناء على GitHub من ملف ZIP

1. نزّل `tvlaunch-android-tv-source.zip` وفكّه. يحتوي الأرشيف على ملفات المشروع ومجلد `.github/workflows` المخفي.
2. أنشئ مستودعاً فارغاً على GitHub، ثم من Terminal داخل المجلد المستخرج نفّذ الأوامر التالية بعد استبدال `OWNER/REPOSITORY` بمسار مستودعك:

   ```bash
   git init -b main
   git add .
   git commit -m "Import Android TV launcher"
   git remote add origin https://github.com/OWNER/REPOSITORY.git
   git push -u origin main
   ```

3. يبدأ Workflow الموجود في `.github/workflows/build-android-tv.yml` عند push إلى `main` أو Pull Request، ويمكن تشغيله يدوياً من **Actions → Build Android TV Launcher → Run workflow**.
4. بعد نجاحه، افتح تشغيل Workflow ثم حمّل **android-tv-launcher-release-apks** من قسم Artifacts. اختر `app-armeabi-v7a-release.apk` لأجهزة ARM32 أو `app-arm64-v8a-release.apk` لأجهزة ARM64، وثبّت الملف المطابق فقط.
5. انقل APK إلى التلفاز وثبّته بعد السماح بالتثبيت من المصدر الذي استخدمته عند اللزوم. اضغط زر Home واختر اللانشر كواجهة افتراضية إذا أظهر Android شاشة الاختيار.

### متطلبات البناء

Workflow يضبط Node.js 22 وpnpm 9 وJava 17، ثم يثبت Platform Tools وAndroid API 36 وBuild Tools 36.0.0 وNDK 27.1.12297006 وCMake 3.22.1 اللازمة للبناء. أقل إصدار مستهدف للتثبيت Android 9 (API 28)، ويُجهّز التطبيق للتشغيل على Android TV بإصداراته الأحدث. لا يلزم EAS token أو متغيرات سرية لهذا المسار. لم أرفق APK مسبقاً؛ يجب أن ينجح تشغيل GitHub Actions في مستودعك أولاً.

للبناء اليدوي بعد إعداد الأدوات نفسها:

```bash
pnpm install --frozen-lockfile
pnpm android:prebuild
cd android
./gradlew --no-daemon :app:assembleRelease
```

يضمّن Gradle Release JavaScript bundle ويولّد Hermes bytecode ضمن خطوة `assembleRelease`؛ لا حاجة إلى تشغيل `expo export` منفصلاً أو تعطيل bytecode. تظهر ملفات ABI المنفصلة في `android/app/build/outputs/apk/release/`. يطبع CI حجم كل ملف ويحذر عند تجاوز 40 MiB؛ هذا حد تنبيه وليس نتيجة مضمونة قبل تنفيذ Workflow. يدعم `android:apk` الخطوات نفسها.

إذا أظهر Metro مسارات مثل `app/dev/theme-lab.tsx` أو `app/oauth/callback.tsx` ثم `lib/_core/auth.ts`، فهذه بقايا قالب Expo قديم في مستودع GitHub بعد نسخ ملفات ZIP فوق الشجرة السابقة؛ تلك المسارات غير موجودة في مصدر اللانشر الحالي. استيراد `expo-secure-store` من `auth.ts` ليس اعتماداً ناقصاً للتطبيق الحالي ولا ينبغي إضافته لإخفاء المسار القديم. الـWorkflow المحدّث يحتفظ فقط بـ`app/_layout.tsx` و`app/index.tsx` ويحذف `lib/_core` من مساحة CI قبل Metro. استبدل ملف Workflow بنسخة YAML المرفقة، أو ارفع ZIP إلى مستودع نظيف؛ وظهور هذه المسارات مجدداً يعني أن البناء يستخدم Workflow أقدم أو فرعاً/مستودعاً مختلفاً.

إذا ظهر `Cannot find module 'react-native-worklets/plugin'` في Babel، استخدم `babel.config.js` من هذه النسخة. كان الإعداد السابق يطلب plugin مباشرةً رغم عدم وجود استعمال مباشر لـWorklets في شاشة اللانشر، وبعد إزالة الاعتماد غير المستخدم أزيل ذلك المرجع بدلاً من إعادة إضافة حزمة لا يحتاجها كود الواجهة. تأكد محلياً أن Metro ينجح؛ فحص التصدير التشخيصي المحلي لا يغيّر بناء APK، وWorkflow ما زال يستخدم `assembleRelease` مع Hermes bytecode. لم يُنتج APK أو يُقَس حجمه بعد.

إذا ظهر `Cannot find module 'babel-preset-expo'`، فهذه نسخة أقدم من التسليم الحالي: Babel preset مطلوب إعداداً لكنه لم يكن معتمداً مباشرةً. أُضيف `babel-preset-expo` كـdevDependency متوافق مع SDK 57، وحُدّثت حزم Expo إلى النسخ التي يوصي بها `expo install --check`. يفحص CI الآن توافق الحزم وإمكانية حل الـpreset قبل prebuild/Gradle، ويضبط `NODE_ENV=production` لخطوتي prebuild وRelease. نجحت إعادة تثبيت نظيفة من lockfile ثم فحوص Expo وTypeScript وlint و25 اختباراً وprebuild وMetro (1317 وحدة). لا يتوفر Android SDK محلياً، لذا لم يُنتج APK بعد.

## ما يفعله التطبيق الأصلي

- واجهة 16:9 أفقية قابلة للتنقل بالريموت والأسهم وEnter وBack، ومكتبة تُحمّل التطبيقات المثبتة ذات أنشطة التشغيل من Android. يحاول YouTube وGoogle Play الفتح عبر الحزم الأصلية الخاصة بهما.
- الطقس الحي وتوقع الأيام السبعة عبر Open-Meteo، ومواقيت الصلاة المحلية كما في المعاينة، مع اختيار المدينة وطريقة الحساب. تصل تذكيرات الصلاة عبر Android Notifications بعد موافقة المستخدم. يعيد Expo Notifications تسجيل المواعيد المحفوظة بعد الإقلاع؛ وتُجدول المواعيد المقبلة ضمن البيانات التي يجلبها التطبيق، لذا افتح اللانشر دورياً كي يحدّث الأيام اللاحقة. على Android 12+ يستخدم Expo تنبيهاً غير دقيق إذا لم تسمح إعدادات النظام بالتنبيهات الدقيقة، وقد تؤخر سياسات توفير الطاقة وصوله.
- اختبار السرعة تقديري من التطبيق إلى Cloudflare، وليس قراءة خاصة بمحول Wi‑Fi. تعرض بطاقة الذاكرة إجمالي/متاح RAM ويفتح زر المسح إعدادات إدارة التطبيقات بدلاً من إيقاف عمليات تطبيقات أخرى.
- تتضمن القناة نغمة تنبيه هادئة. يمكن اختيار ملف صوتي محلي وتشغيله داخل الواجهة المفتوحة، لكن Android يجعل صوت قناة الإشعار إعداداً نظامياً ثابتاً؛ لذلك يستخدم إشعار الخلفية النغمة المضمّنة أو صوت النظام، وليس ملفاً محلياً تختاره ديناميكياً.

## حدود Android

يضيف التطبيق نفسه كمرشح HOME وLeanback، لكن Android يظل صاحب قرار اختيار اللانشر الافتراضي. Android 10 وما بعده لا يسمح عادة للتطبيقات العادية بتمكين/تعطيل Wi‑Fi برمجياً، وAndroid 13 وما بعده يقيّد تغيير Bluetooth؛ لذلك تفتح الأزرار صفحات إعدادات النظام. لا يستطيع التطبيق العادي قتل عمليات تطبيقات أخرى لمسح RAM أو إطفاء التلفاز/قطع الطاقة؛ يعرض الذاكرة ويفتح إعداداتها، وخيار الخمول يعتّم واجهة اللانشر فقط. يتطلب التحكم الأعمق تطبيقاً نظامياً أو Device Owner أو دعماً من الشركة المصنّعة.

البناء Release هنا للتثبيت المستقل وليس إعداد توقيع نشر متجر؛ لا يحتوي المستودع على مفتاح توقيع شخصي أو أسرار. استخدم APK المطابق لمعمارية الجهاز. إذا كان على التلفاز تطبيق سابق بمعرّف مختلف في التوقيع، أزله قبل تثبيت هذه النسخة. لا يمكن تأكيد حجم APK أو حل الوقوف على شاشة البداية قبل نجاح GitHub Actions وتجربة الملف على تلفاز فعلي.

## إصلاح إعداد Android SDK وتنظيف المصدر

يوقف Workflow قبول كل تراخيص Android SDK دفعة واحدة. يثبت فقط الحزم المحددة أعلاه، ويتجنب إضافة تراخيص Google TV وAndroid XR. إذا كان تثبيت إحدى الحزم المطلوبة يحتاج موافقة SDK، يرسل الأمر قبولاً أثناء تثبيت تلك الحزم المحددة فقط. عند فشل `sdkmanager` تتوقف المهمة برمز الخروج الحقيقي، ويظهر سبب التثبيت في سجل GitHub Actions.

اختُصر مسار التطبيق إلى شاشة واحدة مع WebView، وحُذفت شاشات ومكوّنات Expo التجريبية غير المستعملة وملفات الصور الموروثة من قالب React وطبقة NativeWind. احتُفظ بملفات معاينة الويب، وKotlin Native Module وConfig Plugin وأصول التطبيق. كما بقي خادم المشروع وقاعدة بياناته لأن إعداد WebDev الحالي ما زال يعرّف نقطة API على المنفذ 3000.
