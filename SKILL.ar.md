---
name: concat
description: "محرّر فيديو مجاني مفتوح المصدر يعمل محلياً بالكامل، مع خادم MCP مدمج يتيح لوكيل الذكاء الاصطناعي إنشاء المشاريع واستيراد الوسائط والقص وإضافة العناوين والترجمة والمؤثرات والتصدير. استخدمها عندما يطلب المستخدم تحرير فيديو أو قص مقاطع أو إضافة ترجمة أو إنتاج مقطع قصير (Short/Reel) أو دمج مقاطع."
---

# مهارة Concat — محرر الفيديو عبر MCP

> **المؤلف الأصلي:** jub0t — المستودع الأصلي: https://github.com/jub0t/Concat
> **الرخصة:** GNU AGPL v3 (رخصة نسخ مشترك — أي مشتق من هذه الترجمة يبقى تحت AGPL v3 نفسها، نصها الكامل في ملف `LICENSE` وفي https://www.gnu.org/licenses/agpl-3.0.html)
> **تنبيه:** هذه ترجمة وصياغة مجتمعية غير تابعة للمؤلف الأصلي ولا معتمدة منه. البرنامج نفسه من تأليف jub0t وفريق Concat.

## ما هذا

Concat محرر فيديو مجاني ومفتوح المصدر لأنظمة macOS وWindows وLinux وAndroid. يغطي ما تحتاجه معظم عمليات التحرير: ترجمة تلقائية (كابشن)، عزل الصوت، تحويل النص إلى كلام، إزالة الخلفية، حركات وإطارات مفتاحية (keyframes)، مؤثرات وعناوين، قص متعدد المسارات، وتصدير حتى 4K. بلا علامة مائية، بلا حساب، بلا اشتراك، بلا رفع: كل شيء يعمل على جهازك، وملفاتك لا تغادر قرصك.

وداخل التطبيق خادم MCP مدمج: أي وكيل ذكاء اصطناعي — Claude Code أو Claude Desktop أو أي عميل MCP — يشغّله بأمر واحد `concat --mcp` فيستطيع إنشاء المشاريع واستيراد الوسائط والقص وإضافة العناوين والترجمة والإطارات المفتاحية والمؤثرات ومعاينة الإطارات والتصدير، بنفس أوامر التحرير التي تستخدمها النافذة. لا حاجة لتثبيت أي شيء إضافي.

**يناسب:** مقاطع TikTok وReels وShorts، فيديوهات يوتيوب، الشروحات وتسجيلات الشاشة، مقاطع البودكاست.

## التثبيت (خطوات متحقق منها — الإصدار 0.2.13، فُحصت 1 ديسمبر 2026)

الطريقتان الرسميتان الوحيدتان:

1. **الموقع الرسمي** https://concatapp.com/ يعطيك البناء المناسب لجهازك. ابدأ من هنا.
2. **صفحة إصدارات GitHub** https://github.com/jub0t/Concat/releases — فيها كل البناءات لكل المنصات مع المثبّتات والحزم وبصمات SHA-256 في ملف `SHA256SUMS`.

**المنصات:**

| المنصة | البناءات |
| --- | --- |
| Windows | ‏x86_64: ملف تثبيت setup وملف ‎.msi. إن أوقف SmartScreen بناءً غير موقّع: **More info** ثم **Run anyway** |
| macOS | ‏Intel وApple silicon بصيغة ‎.dmg. إن رفض macOS فتح بناء غير موقّع: `xattr -dr com.apple.quarantine /Applications/Concat.app` |
| Linux | ‏x86_64 وARM: حزم ‎.deb و‎.rpm وAppImage وحزمة Arch. وهناك Flatpak مجتمعي في Flatpark يغلّف حزمة ‎.deb لكل إصدار |
| Android | هواتف وأجهزة لوحية (ملف ‎.apk) |

**على لينكس (مختبَر):** ملف AppImage الرسمي للإصدار 0.2.13 هو `Concat-0.2.13-x86_64.AppImage`، ويُنزَّل من:

```
https://github.com/jub0t/Concat/releases/download/v0.2.13/Concat-0.2.13-x86_64.AppImage
```

تحقق من البصمة قبل التشغيل (ملف `SHA256SUMS` من صفحة الإصدار نفسها). البصمة المتحقق منها في 1 ديسمبر 2026:

```
30457e72486771a0498b440fdd2068ee8a6898c24c82edb3d787b38be46d39c9  Concat-0.2.13-x86_64.AppImage
```

```sh
sha256sum Concat-0.2.13-x86_64.AppImage   # قارن الناتج بالبصمة أعلاه
chmod +x Concat-0.2.13-x86_64.AppImage
./Concat-0.2.13-x86_64.AppImage --version  # يطبع: concat 0.2.13
```

إن لم يتوفر FUSE في جهازك، استخرج محتويات AppImage ثم شغّل الثنائي المستخرج:

```sh
./Concat-0.2.13-x86_64.AppImage --appimage-extract
./squashfs-root/usr/bin/concat --version
```

**متطلبات النظام وأحجام النماذج الاختيارية:** على الموقع https://concatapp.com/guides/system-requirements.

**ملاحظة عن الإصدار:** Concat في مرحلة تجريبية (beta): يعمل، وما زالت فيه حواف خشنة. إن وجدت خللاً، أبلغ عنه في https://github.com/jub0t/Concat/issues. تنبيه عند الترقية إلى 0.2.13: المشاريع تُحوَّل عند أول فتح لها، ويبقى الملف الأصلي في مجلد المشروع باسم `concat.earlier.json`.

**البناء من المصدر (للمطورين فقط):** يحتاج Rust 1.93 أو أحدث، ومكتبات تطوير FFmpeg 7+، وcmake، ومترجم C++‎. ثم:

```sh
cd src
cargo run -p concat          # نافذة المحرر
cargo build --profile app -p concat   # الثنائي النهائي
```

## إعداد MCP

وجّه عميلك إلى ثنائي Concat مع الوسيط الوحيد `--mcp`.

| النظام | الأمر |
| --- | --- |
| macOS | `/Applications/Concat.app/Contents/MacOS/concat` |
| Windows (مثبَّت لك وحدك) | `%LOCALAPPDATA%\Programs\Concat\concat.exe` |
| Windows (مثبَّت للجميع، أو ‎.msi) | `C:\Program Files\Concat\concat.exe` |
| Linux (حزم ‎.deb و‎.rpm وArch) | `/usr/bin/concat` |
| Linux (ملف AppImage) | ملف ‎.AppImage نفسه |

**Claude Code:**

```sh
claude mcp add concat -- /Applications/Concat.app/Contents/MacOS/concat --mcp
```

**Claude Desktop** (الإعدادات > Developer > Edit Config، ملف `claude_desktop_config.json`)، ومعظم العملاء الآخرين، بنفس الشكل:

```json
{
  "mcpServers": {
    "concat": {
      "command": "/Applications/Concat.app/Contents/MacOS/concat",
      "args": ["--mcp"]
    }
  }
}
```

على Windows اكتب المسار بشرطتين مائلتين عكسيتين مضاعفتين في JSON: `"C:\\Program Files\\Concat\\concat.exe"`.

## كيف يصل الوكيل إلى Concat

يعمل `concat --mcp` بطريقتين، وأداة `concat_version` تقول أيهما (`mcp.mode`):

- **عبر النافذة** (`window`): عندما يكون Concat مفتوحاً مع تفعيل **Settings > Automation > Scripts and apps**، تكتب النافذة مكان خادمها ورمزه في ملف `automation.json` داخل مجلد إعدادات Concat (لا يقرؤه غيرك). يجد خادم MCP ذلك الملف ويمر عبر خادم النافذة. هذه الطريقة الأأمن أثناء التحرير: الوكيل لا يستطيع فتح المشروع الظاهر على شاشتك والحفظ فوقه، والتصديرات تتناوب مع تصديراتك.
- **وحده** (`headless`): عدا ذلك يشغّل خادم MCP محرك Concat بنفسه، بلا نافذة. لا حاجة لفتح أي شيء. كل عملية Concat تقفل مجلدات المشاريع المفتوحة لديها (`concat.lock`، يُحرَّر عند الإغلاق أو موت العملية)، فالمشروع المفتوح في النافذة يُرفَض هنا مع ملاحظة تفعيل Automation واستخدام `--mcp window`، والنافذة ترفض مشروعاً فتحه وكيل.

اختر صراحةً بـ `--mcp window` (يفشل بدل أن يعمل وحده) أو `--mcp headless`؛ الافتراضي هو `--mcp auto`. للوصول إلى خادم في مكان آخر، اضبط `CONCAT_API_ADDRESS` (مثلاً `127.0.0.1:7420`) و`CONCAT_API_TOKEN` في `env` الخاصة بالعميل للخادم.

في الحالتين يكتب الوكيل الملفات — المشاريع والتصديرات والإطارات — تحت مجلد المنزل فقط. اضبط `CONCAT_MCP_ROOTS` (قائمة مسارات، مفصولة بـ `:`، وبـ `;` على Windows) للسماح بمجلدات أخرى في وضع headless.

الوكيل يحرّر مشاريع خاصة به؛ لا يحرّر المشروع المفتوح في النافذة وأنت تشاهد. ذلك («الوضع الحي») مخطط له في https://github.com/jub0t/Concat/issues/337.

## ما الذي يستطيع الوكيل فعله

الأدوات مسماة بما تفعله، ومخططات وسائطها مولَّدة من أنواع واجهة Concat البرمجية نفسها، فتحمل الحدود والأوصاف نفسها التي يحملها المحرك.

| المجال | الأدوات |
| --- | --- |
| المشاريع | `project_list`، `project_create`، `project_open`، `project_save`، `project_close`، `project_set_video` |
| القراءة | `timeline_read` (مختصر: المسارات، المقاطع بالترتيب الزمني، الوسائط، المعرفات)، `project_get` (كل شيء)، `concat_version` |
| الوسائط | `media_probe`، `media_import` |
| التحرير | `clip_add`، `clips_add_sequence`، `clip_trim`، `clips_split`، `clips_move`، `clips_move_to_new_lane`، `clips_remove`، `clip_update`، `clip_transform`، `clip_speed`، `clip_frame`، `track_add`، `timeline_linkage` |
| الصورة | `clip_masks`، `mask_key_set`، `clip_stabilize`، `timeline_background` |
| العناوين والترجمة | `title_add`، `shapes_list` (بطاقات الملصقات والنمط الذي يضعه كل منها)، `title_style_words` (بعض الكلمات بلون أو وزن أو حجم آخر...)، `title_clear_word_styles`، `captions_add` (على مسار ترجمة خاص بها؛ أعد تنسيقها كلها بـ `edit_apply` و`setCaptionLook`) |
| الإطارات المفتاحية والمؤثرات | `keyframe_set`، `keyframe_clear`، `effects_list`، `effect_layer_add`، `effect_key_set` |
| أي شيء آخر | `edit_apply` (أي أمر تحرير، أو دفعة أوامر كخطوة تراجع واحدة)، `edit_undo`، `edit_redo` |
| القوالب | `template_list`، `template_instantiate` |
| التصدير | `export_start`، `export_status`، `export_wait` (مع التقدم)، `export_cancel` |
| المعاينة | `preview_frame` (الإطار المركَّب كصورة)، `project_cover` (غلاف المشروع كملف PNG)، `clips_bounds` (أين يُرسم كل عنوان وشكل) |

تبقى التعديلات في الذاكرة حتى `project_save`، كما في النافذة. الأوقات بالثواني؛ وموضع الإطار المفتاحي كسر من المقطع (0 إلى 1)؛ والأحجام والإزاحات كسور من الإطار.

## سير عمل نموذجي (مختبَر)

1. تحقق أولاً من الإصدار والوضع: استدعِ `concat_version` — رده يسمي الوضع (`mcp.mode`: ‏`window` أو `headless`) والقدرات.
2. أنشئ مشروعاً: `project_create` بالموقع والاسم وإطار الفيديو (مثلاً 1280×720 بمعدل 30 إطاراً في الثانية). يعيد مسار مجلد المشروع؛ مرّر هذا المسار (`path`) إلى كل أداة بعدها.
3. استورد الوسائط: `media_import` لكل ملف. خذ معرّف الوسائط من حقل `createdId` في الرد تحديداً — لا تجمع المعرفات من كامل المستند (فمعرفات الخط الزمني والمسارات مثل `tl1` و`t5` ليست معرفات وسائط ويرفضها الخادم).
4. رتّب المقاطع: `clips_add_sequence` بمعرفات الوسائط بالترتيب بدءاً من الثانية 0.
5. أضف عنواناً: `title_add` مع نص العنوان (يدعم العربية) وبدايته ومدته.
6. احفظ: `project_save`.
7. صدّر: `export_start` بمسار ملف الإخراج، ثم `export_wait` باسم المهمة حتى تكتمل (`state: done`).
8. تحقق من الملف المُصدَّر بنفسك (المدة والأبعاد والترميز) قبل أن تقول «تم».

## البروتوكول

MCP عبر stdio، ‏JSON-RPC 2.0 مفصول بأسطر جديدة. تُقدَّم حقبتا البروتوكول معاً: مصافحة `initialize` (2025-11-25، 2025-06-18، 2025-03-26، 2024-11-05) و`_meta` لكل طلب في 2026-07-28 مع `server/discover`. مدعومة: `ping` و`tools/list` و`tools/call` وإشعارات التقدم لـ `export_wait` و`notifications/cancelled`. المخرجات القياسية تحمل البروتوكول فقط؛ والخادم يسجّل في الخطأ القياسي.

للسكربتات التي لا تتكلم MCP، تُقدَّم الواجهة نفسها كأسطر JSON-RPC على مقبس من Settings > Automation؛ راجع وثائق المطوّرين على https://concatapp.com/docs.

## حدود مختبَرة يجب أن تعرفها

- أمر `--smoke-export <CLIP>` المدمج يحتاج نافذة (يفشل بلا شاشة: «neither WAYLAND_DISPLAY nor WAYLAND_SOCKET nor DISPLAY is set») — طريق الاختبار بلا شاشة هو MCP بوضع headless، لا هذا الأمر.
- التصدير بلا شاشة يحتاج عارضاً برمجياً: على جهاز بلا بطاقة رسوميات ثبّت برامج تشغيل Mesa Vulkan (حزمة `mesa-vulkan-drivers` في أوبونتو، وتوفر `lvp_icd.json` أي lavapipe)، وإلا فشل التصدير بالرسالة «no GPU or software renderer is available to draw with».
- لا يوجد وسيط `--help`؛ اكتب `concat --version` للإصدار، وشغّل `concat` بلا وسائط لترى سطر الاستخدام.
- نتيجة الاختبار الكاملة (1 ديسمبر 2026): راجع `README.md` في هذا المستودع.

## قواعد أمان

- لا تثبّت أو تشغّل إلا بناءات رسمية من الموقع أو صفحة الإصدارات، وتحقّق من بصمة SHA-256 أولاً.
- الوكيل يكتب تحت مجلد المنزل فقط ما لم تضبط `CONCAT_MCP_ROOTS` صراحةً.
- لا تحفظ فوق مشروع مفتوح في النافذة؛ استخدم وضع `window` مع تفعيل Automation إن أردت العمل قرب مشروع مفتوح.
- راجع الملف المُصدَّر قبل نشره؛ التصدير الناجح لا يعني أن المحتوى صحيح.
