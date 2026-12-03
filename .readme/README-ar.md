<!--suppress HtmlDeprecatedAttribute, HttpUrlsUsage -->

<div align="center">
  <p>
    <picture>
      <source srcset="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/app/src/main/res/mipmap-night/ic_launcher.png?raw=true" media="(prefers-color-scheme: dark)" />
      <img src="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/app/src/main/res/mipmap/ic_launcher.png?raw=true" alt="autojs6-plugin-three-shell-terminal-ic-launcher" border="0" width="128" />
    </picture>
  </p>

  <p>طرفية متعددة الجلسات لـ AutoJs6 وبرامجه النصية, تشغل shell النظام في pty مع جلسات في الخلفية وشريط مفاتيح وأوامر Node.js</p>

  <p>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/releases"><img alt="GitHub release (latest by date)" src="https://img.shields.io/github/v/release/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal?label=Release"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/issues"><img alt="GitHub closed issues" src="https://img.shields.io/github/issues/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal?color=A24232&label=Issues"/></a>
    <a href="https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/LICENSE"><img alt="GitHub License" src="https://img.shields.io/github/license/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal?color=534BAE&label=License"/></a>
  </p>
</div>

******

### اللغات

******

يدعم README.md الحالي اللغات التالية:

- [简体中文 [zh-Hans]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-zh-Hans.md)
- [繁體中文 (香港) [zh-Hant-HK]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-zh-Hant-HK.md)
- [繁體中文 (台灣) [zh-Hant-TW]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-zh-Hant-TW.md)
- [English [en]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-en.md)
- [Français [fr]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-fr.md)
- [Español [es]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-es.md)
- [日本語 [ja]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-ja.md)
- [한국어 [ko]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-ko.md)
- [Русский [ru]](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/.readme/README-ru.md)
- العربية [ar] # الحالي

******

### مقدمة

******

يتولى ⁨3-Shell Terminal⁩ الطرفية المدمجة في AutoJs6: مفتاح "الطرفية" في الدرج الرئيسي, و"فتح في الطرفية" في قائمة المجلدات بمدير الملفات وشريط أدوات المشروع, والكائن العام `terminal` في جانب البرنامج النصي لفتح الجلسات وقيادتها ومراقبتها. كل جلسة هي shell النظام (`/system/bin/sh`) يعمل في pty ويستمر في الخلفية بعد مغادرة الشاشة.

يكتشف AutoJs6 المكون الإضافي عبر خدمة Binder, ويفتح شاشة الطرفية بـ Intent صريح, ويستخدم Binder لقراءة عدد الجلسات أو إغلاقها جميعا أو قيادة جلسات البرامج النصية; ويعود مخرج الجلسة إلى البرامج النصية عبر أنبوب. عند تثبيت المكون الإضافي Node.js Runtime تقرأ الطرفية عقد البيان الخاص به مباشرة, وتتحقق من التوقيع والمشغل, ثم توفر node / npm / npx / corepack / yarn / pnpm.

******

### الحالة

******

يضيف الإصدار 1.2.0 ألوان الطرفية وخطوطها وإشعارات اكتمال الأوامر والثقة بتوقيعات Node.js من جهات خارجية إلى الطرفية المستقلة والجلسات الخلفية وواجهات النصوص التفاعلية والإعدادات. تتطلب واجهات النصوص الكاملة AutoJs6 6.8.0 بالبناء 5315 أو أحدث, بينما يتطلب البروتوكول الأساسي البناء 5304, ويتطلب عنصر المكون الإضافي في قائمة المجلدات بمدير الملفات البناء 5320. يدعم Android 7.0 أو أحدث.

******

### الميزات

******

توفر الإضافة القدرات التالية:

- جلسات متعددة: إنشاء وتبديل وإغلاق ومدير جلسات; تبقي خدمة المقدمة الجلسات تعمل بعد مغادرة الشاشة, ويعرض إشعارها المجلد الحالي وعدد الجلسات مع إجراء "إغلاق الجلسات".
- شاشة الطرفية: شريط مفاتيح من صفين (Esc / Tab / Ctrl / الأسهم / الرموز الشائعة), تحديد نص أصلي مع نسخ / تحديد الكل, نسخ النسخة المكتوبة ومشاركتها, حجم النص, اللصق والمسح; أربعة أنظمة ألوان للطرفية (اتباع المظهر / داكن / فاتح / ملون بلون السمة) وخط الطرفية (خط النظام ثابت العرض أو JetBrains Mono المدمج دون ربط الحروف).
- محرر الأوامر: يفتح اللصق من القائمة أو IME محررا كاملا ملتف الأسطر إذا كان النص متعدد الأسطر أو أطول من 80 محرفا. الصق في الطرفية الحالية أو شغل في جلسة جديدة بالمجلد الحالي مع عرض الأمر ورمز الخروج (بحد أقصى 16 KiB). لا تورث المتغيرات المؤقتة أو جلسة su التفاعلية; أدرج su في الأوامر التي تحتاج Root. يحتفظ بالنص المرسل في ذاكرة الجلسة فقط ويمكن عرضه ونسخه من قائمة إجراءات النص.
- سلسلة أدوات Node.js: مع تثبيت المكون الإضافي Node.js Runtime (1.5.0+) تتوفر node / npm / npx / corepack / yarn / pnpm, مع إعدادات سجل npm و"تجاهل نصوص التثبيت" وقائمة الحزم (npm init / install / run script والمزيد).
- مداخل AutoJs6: مفتاح الدرج الرئيسي (عدد الجلسات, إغلاق الكل), و"فتح في الطرفية" في قائمة المجلدات بمدير الملفات وشريط أدوات المشروع. بدءا من بناء AutoJs6 رقم 5320 يوفر المكون الإضافي عنصر قائمة المجلدات عبر بروتوكول Explorer Action, ولا يمرر AutoJs6 سوى مسار المجلد المحدد. بدءا من AutoJs6 6.8.1 يقع هذا العنصر في القائمة الفرعية ⁨`3-Shell Terminal`⁩.
- واجهة البرمجة النصية `terminal` (الاسم البديل `$terminal`): إدارة الجلسات, التنفيذ المرئي (`exec`, `npm.run`), وكائن جلسة بأحداث `output` / `exit` و`write` و`waitFor`; كل فشل هو `TerminalError` برمز `code` ثابت.
- إشعارات اكتمال الأوامر: عندما ينتهي أمر بلا صدفة تفاعلية (مثل `exec` في نص برمجي مع `keepOpen: false`) من تلقاء نفسه, يفتح إشعار نهاية مخرجاته لنسخها أو مشاركتها أو إعادة فتح طرفية في مجلده; لا يذكر الإشعار إلا الجلسة والمجلد, وليس الأمر أو المخرجات, ويمكن إيقافه من الإعدادات.
- تطبيق مستقل: تفتح أيقونة المشغل الطرفية مباشرة; صفحة إعدادات (مظهر يتبع AutoJs6, حجم النص, ألوان الطرفية وخطها, سجل npm, تكامل Node.js, توقيعات Node.js الموثوقة, إشعارات اكتمال الأوامر, الوصول إلى كل الملفات, مسح بيانات الطرفية), حول وسجل الإصدارات.

******

### الاستخدام

******

1. ثبت APK المكون الإضافي المطابق لـ ABI الجهاز (أو APK الشامل) من [Releases](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/releases) على جهاز به AutoJs6 بالبنية 5304 (6.8.0) أو أحدث.
2. افتح مركز المكونات الإضافية في AutoJs6, وتأكد من التعرف على ⁨`3-Shell Terminal`⁩, ثم فعله.
3. شغل "الطرفية" من الدرج الرئيسي في AutoJs6, أو اختر "فتح في الطرفية" لمجلد في مدير الملفات, أو استدع `terminal.open(...)` من برنامج نصي. امنح "الوصول إلى كل الملفات" عندما يطلبه المكون الإضافي للدخول إلى مجلدات التخزين المشترك مثل `/sdcard`.

******

### أوامر Node.js

******

كيف تحصل الطرفية على node / npm وما هي الحدود:

- يتطلب المكون الإضافي Node.js Runtime 1.5.0 أو أحدث; يقرأ المكون الإضافي عقد البيان الخاص به, ويتحقق من التوقيع والمشغل وأرشيف npm / corepack, ويربط الأوامر في `PATH` عند بدء كل جلسة. بدون المكون الإضافي أو عند فشل التحقق تبقى الطرفية قابلة للاستخدام بدون هذه الأوامر.
- يمنع Android تنفيذ الملفات التي يكتبها التطبيق. يعطل npm روابط bin افتراضيا, لذا لا يستطيع `node_modules/.bin/*` أو `npx <package>` تشغيل نقاط دخول الحزم مباشرة. استخدم `node node_modules/<package>/<entry>.js`. تفشل الملفات التنفيذية الأصلية المضمنة في حزم npm مع `EACCES`, ولا يمكن تحميل الإضافات الأصلية (`.node`).
- يستخدم corepack افتراضيا pnpm 11.x و Yarn 1.x المضمنين (`COREPACK_DEFAULT_TO_LATEST=0`) وينزل الإصدار المسمى صراحة عند الطلب; يمكن تبديل سجل npm إلى npmmirror أو عنوان https مخصص في الإعدادات.

******

### بداية سريعة

******

برنامج نصي يفتح مجلد البرنامج النصي, ويثبت التبعيات بشكل مرئي وينتظر النتيجة, ويقود أمرا تفاعليا (متاح اعتبارا من المرحلة P4):

```js
// Open the script directory in the terminal; the screen comes to the front and the session keeps running in the background.
let session = terminal.open(files.cwd());
console.log(session.id, terminal.sessions().length);

// Visible execution: install dependencies in a session the user can watch and wait for the exit code (0 = no timeout).
let install = terminal.exec('npm install', { cwd: '/sdcard/Scripts/my-project', keepOpen: false, wait: true, timeout: 0 });
toastLog('npm install exited with ' + install.exitCode);

// Drive an interactive command: output / exit events, write and waitFor; every failure is a TerminalError with a stable code.
let driven = terminal.exec('sleep 1; printf "name? "; read name; echo "received:$name"; sleep 1', {
    cwd: files.cwd(), show: true, keepOpen: false,
});
driven.on('output', line => { if (/name\?/.test(line)) driven.write('AutoJs6\n'); });
driven.on('exit', code => console.log('Session exited with ' + code));
console.log(driven.waitFor(/received:AutoJs6/, 15e3));
```

******

### التوافق

******

حقائق المنصة التي تحدد ما تستطيع الإضافة فعله:

- Android 7.0 (API 24) وأحدث; ملفات APK لـ arm64-v8a و armeabi-v7a و x86_64 و x86 بالإضافة إلى APK شامل, مع مكتبات أصلية محاذاة لصفحات 16 كيلوبايت; يتم التحقق من بنية المضيف والمكون الإضافي معا على مصفوفة الأجهزة في [ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/ROADMAP.md).
- تعمل عمليات الطرفية تحت uid وأذونات المكون الإضافي نفسه ولا ترث أذونات AutoJs6; استخدم واجهة البرمجة النصية `shell()` للأوامر التي تحتاج أذونات AutoJs6.
- تعيش الجلسات ما دامت عملية المكون الإضافي حية; بعد أن ينهي النظام العملية لا يمكن استعادتها, وهو ما تجعله خدمة المقدمة وإشعارها غير مرجح.

******

### الأسئلة الشائعة

******

- **لماذا يفشل `cd /sdcard/Scripts`?** يحتاج المكون الإضافي إلى إذن تخزين خاص به. افتح إعدادات المكون الإضافي أو اتبع لافتة الطرفية لمنح "الوصول إلى كل الملفات" (Android 11+), أو إذن التخزين في الأنظمة الأقدم.
- **هل يمكن للطرفية فتح مجلد `content://` (مثل مجلد منح عبر منتقي الملفات في النظام)?** لا. لا تدخل الصدفة إلا مسارات حقيقية في نظام الملفات, بينما لا يمكن الوصول إلى عنوان `content://` إلا عبر موفر المحتوى الخاص به. ترفض واجهة النصوص البرمجية هذه العناوين; وتعود المداخل الأخرى إلى المجلد الرئيسي مع إشعار. للتخزين المشترك استخدم مسارا مثل `/sdcard/...` وامنح الوصول إلى كل الملفات.
- **لماذا لا يوجد أمر node?** ثبت المكون الإضافي Node.js Runtime (1.5.0+) من مركز المكونات الإضافية في AutoJs6; يعرض "فحص البيئة" في إعدادات المكون الإضافي السبب الدقيق (غير مثبت, قديم جدا, توقيع غير موثوق, أو مشغل غير قابل للتنفيذ). عند وجود توقيع غير موثوق يعرض الفحص SHA-256 الخاص به; وبعد تأكيد الثقة يمكن للجلسات الجديدة استخدام أوامره.
- **هل يمكن للنظام إيقاف الجلسات الخلفية?** نعم. لا يمكن استعادة الجلسات بعد إنهاء عملية الملحق. في HyperOS و MIUI والأنظمة المقيدة, اسمح بالإشعارات والنشاط الخلفي في إعدادات Android. يعيد فتح الطرفية محاولة الحماية عندما يسمح النظام بذلك. تبقى الجلسات عادة عند مغادرة الشاشة, لكن الخدمة لا تتجاوز قيود النظام.

******

### الصلاحيات والأمان

******

يلتزم المكون الإضافي بحدود صريحة:

- خدمة Binder ومدخل الشاشة محميان بإذن التوقيع `org.autojs.permission.PLUGIN` ويتحققان من توقيع المستدعي, لذا لا يصل إليهما سوى AutoJs6; مدخل المشغل يفتح الطرفية فقط ولا يقبل أوامر خارجية.
- يستخدم إذن التخزين ("الوصول إلى كل الملفات" على Android 11+) فقط للدخول إلى المجلدات التي تختارها; لا تفحص الطرفية الملفات ولا ترفعها أبدا.
- يستخدم إذن `INTERNET` بواسطة الأوامر التي تشغلها في shell (مثل `npm install`) وبواسطة فحص الإصدارات اليدوي عبر واجهة GitHub Releases الثابتة لهذا المكون الإضافي; لا يتصل المكون الإضافي نفسه بالشبكة في الخلفية أبدا.
- لا ينفذ مشغل المكون الإضافي Node.js Runtime إلا إذا كان توقيعه هو التوقيع الرسمي, أو مطابقا لهذا المكون الإضافي, أو أكدت الثقة به بعد مراجعة SHA-256 الخاص به في شاشة فحص البيئة (يمكن إلغاؤها من الإعدادات); لا يسجل المكون الإضافي مدخلات الجلسات أو مخرجاتها ويستثني تخزينه الخاص من النسخ الاحتياطي.

احصل على المكون الإضافي فقط من صفحة [Releases](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/releases) الرسمية أو من مركز المكونات الإضافية في AutoJs6. قد تفشل الحزم من مصادر غير معروفة في التحقق من المضيف أو تحمل مخاطر حتى لو بدا رقم الإصدار متطابقا.

******

### واجهة المكون الإضافي

******

المعلومات التالية موجهة لمطوري مضيف AutoJs6 والمكونات الإضافية; يستخدم المضيف هذه المعرفات لاكتشاف المكون الإضافي والتفاوض على التوافق:

```text
application id: io.github.supermonster003.autojs6.plugin.three.shell.terminal
plugin id: three-shell-terminal
engine: terminal
variant: default
service action: org.autojs.plugin.TERMINAL
service category: terminal
info action: org.autojs.plugin.INFO
aidl interface: org.autojs.plugin.terminal.api.ITerminalPlugin
minimum host build: 5304 (6.8.0)
```

تستجيب `ThreeShellTerminalPluginService` للإجراء `org.autojs.plugin.TERMINAL` (category `terminal`) وتنفذ عقد terminal-api الخاص بالمضيف `org.autojs.plugin.terminal.api.ITerminalPlugin` اعتبارا من المرحلة P2. تستجيب `ThreeShellTerminalPluginInfoService` للإجراء `org.autojs.plugin.INFO` بكائن PluginInfo. يتيح `WakeActivity` للمضيف تنشيط المكون الإضافي; وتفتح شاشة الطرفية عبر `org.autojs.plugin.TERMINAL_OPEN`. تستجيب `ThreeShellTerminalExplorerActionService` للإجراء `org.autojs.plugin.EXPLORER_ACTION` (بروتوكول Explorer Action v23) بإجراء "فتح في الطرفية" لمجلد واحد, وينفذه `ThreeShellTerminalExplorerActivity`.

******

### خارطة الطريق

******

خطط المكون الإضافي وتقدمه مدونة كقائمة قابلة للتحقق في ROADMAP.md, منظمة حسب المرحلة مع معايير القبول ومستويات الأدلة. البنود غير المحددة لم تُنفذ.

- [عرض ROADMAP.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/ROADMAP.md)

******

### سجل الإصدارات

******

#### v1.2.2

_2026/12/04_

- `إصلاح` عندما يختلف مظهر الإضافة عن مظهر النظام (مثل نظام فاتح والإضافة تتبع AutoJs6 الداكن) كان التشغيل البارد يعرض أولا وضع النظام ولغته ثم ينتقل إلى مظهر الإضافة. الآن تتذكر الإضافة آخر لغة ووضع ولون سمة في AutoJs6, فتستخدمها الشاشة الأولى للتشغيل البارد مباشرة; وفي Android 12 والإصدارات الأحدث تخبر النظام أيضا بمظهرها, لذا تستخدمه شاشة البدء مباشرة بدءا من التشغيل الثاني بعد التثبيت (في Android 11 والإصدارات الأقدم تبقى شاشة البدء تتبع النظام)
- `تحسين` استبدال الروابط التي تشير إلى autojs6.com بعناوينها على GitHub (ينتهي النطاق في مارس 2027)

#### v1.2.1

_2026/11/20_

- `إصلاح` اختفاء حقل التحرير في محرر الأوامر وقص الأزرار عند فتح لوحة المفاتيح على الشاشات القصيرة; أصبحت نافذة المحرر تتكيف مع محتواها وتبقى بين شريط الحالة ولوحة المفاتيح
- `إصلاح` احتفاظ بعض جلسات الطرفية التي تغلق بعد إنشائها بقليل على جهاز مشغول بواصفي ملفات مفتوحين حتى جمع البيانات المهملة
- `تبعية` ترقية تصحيح jackpal emulatorview من 1.0.42-p8.1 إلى 1.0.42-p8.2: عندما تغلق الجلسة قبل بدء خيط الكتابة, يحرر الخيط فورا واصفي eventfd و epoll لقائمة رسائله; يتغير `TermSession` فقط, وبقية الفئات متطابقة بايتا ببايت وتم تحديث `locks/vendored-aars.lock`

#### v1.2.0

_2026/11/20_

- `ميزة` محرر الأوامر: يفتح اللصق الطويل أو متعدد الأسطر محررا يلتف فيه النص, مع اللصق في الطرفية الحالية أو التشغيل في جلسة جديدة بالمجلد الحالي وعرض الأمر كاملا ورمز الخروج وإمكانية عرض الأمر ونسخه
- `إصلاح` فقدان آخر بايت UTF-8 عند إدخال الرموز التعبيرية والمحارف التكميلية بلوحة المفاتيح وتلف المحارف التالية مثل الصينية
- `إصلاح` توقف الواجهة والصدى أثناء اللصق الكبير; يرسل الإدخال بالترتيب في الخلفية ولا يطبق اللصق Ctrl / Alt المثبتين, مع إظهار رفض الإدخال كاملا عند امتلاء القائمة بدلا من اقتطاعه
- `إصلاح` اقتطاع المحارف غير ASCII في وسائط الأوامر وأسماء المجلدات ومتغيرات البيئة عند بدء جلسة الطرفية
- `تحسين` تُطوى صفحة سجل الإصدارات وتُوسَّع حسب الإصدار: يعرض الإصدار المطوي تاريخه وعدد العناصر في كل فئة, ويذكر الإصدار الموسَّع كل فئة مرة واحدة; يمكن توسيع جميع الإصدارات أو طيها دفعة واحدة, ويُفتح أحدث إصدار موسَّعا, ويعرض العنوان الفرعي اسم الإضافة
- `تحسين` إعادة كتابة تعليمات الاستخدام في مركز الإضافات في خمسة أقسام: البدء, والميزات الرئيسية, والاستخدام في السكربتات, والمتطلبات, والأسئلة الشائعة
- `تحسين` تضيف القائمة في أعلى يمين صفحة الإعدادات العنصر "فتح صفحة الإعدادات العامة", الذي يفتح صفحة الإعدادات العامة لهذه الإضافة في AutoJs6 (يتطلب AutoJs6 6.8.1 أو أحدث, ولا تعرض الإصدارات الأقدم هذا العنصر)
- `تبعية` إضافة Jetpack Compose BOM الإصدار 2026.09.00 وandroidx.activity:activity-compose الإصدار 1.12.2 (صفحة سجل الإصدارات)

##### لمزيد من سجل الإصدارات

* [CHANGELOG.md](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/app/src/main/assets/doc/CHANGELOG-ar.md)

******

### البناء والتحقق

******

يستهدف هذا القسم المطورين الراغبين في بناء المكون الإضافي من المصدر; ويمكن للمستخدمين العاديين ببساطة تثبيت ملف APK الجاهز من صفحة Releases.

بناء APK للتصحيح:

```powershell
.\gradlew.bat :app:assembleDebug
```

تشغيل اختبارات وحدة JVM وبناء APK اختبارات الأجهزة:

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebugAndroidTest
```

بناء APK الإصدار:

```powershell
.\gradlew.bat :app:assembleRelease
```

جمع ناتج الإصدار وإلحاق الإصدار وملخص CRC32 باسم الملف:

```powershell
.\gradlew.bat :app:appendDigestToReleasedFiles
```

التحقق من تزامن مصادر التوثيق متعدد اللغات مع النواتج المولدة (يفرض ذلك CI أيضا):

```powershell
py .python\generate_markdown.py --check
```

يتطلب البناء JDK 21 أو أحدث و Android SDK 37; وتدار إصدارات Gradle والمكونات الإضافية مركزيا عبر `version.properties` و `io.github.supermonster003.autojs6-platform-versions`.

******

### التعريب وتوليد التوثيق

******

```text
.readme/common.json
.readme/lang_*.json
.readme/template_readme.md
.readme/template_plugin_instruction.md
.changelog/lang_*.json
.changelog/template_changelog.md
.python/generate_markdown.py
app/src/main/assets/doc/CHANGELOG-*.md
app/src/main/res/raw-*/plugin_instruction.md
```

ملفات JSON اللغوية في `.readme/` و `.changelog/` هي المصدر الوحيد لملف README وتعليمات مركز المكونات الإضافية وسجل التغييرات. عدل دائما مصادر JSON هذه وأعد تشغيل `py .python/generate_markdown.py`; ولا تحرر يدويا نواتج README و `plugin_instruction.md` وسجل التغييرات المولدة أبدا. شغل `py .python/generate_markdown.py --check` للتحقق من جميع النواتج المولدة.

******

### الترخيص

******

كود المشروع مرخص بموجب [Mozilla Public License 2.0](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/LICENSE). المكونات الخارجية وتراخيصها مدرجة في [إشعارات الجهات الخارجية](https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/THIRD_PARTY_NOTICES.md).

******

### روابط

******

- مشروع AutoJs6: https://github.com/SuperMonster003/AutoJs6
- توثيق AutoJs6: https://supermonster003.github.io/AutoJs6-Documentation
- توثيق وحدة الطرفية: https://supermonster003.github.io/AutoJs6-Documentation/#/terminal
- المكون الإضافي Node.js Runtime: https://github.com/SuperMonster003/AutoJs6-Plugin-NodeJs-Runtime
- jackpal Android-Terminal-Emulator (محاكاة الطرفية ومكتبات pty الأصلية, Apache-2.0): https://github.com/jackpal/Android-Terminal-Emulator
- إشعارات الجهات الخارجية: https://github.com/SuperMonster003/AutoJs6-Plugin-Three-Shell-Terminal/blob/master/THIRD_PARTY_NOTICES.md
