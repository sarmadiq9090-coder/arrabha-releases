# عرّبها (Arrabha)

**عرّبها** برنامج مجاني لنظام Windows يعرّب الألعاب: يستخرج نصوص اللعبة، ويترجمها إلى العربية على حاسوبك، ثم يعيدها
إليها، ويحتفظ بنسخة من الملفات الأصلية لترجع اللعبة كما كانت بزر واحد. هذه الصفحة للتنزيل فقط: فيها ملفات التثبيت
والتحديث، وليس فيها شيفرة البرنامج.

عرّبها من FastKiwi: مجاني للاستعمال الشخصي، بلا أي ضمان.

## التثبيت

1. افتح [صفحة الإصدارات](https://github.com/sarmadiq9090-coder/arrabha-releases/releases/latest) ونزّل الملف
   `Arrabha-Setup-<الإصدار>.exe`.
2. شغّله. يُثبَّت البرنامج لحسابك وحدك ولا يطلب صلاحيات المدير.
3. الملف غير موقّع رقمياً بعد، فقد يظهر تنبيه SmartScreen: اضغط «مزيد من المعلومات» ثم «التشغيل على أي حال».

## التحقق من الملف قبل تشغيله

بجانب كل ملف تثبيت ملف `.sha256` فيه بصمته. في PowerShell:

```powershell
Get-FileHash .\Arrabha-Setup-1.4.0.exe -Algorithm SHA256
```

يجب أن تطابق البصمةُ الظاهرة ما في الملف `Arrabha-Setup-1.4.0.exe.sha256`. إن اختلفت فلا تشغّل الملف.

## تطبيق الهاتف (أندرويد)
«عرّبها على الهاتف» تطبيق صغير اختياري يفتح برنامج الحاسوب من هاتفك. نزّل ملف `arrabha-remote-<الإصدار>.apk` من صفحة الإصدارات (الإصدار الذي يبدأ وسمه بـ`remote-v`)، ثبّته، ثم في البرنامج على الحاسوب: «الإعدادات» ← «تحكّم من الهاتف» ← شغّله واربط هاتفك. بلا حساب ولا إعلانات ولا تتبّع.

## التحديث تلقائي

بعد التثبيت يبحث البرنامج وحده عن إصدار أحدث في هذه الصفحة، ويتحقق من حجم الملف وبصمته (وبفحص Windows Defender إن
وُجد)، ثم يثبّته حين لا يعمل شيء ويعيد تشغيل نفسه، وبياناتك وألعابك كما هي. وإن لم يعمل الإصدار الجديد على حاسوبك رجع
وحده إلى الإصدار السابق. يمكنك إيقاف التحديث التلقائي من الإعدادات.

## الإبلاغ عن خطأ

يحفظ البرنامج بلاغ الخطأ على جهازك بعد حذف كل ما يخصك، ولا يرفعه وحده. لإرساله: اقرأ ملف البلاغ أولاً، ثم اكتبه في
[صفحة البلاغات](https://github.com/sarmadiq9090-coder/arrabha-releases/issues).

## مكوّنات من مشاريع أخرى

انظر [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) ونصوص الرخص في المجلد [`licenses/`](licenses/).

---

## English

**Arrabha** is a free Windows app that translates games into Arabic on your own PC and keeps the original files so a
game can be restored with one click. This repository only hosts the installers and update files; it has no source.

Arrabha by FastKiwi: Free for personal use. No warranty.

- **Install:** download `Arrabha-Setup-<version>.exe` from
  [Releases](https://github.com/sarmadiq9090-coder/arrabha-releases/releases/latest) and run it (per user, no admin).
  The installer is not code-signed yet: SmartScreen may ask, choose "More info" then "Run anyway".
- **Verify:** `Get-FileHash .\Arrabha-Setup-<version>.exe -Algorithm SHA256` must equal the `.sha256` file beside it.
- **Updates are automatic:** the app reads `arrabha-update.json` of the latest release here, checks the installer's
  size and sha256 (and Windows Defender), installs it when idle and restarts; if the new version cannot start, it goes
  back to the previous one by itself. Your data and games are kept.
- **Bug reports:** the app saves a report on your PC with personal details removed and never uploads it by itself.
  To send one, read the file first, then post it on the
  [issues page](https://github.com/sarmadiq9090-coder/arrabha-releases/issues).
- **Third-party components:** [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), licence texts in `licenses/`.

The optional Android companion (`arrabha-remote-<version>.apk`, releases tagged `remote-v…`) opens the desktop app from your phone: no account, ads or tracking. Pair it from Settings → «تحكّم من الهاتف».
