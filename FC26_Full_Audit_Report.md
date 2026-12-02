# تقرير التدقيق الهندسي الشامل — FC26 Sale Coins Bot

**التاريخ:** 2026-12-02  
**المستودع:** `zizo0022sasa/ea_fc_fifa`  
**الفرع:** `main`  
**HEAD:** `b39863319824b9ff990f5d483c2eaf2d47bacf02` — `Add files via upload`  
**النطاق الأساسي:** `ءؤ/45/ea-v3-fc-v3-fifa-v3-main/FC26_sale_coins_Bot`  
**وضع العمل:** READ-ONLY / AUDIT ONLY. لم يتم تعديل أي ملف في المستودع، ولم يتم Commit أو Push أو تشغيل البوت ضد Telegram أو أي خدمة إنتاجية.

> للاختصار، يشير `T/` في هذا التقرير إلى مجلد `FC26_sale_coins_Bot` المذكور أعلاه. جميع أرقام الأسطر نسبية إلى HEAD أعلاه. لم تُدرج أي قيمة سرية أو بيانات شخصية فعلية في التقرير.

---

## A. Executive Summary — الملخص التنفيذي

الحالة الهندسية الحالية **غير صالحة للنشر الإنتاجي**. توجد أربعة مخاطر حرجة مؤكدة: أسرار بوت منشورة، قاعدة بيانات populated مضمّنة في مستودع عام، خلل توجيه يمنع مسار تسجيل المستخدمين، ومسار بيع يعلن نجاح الحفظ دون حفظ الطلب.

الأدلة لم تقتصر على القراءة الساكنة؛ تم بناء التطبيق محليًا باستخدام Python 3.13.18 وpython-telegram-bot 22.8 مع توكن وهمي، وتعطيل `run_polling`، ثم محاكاة Updates اصطناعية. النتائج أكدت أن:

1. رسالة المستخدم العادية في `group=0` تختار `SellCoinsHandler.handle_text_input` وليس `FC26Bot.handle_message`؛ وبالتالي لا يصل إدخال WhatsApp أو بيانات الدفع إلى معالج التسجيل.
2. معالج الأدمن في `group=1` يطابق كل رسالة نصية، ثم تستمر المعالجة أيضًا في `group=0`؛ أي أن groups لا تعمل كـ "أولوية" كما توحي التعليقات.
3. إدخال كمية بيع `1000` ينتج رسالة «تم حفظ طلبك في النظام»، بينما `pending_sales` يبقى صفرًا والجلسة تُمسح.
4. روابط على نطاقات مثل `instapay.com.eg.evil.example` و`instapay.com.eg@evil.example` تُقبل كتفاصيل InstaPay صالحة.
5. الكمية `50` تُعرض `50 K` ويُحسب سعرها `0` جنيه في المسار الفعلي، والكمية `1000` تُعرض `1٬000 M` ويُحسب سعرها `5` جنيهات.
6. توجد ثلاث طرق تسعير متعارضة، وتحديث الأدمن لسعر المليون لا يغيّر السعر الذي يحسبه مسار البيع الفعلي للكميات المسموحة.

**التوصية:** إيقاف أي استخدام إنتاجي أو جمع بيانات إلى حين تنفيذ P0 وP1 على الأقل. لا يمكن الجزم بأن التوكنات لا تزال صالحة لأن الاتصال بها لم يُجرَ عمدًا، لكن يجب اعتبارها مكشوفة وإبطالها. كذلك لا يمكن الجزم بأن سجل قاعدة البيانات لمستخدم حقيقي أم تجريبي؛ يجب التعامل معه كبيان شخصي مكشوف إلى أن تثبت الملكية خلاف ذلك.

### أهم القرارات المطلوبة من المالك

- إبطال/تدوير التوكنات التي تخص البوتات الفعلية، وليس توكن النطاق فقط.
- تحديد ما إذا كانت قاعدة البيانات تحتوي بيانات حقيقية، واتخاذ إجراء الخصوصية المناسب.
- تحديدENTRYPOINT الرسمي: المجلد modular المستهدف أم `app_complete.py` وملفات legacy في الجذر والفروع.
- اعتماد قواعد تسعير ووحدات كمية واحدة قبل أي إصلاح برمجي.
- تحديد سياسة الاحتفاظ ببيانات الدفع والحذف والتشفير.

---

## B. Project Inventory — جرد المشروع

### B.1 حالة GitHub

| العنصر | النتيجة المتحقق منها |
|---|---|
| الرؤية | عام (`private: false`) |
| HEAD | `b39863319824b9ff990f5d483c2eaf2d47bacf02` |
| الفروع | `main` و7 فروع legacy/feature؛ جميعها ظهرت `protected: false` عبر API |
| الفرع الذي يحتوي snapshot المستهدف | `main` فقط |
| Pull Requests | #1–#4 merged؛ #5 مغلق دون merge |
| Issues فعلية | 0؛ عناصر Issues المعادة كانت PRs |
| GitHub Actions | 0 workflows |
| Tags / Releases | 0 / 0 |
| `.gitignore` / `.gitattributes` / LICENSE | غير موجودة |
| CI / Dockerfile / environment manifest | غير موجودة |

الفروع الأخرى ليست بديلًا موثقًا للنطاق؛ بعضها يحتوي تطبيق proxy/bot قديمًا مختلفًا. فرع `fix/proxy-working-issue` له Commit واحد غير موجود في `main`، لكن لا علاقة له بملفات النطاق المستهدف.

### B.2 محتويات النطاق المستهدف

| النوع | العدد |
|---|---:|
| ملفات Python source | 42 |
| أسطر Python source | 6,590 |
| ملفات `__pycache__/*.pyc` متتبعة | 39 |
| قواعد SQLite متتبعة | 2 |
| `requirements.txt` | 1 |
| **إجمالي الملفات المتتبعة داخل النطاق** | **84** |
| اختبارات Python | 0 |
| README/LICENSE داخل النطاق | 0 |

تم فحص ملفات Python الـ42، بما فيها ملفات `__init__.py` الفارغة، وقراءة الوحدات الوظيفية جميعها. كما فُحصت قواعد البيانات بقراءة فقط وعلى مستوى aggregate دون إظهار القيم.

### B.3 الوحدات الأساسية

| الوحدة | المسؤولية |
|---|---|
| `main.py` | إنشاء التطبيق، تسجيل handlers، أوامر start/help/profile/delete، ومسار التسجيل |
| `config.py` | التوكن، المنصات، طرق الدفع، وإعدادات logging/security/backup المعلنة |
| `database/` | SQLite schema وعمليات المستخدمين والإحصائيات والأسعار وسجل الأدمن |
| `handlers/` | start/continue/profile deletion؛ جزء منه غير مستخدم من `main.py` |
| `keyboards/` | أزرار المنصات والدفع |
| `messages/` | قوالب الرسائل والملخصات |
| `services/sell_coins/` | مسار البيع، التسعير، sessions، وأزرار وlegacy conversation flows |
| `services/admin/` | صلاحية الأدمن وعرض/تعديل الأسعار وسجل العمليات |
| `validators/` | الهاتف، الدفع، InstaPay |
| `utils/` | locks وrate limiting وlogger |
| `states/` | حالات conversation legacy |

### B.4artifacts الجذر legacy

يحتوي الجذر على `app_complete.py` و`README.md` و`requirements.txt` ووثائق تخص تطبيقات سابقة. `README.md` يطلب تشغيل `pro_bot.py` و`telegram_bot.py` و`run_bot.sh`، وهي غير موجودة في HEAD. `test_integrated.log` يسجل `IndentationError` في مسار `/home/user/webapp/telegram_bot.py` غير الموجود في الشجرة الحالية؛ لذلك هو دليل تاريخي stale وليس اختبارًا للنسخة الحالية.

---

## C. Architecture Assessment — التقييم المعماري

### C.1 ما هو سليم

- التقسيم إلى `database` و`handlers` و`messages` و`services` و`validators` مناسب كنقطة بداية لـ modular monolith صغير.
- لا توجد حاجة مثبتة لإعادة بناء كاملة أو الانتقال إلى microservices.
- عمليات SQL الأساسية parameterized، ولا يوجد shell execution أو deserialization خطير في النطاق.
- نظام الأدمن يفحص `is_admin` في handlers المميزة قبل العمليات الحساسة.

### C.2 العيوب المعمارية المؤكدة

1. **توجيه الرسائل متعارض:** `SellCoinsHandler.get_handlers()` يضيف catch-all `MessageHandler` في `group=0` (`T/services/sell_coins/sell_handler.py:44`)، ثم يسجله `main.py:475-477` قبل handler الرئيسي في `main.py:505`. في python-telegram-bot يُستخدم أول handler مطابق داخل كل group فقط؛ لذلك لا يصل النص إلى التسجيل. أما `group=1` فلا يمنع تنفيذ `group=0`، بل كلاهما يعمل.
2. **تعدد مصادر الحقيقة:** حالة التسجيل في SQLite، وحالة البيع في dictionaries داخل العملية، والأسعار موزعة بين DB وثوابت hardcoded في ثلاث وحدات.
3. **اقتران خفي بين الوحدات:** handlers البيع والتسجيل والأدمن تعتمد على ترتيب التسجيل وعلى session state دون contract واضح أو dispatcher مركزي.
4. **آثار جانبية عند الاستيراد:** `T/database/models.py:118-120` ينشئ الجداول عند import متى لم يكن الملف `__main__`؛ و`T/utils/logger.py:23-24` ينشئ مجلد logs؛ و`AdminHandler.__init__` ينشئ/يحدّث قاعدة الأدمن. هذا يصعّب الاختبار والتشغيل read-only.
5. **مسارات قواعد البيانات تعتمد على CWD:** `T/database/connection.py:19` يستخدم `./database/`، بينما `T/database/admin_operations.py:18` يستخدم `fc26_admin.db` في CWD. تشغيل الملف من مجلدين مختلفين ينتج قواعد مختلفة دون رسالة.
6. **تكرار implementations:** يوجد `StartHandler` و`ContinueHandler` خارج المسار المستخدم، و`sell_conversation_functions` و`sell_callbacks` و`SellConversationHandler` إلى جانب `SellCoinsHandler`، مع قواعد تسعير وحدود كمية مختلفة.
7. **نقطة فشل واحدة:** polling process واحد وSQLite وملف أسعار؛ لا توجد backup/restore أو graceful recovery موثقة. لا يوجد مبرر لإضافة تعقيد distributed، لكن يلزم على الأقل persistence وbackup واختبار استعادة.

### C.3 تدفق النص الفعلي المتحقق منه

```text
Synthetic text update
  ├─ group=1: AdminHandler.handle_price_input  [matched; قد ينفذ ثم يكمل group=0]
  └─ group=0: SellCoinsHandler.handle_text_input [selected at index 20]
              FC26Bot.handle_message [index 31; not selected]
```

هذا يفسر لماذا قد تبدو أوامر `/start` والأزرار تعمل بينما تتوقف كتابة رقم WhatsApp أو تفاصيل الدفع.

---

## D. Confirmed Bugs — الأخطاء المؤكدة

| ID | الخطورة | الخطأ والدليل المختصر |
|---|---|---|
| BUG-01 | CRITICAL | catch-all handler يمنع وصول النص إلى معالج التسجيل؛ `sell_handler.py:44` و`main.py:475-505`؛ تأكد بمحاكاة PTB. |
| BUG-02 | CRITICAL | رسالة نجاح وحفظ طلب بيع دون persistence؛ `sell_handler.py:314-333`؛ `pending_sales` يبقى 0 في الاختبار. |
| BUG-03 | HIGH | تسعير ووحدات كمية متعارضة؛ `sell_handler.py:298,583-613` مقابل `sell_pricing.py:26-74` و`sell_conversation_handler.py:62-72`. |
| BUG-04 | HIGH | callbacks تفترض وجود session وتثق بالسعر القادم في callback_data؛ `sell_handler.py:140,344-351,377-380`؛ `KeyError` وسعر `1` قُبلّا في اختبار معزول. |
| BUG-05 | HIGH | نتائج كتابة DB المتregistration يتم تجاهلها ثم تُرسل رسائل نجاح؛ `main.py:114,217,252,335,370`. |
| BUG-06 | MEDIUM | `abc5600xyz` يتحول إلى سعر صالح `5600`، وجلسة تعديل السعر بلا TTL؛ `price_management.py:33` و`admin_handler.py:318,448-452`. |
| BUG-07 | MEDIUM | أزرار كثيرة بلا handlers أو فروع تنقل؛ `sell_keyboards.py:58,66-68,78,106` مقابل `sell_handler.py:435-466`. |
| BUG-08 | LOW | `/profile` يعرض «مكتمل» دائمًا، ومفاتيح platform/payment في summary لا تطابق القيم المخزنة؛ `summary_messages.py:43,52-74`. |

### تفاصيل سلوكية مثبتة

- `SellCoinsHandler.parse_amount('1000') -> 1000`، لكن `format_amount(1000) -> '1٬000 M'` و`calculate_price(1000, 'normal') -> 5`.
- `format_amount(50) -> '50 K'` و`calculate_price(50, 'normal') -> 0`.
- `calculate_price(20000, 'normal')` في المسار الفعلي = 100، و`instant` = 120؛ بينما implementation أخرى تعطي 112 و106 على الترتيب.
- `CoinSellPricing.get_price('playstation', 50..20000)` لا يجد سعرًا في DB؛ السعر المخزن هو للمليون فقط. لذلك العرض والخصم لا يلتقيان.
- الضغط على `sell_transfer_normal_playstation` دون session يرفع `KeyError`؛ الضغط على callback بصيغة `sell_confirm_pc_20000_1` خزّن سعر `1` في الجلسة.
- `PriceManagement.validate_price_input('abc5600xyz')` أعاد `(True, 5600, ...)`.

---

## E. Security Findings — النتائج الأمنية

| ID | الخطورة | الحالة | النتيجة |
|---|---|---|---|
| SEC-01 | CRITICAL | VERIFIED exposure / token validity UNVERIFIED | توكنات أو سلاسل بصيغة توكن في source وPYC وREADME وhistory؛ `config.py:15`. |
| SEC-02 | CRITICAL | VERIFIED presence / data ownership UNVERIFIED | `database/fc26_bot.db` يحتوي سجل مستخدم populated وسجل registration duplicate؛ و`fc26_admin.db` يحتوي admin logs. |
| SEC-03 | HIGH | VERIFIED | InstaPay URL validation يعتمد substring ويقبل hosts مضللة؛ `payment_validator.py:159-226` و`url_validator.py:52`. |
| SEC-04 | HIGH | VERIFIED | تسجيل/تخزين بيانات شخصية ومالية دون redaction أو تقليل؛ `main.py:91,278,340` و`operations.py:52`. |
| SEC-05 | MEDIUM | VERIFIED | الحذف لا يمسح `error_log` ولا الجلسات/الطلبات الذاكرة رغم رسالة «كل شيء»؛ `operations.py:102-112`. |
| SEC-06 | MEDIUM | VERIFIED | `SECURITY_CONFIG` و`max_input_length` و`blocked_chars` غير مطبقة، وrate limit فقط على `/start`. |
| SEC-07 | LOW | VERIFIED | إدخال مستخدم يُدرج في HTML دون escaping، وروابط InstaPay قد تحتوي markup؛ `main.py:367` و`summary_messages.py:30-43`. |

### SEC-01: نطاق انتشار الأسرار

- أربعة ملفات حالية تحتوي سلاسل token-shaped؛ القيمة في `T/config.py` تختلف عن القيمة داخل `T/__pycache__/config.cpython-310.pyc`.
- يوجد أيضًا في `README.md:64` و`app_complete.py:213` بالجذر.
- فحص كل Git blobs أنتج **9 سلاسل token-shaped مختلفة** عبر التاريخ، موزعة على source وlogs وHTML tests legacy. لا يعني ذلك أن جميعها صالحة أو نشطة، لكنه يعني أن حذف الملف الحالي وحده لا يكفي.
- لم يتم استدعاء Telegram API للتحقق من الصلاحية، ولم تُطبع القيم.

### SEC-02: قاعدة البيانات العامة

القراءة read-only أظهرت:

- `users`: صف واحد populated، ويشمل Telegram ID وWhatsApp وpayment method وpayment details وحالة completed.
- `registration_log`: صف واحد، وحقل `data` يحتوي مفاتيح `platform`, `whatsapp`, `payment_method`, `payment_details`؛ أي duplicate للبيانات الحساسة.
- `fc26_admin.db`: ستة أسعار افتراضية وثمانية admin log records.

لم تُعرض القيم. سواء كانت البيانات حقيقية أم fixtures، فإن وجودها في public Git يستوجب إزالتها ومراجعة incident privacy.

### حدود الفحص الأمني

- لم يُنفذ SSRF أو طلب شبكي إلى الروابط؛ لا يوجد في النطاق كود يجلب URL، ولذلك أثر SEC-03 هو قبول/تخزين/عرض روابط مضللة وليس SSRF مثبتًا.
- تحذيرات Bandit الخاصة بـ SQL identifiers لم تُصنف كـ SQL injection مؤكد: `update_user_field` يستخدم allowlist، و`get_table_info` يتعامل مع أسماء من SQLite metadata وليست مدخل Telegram مباشر. يظل prepared identifiers/allowlist validation تحسينًا مطلوبًا.
- لا يوجد webhook أو API listener أو file upload handler في النطاق؛ هذه الأسطح NOT APPLICABLE حاليًا.

---

## F. Testing Assessment — تقييم الاختبارات

### F.1 الموجود

- لا توجد unit/integration/E2E tests داخل النطاق.
- تشغيل `pytest -q -p no:cacheprovider` على النطاق انتهى بـ **no tests ran / exit 5**؛ هذا ليس نجاحًا للاختبارات، بل غيابها.
- لا CI، لا coverage، لا type checking، لا lint gate، لا contract tests، لا mutation tests.
- `test_integrated.log` في الجذر ليس اختبارًا آليًا؛ هو traceback stale لمسار خارج الشجرة الحالية.

### F.2 ما تم تشغيله فعلًا في هذا التدقيق

| الفحص | النتيجة |
|---|---|
| In-memory syntax compile لكل ملفات Python | 42/42 ناجحة، 0 syntax errors |
| استيراد وبناء `Application` محليًا مع dummy token وتعطيل network polling | ناجح |
| PTB handler-selection simulation بـ synthetic Updates | أثبت BUG-01 والازدواج بين group=1 وgroup=0 |
| استدعاءات validators وpricing وamount formatting | أثبت SEC-03 وBUG-03 |
| synthetic sell session ثم إدخال كمية | أثبت BUG-02 |
| stale/forged callback simulations | أثبت BUG-04 |
| synthetic DB save/delete | أكد duplication في `registration_log` وبقاء `error_log` بعد الحذف |
| Ruff 0.17.6 | 267 findings؛ معظمها style/typing، مع 30 imports غير مستخدمة و39 blind exception catches وbare excepts |
| Bandit 1.9.4 | 4 findings منخفضة/متوسطة الثقة؛ لا high-confidence injection |
| pip-audit على target requirements | لا known vulnerabilities في resolution بتاريخ الفحص |
| pip-audit على root requirements | 131 vulnerability records في 5 packages |

### F.3 وظائف حرجة بلا تغطية

- routing لكل نوع رسالة وgroup.
- إكمال registration من البداية للنهاية.
- إنشاء sale order وبقاؤه بعد restart.
- منع التلاعب بالسعر وplatform وtransfer type.
- صلاحيات الأدمن لكل command/callback.
- exact-host validation لـ InstaPay.
- redaction وعدم ظهور payment data في logs.
- delete semantics لكل المخازن.
- DB failure injection قبل/بعد إرسال رسائل النجاح.
- backup/restore وترقية schema.
- concurrency وtimeouts وTelegram network failures.

لا يجوز اعتبار syntax success أو application build دليلًا على صحة السلوك؛ الأعطال المؤكدة أعلاه ظهرت رغم نجاح البناء.

---

## G. Performance & Reliability — الأداء والاعتمادية

### G.1 نتائج مؤكدة

- **REL-01 — CWD-dependent DB:** تشغيل الوحدات من CWD مختلف أنشأ `database/fc26_bot.db` و`fc26_admin.db` هناك، وليس بالضرورة بجانب source. قد يؤدي ذلك إلى استخدام قاعدة فارغة أو أسعار مختلفة أو الكتابة في موقع غير متوقع.
- **REL-02 — حالة طيارة وغير محدودة:** `user_sessions` و`pending_sales` وlocks وrate-limit dictionaries عملية محلية ولا cleanup دوري لها. restart يفقدها، و`drop_pending_updates=True` في `main.py:533` قد يتخلص من updates أثناء التوقف.
- **REL-03 — backup/logging claims غير منفذة:** `LOGGING_CONFIG['file']` وrotation موجودان، لكن `logger.py:33-47` يستخدم console فقط. `BACKUP_CONFIG` لا يُستخدم، و`backup_path` ينشئ مجلدًا فقط دون نسخ أو استعادة.
- الكتابة إلى SQLite synchronous داخل async handlers؛ الاستثناء الأوضح هو price update الذي يستخدم executor. أثر ذلك على p95/p99 **UNVERIFIED** ويحتاج benchmark؛ لا أدّعي وجود bottleneck مقاس.
- لا توجد application-level retry/idempotency لإنشاء الطلبات أو إشعارات الأدمن. PTB قد يدير جوانب من polling، لكن ذلك لا يحمي معاملة بيع غير persisted.

### G.2 سيناريوهات فشل متوقعة من الكود

1. restart أثناء بيع: تختفي الجلسة والطلب، ولا يوجد order store لاستعادته.
2. DB write failure: `save_user_step` يعيد False بينما callers يكملون ويعلنون النجاح.
3. تشغيل من CWD مختلف: يبدو وكأن المستخدمين/الأسعار اختفوا لأن التطبيق يفتح DB أخرى.
4. ضغط callbacks/رسائل: لا يوجد rate limiting عام أو bounded sessions.
5. فقدان رسالة أثناء downtime: `drop_pending_updates=True` لا يحاول معالجتها.

### G.3 ما لم يُقاس

لا يوجد benchmark لـ CPU/RAM أو latency أو DB locks أو حمل متزامن حقيقي. اختبار 40 تحديث إحصائي متزامن مصغر لم يُظهر فقدًا، ولذلك لا أصنف سباق `StatisticsOperations.update_daily_metric` كعيب مؤكد؛ يبقى check-then-insert يحتاج اختبار تزامن أقوى عند الإصلاح.

---

## H. Dependencies & CI/CD

### H.1 target requirements

`T/requirements.txt` يحتوي:

- `python-telegram-bot>=22.0`
- `python-dotenv` دون استخدام `load_dotenv` في الكود

pip-audit بتاريخ الفحص لم يجد known vulnerabilities في resolution. لكن عدم التثبيت يعني build غير قابل لإعادة الإنتاج وقد يتغير السلوك مستقبلًا. تمت تجربة 22.8 بنجاح import/build فقط، لا كتشغيل إنتاجي.

### H.2 root legacy requirements

| Package | الإصدار المثبت في root | أدنى إصدار يعالج جميع fix sets الظاهرة في pip-audit* |
|---|---:|---:|
| requests | 2.31.0 | 2.33.0 |
| urllib3 | 2.1.0 | 2.8.0 |
| aiohttp | 3.9.1 | 3.14.4 |
| cryptography | 41.0.7 | 49.0.0 |
| certifi | 2023.11.17 | 2026.10.18 |

\* هذه قيم مستنتجة من advisories التي أعادها pip-audit وليست توصية ترقية عمياء؛ يلزم اختبار توافق مع التطبيق legacy. الإجمالي: **131 vulnerability records في 5 packages**، وبعض السجلات مكررة في output.

إضافات إشكالية:

- root يثبت `python-telegram-bot==21.0.1` بينما target يشترط `>=22.0`.
- `asyncio==3.4.3` اعتماد legacy غير ضروري لوحدة Python القياسية وقد يسبب التباسًا بيئيًا.
- لا lockfile أو hashes أو Python version pin أو SBOM.

### H.3 CI/CD

لا يوجد build/test/security pipeline، ولا release/versioning، ولا artifact integrity، ولا rollback موثق، ولا environment promotion. `main` غير protected عبر branch API. يلزم تأكيد rulesets من صلاحيات المالك لأن public API لا يكشف كل تفاصيل الحماية.

---

## I. Documentation Assessment

- لا يوجد README داخل النطاق يشرح التشغيل أو البيئة أو قاعدة البيانات أو الاختبارات.
- README الجذر قديم ويشير إلى ملفات محذوفة وإلى bot مختلف، ويعرض معلومات حساسة.
- `INTEGRATION_GUIDE.md` و`CHANGELOG.md` يركزان على proxy manager/telegram_bot legacy ولا يوثقان المسار modular الحالي.
- لا `.env.example`، ولا توضيح أن `BOT_TOKEN` يجب أن يكون خارج source.
- لا توثيق لوحدات الكوينز: هل `1000` تعني 1000 coins أم 1000K؟ الرسائل والكود themselves متعارضة.
- لا توثيق لسياسة الخصوصية أو الاحتفاظ بالبيانات أو الحذف أو backup/restore أو incident response.
- لا يمكن لمطور جديد معرفة entrypoint الصحيح من الوثائق؛ يوجد `app_complete.py` وtarget `main.py` وفروع قديمة.

---

## J. Positive Findings — نقاط يجب الحفاظ عليها

1. **بنية modular أولية معقولة:** لا حاجة لإعادة كتابة كاملة؛ الإصلاح التدريجي ممكن.
2. **SQL values parameterized:** أغلب الاستعلامات تستخدم placeholders. `update_user_field` يطبق allowlist على أسماء الأعمدة.
3. **لا primitives خطرة:** لم يظهر `eval`/`exec`/`subprocess`/`os.system`/`pickle` أو shell command construction في النطاق.
4. **لا SSRF surface:** الروابط لا تُجلب من الخادم؛ لا `requests`/`aiohttp`/`urlopen` في النطاق.
5. **Admin authorization موجود ومتكرر:** أوامر ولوحات الأدمن الحساسة تفحص Telegram user ID قبل التنفيذ.
6. **التحقق الرقمي صارم نسبيًا:** أرقام الهاتف والمحافظ المصرية تخضع لطول ونمط واضحين.
7. **تأكيد قبل الحذف:** حذف الملف الشخصي يتطلب callback confirmation مستقلًا.
8. **إدارة اتصال DB الأساسية:** context manager يغلق الاتصال ويعمل rollback عند exceptions.
9. **سعر update serialized:** `AdminOperations` يستخدم single-worker executor وWAL وrollback في مسار تعديل السعر.
10. **syntax/build sanity:** كل source ي compile، والتطبيق يمكن بناؤه محليًا ببيئة الاختبار دون أخطاء import.
11. **target dependencies:** لا known vulnerabilities في pip-audit resolution الحالي، مع ضرورة lockfile.

هذه النقاط لا تعادل جاهزية إنتاجية، لكنها أصول يجب عدم إفسادها أثناء الإصلاح.

---

## K. Technical Debt — الديون التقنية

- 267 Ruff findings؛ منها 30 unused imports و39 blind exception catches و19 f-strings بلا placeholders وbare excepts.
- تكرار pricing/formatting/phone validation/payment keyboards/registration handlers.
- دوال وأزرار legacy غير موصولة: `StartHandler`، `sell_conversation_functions`، `sell_callbacks`، وعدة keyboard builders.
- `services/admin/__init__.py` و`services/sell_coins/__init__.py` يحولان ImportError إلى `None` components؛ ثم `main.py` قد يحاول استدعاء `None()` بدل إظهار ImportError الأصلي.
- broad exception handling يخفي الأعطال أو يحولها إلى False/None دون سياق كافٍ؛ مثال `sell_pricing.py:69-70` يتجاهل خطأ DB ثم يستخدم سعرًا قديمًا.
- config متعددة غير فعالة: `SECURITY_CONFIG` و`STATS_CONFIG` و`BACKUP_CONFIG` وأجزاء من `LOGGING_CONFIG`.
- لا migrations؛ `CREATE TABLE IF NOT EXISTS` لا يحدّث schema قائم.
- foreign keys معرّفة لكن `PRAGMA foreign_keys` الافتراضي 0 في القاعدة المفحوصة.
- timestamps تجمع UTC من SQLite و`datetime.now()` المحلي في واجهات الأدمن.
- artifacts compiled وقواعد بيانات tracked بسبب غياب `.gitignore`.

---

## L. Improvement Opportunities — فرص التحسين مرتبة

### ضرورية قبل الإنتاج

1. إزالة الأسرار وقواعد البيانات من current وhistory، وتدوير التوكنات.
2. إصلاح text dispatcher بحيث يكون لكل رسالة مسار واحد deterministic.
3. إنشاء order store transactional وإشعار أدمن idempotent؛ منع أي success قبل commit.
4. توحيد pricing/amount semantics وإلغاء callback-supplied prices.
5. exact URL host validation وescaping وredaction وسياسة حذف كاملة.
6. تثبيت DB paths وإضافة migrations وbackups وrestore test.
7. اختبارات E2E للمسارات الحرجة وCI protected.

### تحسينات عالية القيمة

- Rate limiting middleware موحد وTTL/bounded caches.
- إزالة الأزرار والوحدات الميتة أو توصيلها فعليًا.
- فصل configuration عن source واستخدام env validation.
- structured logging مع correlation IDs ومنع PII.
- تنظيف root legacy وتحديث dependencies أو أرشفته بوضوح.

### تحسينات لاحقة مبنية على القياس

- نقل DB calls الثقيلة إلى bounded executor أو async DB بعد benchmark.
- caching محسوب للأسعار مع invalidation بعد admin update.
- metrics/tracing وgraceful shutdown وrelease/SBOM.
- إعادة هيكلة تدريجية للوحدات المكررة، وليس rewrite شامل.

---

## M. Risk Register — سجل المخاطر

| Risk | الاحتمالية | الأثر | المؤشر المبكر | المعالجة |
|---|---|---|---|---|
| R1 السيطرة على البوت عبر توكن مكشوف | عالية إذا كان التوكن صالحًا | حرج | نشاط Telegram غير معروف | SEC-01 / REM-001 |
| R2 تسرب بيانات شخصية/مالية من Git | مؤكدة ك انكشاف | حرج | clones/forks أو شكاوى خصوصية | SEC-02 / REM-002 |
| R3 تعذر إكمال التسجيل | عالية جدًا | حرج | توقف المستخدمين بعد اختيار المنصة | BUG-01 / REM-003 |
| R4 فقدان طلبات البيع | عالية جدًا | حرج | شكاوى «أرسلت الطلب ولم يتواصل أحد» | BUG-02 / REM-004 |
| R5 تسعير خاطئ أو تلاعب بالسعر | عالية | high/مالي | عروض 0 أو اختلاف السعر عن لوحة الأدمن | BUG-03/04 / REM-005/006 |
| R6 روابط دفع مضللة | متوسطة | high | نطاقات غير رسمية في payment details | SEC-03 / REM-007 |
| R7 تسرب PII في logs وعدم حذفها | عالية | high | ظهور أرقام/بطاقات في console أو hosting logs | SEC-04/05 / REM-010 |
| R8 فتح قاعدة مختلفة حسب CWD | متوسطة | high | اختفاء مستخدمين أو أسعار بعد تغيير startup | REL-01 / REM-009 |
| R9 ثغرات legacy dependencies | متوسطة إذا استُخدمت | high | pip-audit/Dependabot alerts | DEP-01 / REM-016 |
| R10 regressions دون اكتشاف | عالية | high | أعطال متكررة بعد fixes | QA-01 / REM-016 |
| R11 فقدان state ونمو الذاكرة | متوسطة | medium/high | RSS متزايد وبطء بعد uptime | REL-02 / REM-011/019 |
| R12 اتساع الفجوة بين الوثائق والكود | عالية | medium | تشغيل entrypoints خاطئة | DOC-01 / REM-017 |

---

## N. Final Engineering Verdict — الحكم الهندسي النهائي

**الحكم: NOT PRODUCTION READY.** المشروع ليس مجرد نظام يحتاج تحسينات شكلية؛ به مساران أساسيان لا يؤديان وظيفتهما كما تعلنان الواجهة، إضافة إلى انكشاف حرج للأسرار والبيانات.

ما تم التحقق منه فعليًا:

- HEAD والشجرة والفروع وPRs وIssues وActions والاعتماديات والوثائق.
- جميع ملفات Python الـ42 في النطاق قراءةً، وsyntax compile لها.
- بناء التطبيق محليًا ببيئة معزولة ودون polling شبكي.
- handler routing عبر synthetic Updates.
- سلوك validators/pricing/amount/callback/session/order persistence/delete على بيانات synthetic.
- schemas وعدّادات قواعد البيانات دون كشف القيم.
- Ruff وBandit وpip-audit وpytest collection.

ما لم يتم إثباته:

- صلاحية التوكنات أو هوية مالك البيانات في DB.
- تشغيل Telegram حقيقي أو E2E مع Telegram/InstaPay.
- أداء تحت حمل حقيقي أو توافق Windows أو Python 3.10 runtime.
- سلامة كل التاريخ من كل أنواع الأسرار؛ المسح التاريخي ركز على token-shaped strings.
- فحص line-by-line لكل `app_complete.py` legacy في الجذر؛ فُحص syntax وsecrets وmanifest/docs، بينما التركيز الوظيفي كان النطاق الذي أرسلته.

لا يمكن لأي تدقيق أن يضمن «صفر ثغرات»، لكن جميع النتائج أعلاه مدعومة بدليل أو موسومة UNVERIFIED، ولم تُختلق مشكلة نظرية على أنها مؤكدة.

---

# O. Detailed Findings Register — سجل النتائج التفصيلي

## SEC-01 — أسرار بوت مضمّنة ومنتشرة في Git

- **الخطورة/الحالة:** CRITICAL — exposure VERIFIED؛ صلاحية التوكنات UNVERIFIED.
- **الدليل:** `T/config.py:15` يستخدم fallback hardcoded؛ `T/__pycache__/config.cpython-310.pyc` يحمل قيمة token-shaped مختلفة؛ root `README.md:64` و`app_complete.py:213`؛ 9 قيم token-shaped مختلفة عبر history.
- **Root cause:** إدارة أسرار غائبة، fallback خطير، وغياب `.gitignore` وسياسة rotation.
- **الأثر:** أي شخص حصل على توكن صالح قد يتحكم في البوت ويقرأ updates أو ينتحل هويته؛ القيم في history تبقى بعد الحذف.
- **إعادة إنتاج آمنة:** secret scan على blobs الحالية والتاريخية؛ لم يتم الاتصال بالخدمة.
- **الحل:** إبطال/تدوير، جعل env إلزاميًا، حذف artifacts، تنظيف history بموافقة المالك، وإضافة secret scanning.
- **اختبار الإصلاح:** fresh clone لا يحتوي token patterns؛ التشغيل دون env يفشل برسالة واضحة؛ التأكد من إبطال القديم.

## SEC-02 — قاعدة بيانات populated داخل مستودع عام

- **الخطورة/الحالة:** CRITICAL — presence VERIFIED؛ واقعية البيانات UNVERIFIED.
- **الدليل:** `T/database/fc26_bot.db` يحتوي `users=1` و`registration_log=1`؛ الحقول الحساسة populated وتكررت مفاتيحها في log. `T/fc26_admin.db` يحتوي `admin_logs=8`.
- **Root cause:** رفع runtime artifacts بدل schema/fixtures، وعدم وجود ignore/data governance.
- **الأثر:** انكشاف محتمل لـ Telegram ID وWhatsApp وpayment destination/card-like data وسجل أدمن.
- **إعادة إنتاج آمنة:** SQLite `mode=ro&immutable=1` وعدّ الصفوف وطول الحقول فقط.
- **الحل:** إزالة من current/history، تقييم incident، استبدال بـ empty schema/synthetic fixtures، وتدوير أي credentials ظهرت في logs.
- **اختبار الإصلاح:** لا `.db` أو قيم PII في current/history؛ بيئة جديدة تنشئ schema فارغًا.

## SEC-03 — قبول InstaPay hosts مضللة

- **الخطورة/الحالة:** HIGH — VERIFIED.
- **الدليل:** `T/validators/payment_validator.py:159-226` يبحث عن substring؛ `T/validators/url_validator.py:52` يستخدم `domain in parsed.netloc`.
- **Root cause:** الخلط بين «يحتوي النص على domain» و«hostname يطابق domain».
- **الأثر:** روابط phishing أو payment diversion قد تُقبل وتُخزن وتُعرض. لم يثبت SSRF لأن البوت لا يجلب الرابط.
- **إعادة إنتاج آمنة:** قُبلت `https://instapay.com.eg.evil.example/pay` و`https://instapay.com.eg@evil.example/path` و`https://evil.example/?next=instapay.com.eg`.
- **الحل:** `urlsplit`، اشتراط `https`، مقارنة `hostname` exact أو subdomain policy صريحة، رفض userinfo والمنافذ/المحارف غير المتوقعة.
- **اختبار الإصلاح:** table-driven tests لـ userinfo وquery-string domains وsuffix domains وIDN وencoded hosts وhttp.

## SEC-04 — PII وبيانات مالية في logs وstorage دون تقليل

- **الخطورة/الحالة:** HIGH — VERIFIED.
- **الدليل:** `T/main.py:91` يسجل user_data كاملة؛ `:278` يسجل raw message؛ `:340` يسجل WhatsApp كاملًا؛ `T/database/operations.py:52` يخزن `str(data)` في `registration_log`؛ `T/messages/confirmation_msgs.py:37,79` يعرض رقم البطاقة كاملًا.
- **Root cause:** غياب redaction/data-minimization/retention، وتكرار البيانات بين users وlogs.
- **الأثر:** انكشاف في hosting console وقاعدة البيانات والنسخ الاحتياطية؛ توسيع أثر أي اختراق.
- **إعادة إنتاج آمنة:** حفظ synthetic step أظهر تسجيل dictionary كاملة في `registration_log`.
- **الحل:** structured redacted logging، منع raw message logging، masking، عدم تكرار payment details في logs، وتشفير/تقييد الوصول عند الحاجة.
- **اختبار الإصلاح:** log capture وDB assertions تثبت عدم وجود phone/card/payment values.

## SEC-05 — الحذف لا يشمل كل البيانات

- **الخطورة/الحالة:** MEDIUM — VERIFIED.
- **الدليل:** `T/database/operations.py:102-112` يحذف `users` و`registration_log` فقط؛ `T/handlers/profile_delete_handler.py:131-146` يعلن مسح سجل الأخطاء وكل البيانات؛ لا تكامل مع sell sessions/pending sales.
- **Root cause:** delete workflow يغطي subset فقط، والحالة موزعة بين DB وmemory.
- **الأثر:** بقاء Telegram ID في `error_log` أو sale state بعد طلب الحذف؛ مخالفة توقع المستخدم.
- **إعادة إنتاج آمنة:** synthetic user مع error_log ثم delete: `users=0`, `registration_log=0`, `error_log=1`.
- **الحل:** delete/anonymize transaction لكل المخازن، وإبطال sessions/orders وفق retention policy.
- **اختبار الإصلاح:** seed كل store ثم delete والتحقق من الصفر أو anonymization الموثقة.

## SEC-06 — ضوابط الأمان والـrate limiting غير مطبقة

- **الخطورة/الحالة:** MEDIUM — VERIFIED.
- **الدليل:** `T/config.py:65-72` يعرّف limits/blocked chars؛ لا references وظيفية لها. `is_rate_limited` مستخدم في `main.py:80` فقط. `utils/locks.py:157-175` يحتفظ بطلبات المستخدمين بلا eviction شامل.
- **Root cause:** configuration declarative دون middleware/wiring.
- **الأثر:** spam وresource consumption، واختلاف السلوك عن الادعاءات الأمنية.
- **الحل:** middleware موحد، input size limit، rate limits لكل user/global/action، وbounded/TTL stores.
- **اختبار الإصلاح:** تجاوز الحدود يرفض الطلبات، والمستخدمون الخاملون يُزالون من الذاكرة.

## SEC-07 — HTML غير مهرب في الرسائل

- **الخطورة/الحالة:** LOW — VERIFIED code path؛ الاستغلال خارج ذات المستخدم UNVERIFIED.
- **الدليل:** `T/main.py:367` يرسل summary بـ HTML؛ `T/messages/summary_messages.py:30-43` يدرج DB values؛ `payment_validator` قبل `<b>` داخل URL؛ admin unknown callback يعرض `query.data` داخل HTML.
- **Root cause:** غياب output encoding حسب السياق.
- **الأثر:** كسر Telegram entity parsing وفشل إرسال summary/self-DoS أو تزوير تنسيق الرسالة؛ لا يثبت تنفيذ script في Telegram.
- **الحل:** `html.escape` لكل قيمة غير موثوقة، وallowlist للقيم، ورفض control/markup في URL.
- **اختبار الإصلاح:** payloads بعلامات HTML لا تغيّر البنية ولا تسبب `BadRequest`.

## BUG-01 — catch-all handler يكسر التسجيل

- **الخطورة/الحالة:** CRITICAL — VERIFIED dynamically.
- **الدليل:** `T/services/sell_coins/sell_handler.py:44`؛ التسجيل في `T/main.py:475-477` قبل `main.py:505`.
- **Root cause:** أكثر من catch-all في group واحد وسوء فهم groups.
- **الأثر:** `handle_message` لا يُختار؛ WhatsApp/payment details لا تُعالج؛ رسالة المستخدم قد لا تتلقى ردًا.
- **إعادة إنتاج آمنة:** PTB 22.8 `check_update` لرسالة عادية اختار sell handler index 20، ولم يختر main handler index 31.
- **الحل:** catch-all واحد وdispatcher مركزي يوجه حسب حالة المستخدم؛ admin path ضمن نفس dispatcher أو state-aware filters.
- **اختبار الإصلاح:** routing tests + E2E registration؛ admin price input مرة واحدة فقط.

## BUG-02 — طلبات البيع لا تُحفظ

- **الخطورة/الحالة:** CRITICAL — VERIFIED dynamically.
- **الدليل:** `T/services/sell_coins/sell_handler.py:314-333` يعلن الحفظ ثم يمسح session؛ لا DB write؛ `_create_sale_request` في `:528-544` ليس في هذا المسار؛ `database/models.py` لا يحتوي sales table.
- **Root cause:** UI flow مكتمل شكليًا دون order model/repository/notification.
- **الأثر:** فقدان الطلبات، ادعاء رقم طلب غير موجود، وعدم وصول شيء للأدمن.
- **إعادة إنتاج آمنة:** synthetic amount 1000: `pending_sales_count=0`, `session_exists_after=False` مع رسالة saved.
- **الحل:** order table + transaction + idempotency + admin notification/outbox + success بعد commit.
- **اختبار الإصلاح:** restart persistence، duplicate callbacks، notification failure، وعدم success عند DB failure.

## BUG-03 — تسعير ووحدات كمية متعارضة

- **الخطورة/الحالة:** HIGH — VERIFIED dynamically.
- **الدليل:** `T/services/sell_coins/sell_handler.py:298,583-613`؛ `T/services/sell_coins/sell_pricing.py:26-74`؛ `T/services/sell_coins/sell_conversation_handler.py:62-72`؛ `T/services/sell_coins/sell_messages.py:50-60`؛ الادعاء في `admin_messages.py:219-220`.
- **Root cause:** ثلاث implementations ومفاهيم K/M غير متسقة، وعدم وجود pricing contract.
- **الأثر:** أسعار صفر/خاطئة، instant أغلى أو أرخص بحسب المسار، وتحديث الأدمن لا يؤثر في السعر الفعلي.
- **إعادة إنتاج آمنة:** 50 -> `50 K` وسعر 0؛ 1000 -> `1٬000 M` وسعر 5؛ 20000 -> normal 100/instant 120 مقابل 112/106 في implementation أخرى.
- **الحل:** مصدر تسعير واحد، وحدات صحيحة، Decimal/rounding محدد، وحدود متفق عليها؛ السعر دائمًا server-side.
- **اختبار الإصلاح:** golden tests لكل الحدود وadmin update وfallback وrounding.

## BUG-04 — callbacks غير stateful وتثق ببيانات العميل

- **الخطورة/الحالة:** HIGH — VERIFIED dynamically.
- **الدليل:** `T/services/sell_coins/sell_handler.py:140` و`:192` و`:344-351` و`:377-380` و`:405-429`.
- **Root cause:** callback_data يعامل كمدخل موثوق، ولا يوجد session/state validation.
- **الأثر:** `KeyError` عند stale callback، إنشاء sale بقيم None، قبول price arbitrary، ورسالة نجاح دفع حتى دون session.
- **إعادة إنتاج آمنة:** missing session -> `KeyError: 999`؛ `sell_confirm_pc_20000_1` -> session price = 1.
- **الحل:** callback يحتوي action + opaque session ID فقط؛ السعر والكمية من server، مع state machine وexpiry وidempotency.
- **اختبار الإصلاح:** stale/replayed/forged/out-of-order callbacks كلها آمنة ولا تغير state.

## BUG-05 — تجاهل فشل الكتابة وإعلان النجاح

- **الخطورة/الحالة:** HIGH — code path VERIFIED؛ إنتاج fault فعلية لم يُختبر على DB حقيقية.
- **الدليل:** `T/main.py:114,217,252,335,370` لا تفحص boolean؛ `T/main.py:361-370` يرسل success قبل completed save؛ `T/database/operations.py:57-59` يبتلع exception ويعيد False.
- **Root cause:** fire-and-forget persistence وعدم ربط الرسالة بنتيجة transaction.
- **الأثر:** المستخدم يعتقد أن بياناته/تسجيله حُفظ بينما DB فشل أو بقي في خطوة سابقة.
- **الحل:** فحص النتائج، transaction boundaries، إرسال success بعد commit، ورسالة retry عند الفشل.
- **اختبار الإصلاح:** fault injection على كل write؛ لا success قبل commit ولا state جزئي.

## BUG-06 — تحقق سعر الأدمن متساهل والجلسة بلا انتهاء

- **الخطورة/الحالة:** MEDIUM — VERIFIED.
- **الدليل:** `T/services/admin/price_management.py:33` يحذف كل غير الأرقام؛ `T/services/admin/admin_handler.py:318,448-452` لا TTL أو تأكيد نهائي.
- **Root cause:** normalization بدل strict validation، وsession state دائم.
- **الأثر:** نص غير مقصود قد يصبح سعرًا؛ جلسة قديمة قد تجعل رقمًا لاحقًا تعديلًا للسعر.
- **إعادة إنتاج آمنة:** `abc5600xyz` و`-5600` -> 5600؛ `5,600` -> 5600.
- **الحل:** fullmatch للأرقام، عرض old/new وتأكيد، TTL وإلغاء عند أي navigation.
- **اختبار الإصلاح:** رفض أي letters/signs، وانتهاء الجلسة وعدم تعديل DB.

## BUG-07 — أزرار ومسارات ميتة

- **الخطورة/الحالة:** MEDIUM — VERIFIED by callback/handler mapping.
- **الدليل:** `T/services/sell_coins/sell_keyboards.py:58,66-68,78,106` تولد callbacks مثل `sell_back_instructions` و`sell_status` و`sell_main_menu` و`sell_retry`؛ `sell_handler.py:435-466` لا يغطيها جميعًا.
- **Root cause:** migration غير مكتملة وتكرار legacy/new flows.
- **الأثر:** أزرار لا تستجيب أو تعرض debug بدل وظيفة، وفقدان ثقة المستخدم.
- **الحل:** حذف غير المنفذ أو تنفيذه، وإنشاء callback registry test.
- **اختبار الإصلاح:** كل callback_data في كل keyboard له handler وفرع نجاح/فشل.

## BUG-08 — معلومات الملف الشخصي غير دقيقة

- **الخطورة/الحالة:** LOW — VERIFIED.
- **الدليل:** `T/messages/summary_messages.py:43` يعرض «مكتمل» دائمًا؛ `:52-74` لا يطابق `playstation/xbox/pc` وpayment keys المخزنة؛ `welcome_messages.py` continuation تتوقع keys لا يمررها `main.py`.
- **Root cause:** schema/UI drift.
- **الأثر:** حالة ومنصة وطريقة دفع غير صحيحة أو generic.
- **الحل:** استخدام enums/display maps موحدة والحالة الفعلية.
- **اختبار الإصلاح:** snapshot tests لكل registration_step وplatform/payment.

## REL-01 — قواعد البيانات تعتمد على CWD

- **الخطورة/الحالة:** HIGH — VERIFIED.
- **الدليل:** `T/database/connection.py:19-26`؛ `T/database/admin_operations.py:18,27`؛ `T/config.py:18-22`.
- **Root cause:** relative paths بدل project/env paths.
- **الأثر:** تشغيل من مكان مختلف يفتح أو ينشئ DB مختلفة، وقد يبدو كأنه فقدان بيانات أو أسعار.
- **إعادة إنتاج آمنة:** import من runtime CWD أنشأ DB هناك.
- **الحل:** `Path(__file__).resolve()` وenv `DATABASE_PATH` و`ADMIN_DATABASE_PATH` مع validation.
- **اختبار الإصلاح:** التشغيل من CWDين يستخدم نفس absolute DB path.

## REL-02 — state طيارة وذاكرة غير محدودة وفقد updates

- **الخطورة/الحالة:** MEDIUM — code VERIFIED؛ الأثر تحت الحمل UNVERIFIED.
- **الدليل:** `T/services/sell_coins/sell_handler.py:27-28,62,535`؛ `T/utils/locks.py:84-106,157-175` دون scheduler؛ `T/main.py:533`.
- **Root cause:** process-local unbounded state وعدم وجود lifecycle/recovery policy.
- **الأثر:** restart يفقد sessions/orders، وذاكرة تنمو مع المستخدمين، وupdates تُسقط.
- **الحل:** persistence للحالة المهمة، TTL/bounded caches، cleanup job، وعدم drop updates دون سياسة recovery.
- **اختبار الإصلاح:** restart/load tests وثبات الذاكرة بعد churn.

## REL-03 — logging rotation وbackups غير موجودة فعليًا

- **الخطورة/الحالة:** MEDIUM — VERIFIED.
- **الدليل:** `T/config.py:52-58,108-113`؛ `T/utils/logger.py:33-47` console فقط؛ `T/database/connection.py:25-26` ينشئ backup dir فقط.
- **Root cause:** configuration لم تُنفذ.
- **الأثر:** لا retention منظم ولا recovery من corruption/deletion.
- **الحل:** logging strategy حقيقية وbackup schedule وencryption وrestore runbook.
- **اختبار الإصلاح:** restore drill يعيد DB متسقة ويقيس RPO/RTO.

## ARC-01 — تكرار وmigration غير مكتمل وآثار import

- **الخطورة/الحالة:** MEDIUM — VERIFIED.
- **الدليل:** `T/handlers/start_handler.py` و`continue_handler.py` خارج `main.py`؛ `T/services/sell_coins/sell_conversation_functions.py` و`sell_callbacks.py` غير مسجلة؛ `T/database/models.py:118-120`.
- **Root cause:** إبقاء implementations قديمة بجانب الجديدة دون canonical path.
- **الأثر:** سلوك متعارض وصعوبة knowing what runs، واختبارات قد تمر على كود لا يعمل.
- **الحل:** اختيار implementation واحدة، حذف/أرشفة الباقي، وإزالة side effects من import.
- **اختبار الإصلاح:** dependency graph واضح وsmoke tests على entrypoint واحد.

## DB-01 — migrations وFK وtime consistency

- **الخطورة/الحالة:** LOW/MEDIUM — VERIFIED.
- **الدليل:** `T/database/models.py:18-64` يعتمد `CREATE IF NOT EXISTS` فقط؛ `PRAGMA foreign_keys=0` في DB المفحوصة؛ `admin_operations.py:236-238` يستخدم local `datetime.now()` بينما SQLite defaults UTC.
- **Root cause:** لا schema versioning أو conventions موحدة.
- **الأثر:** schema drift وorphans وأوقات غير متسقة.
- **الحل:** migrations، `foreign_keys=ON`، UTC everywhere، وindexes/constraints حسب الحاجة.
- **اختبار الإصلاح:** migration من كل نسخة سابقة وFK/time tests.

## QA-01 — غياب tests وCI وbranch protection

- **الخطورة/الحالة:** HIGH — VERIFIED.
- **الدليل:** pytest no tests/exit 5؛ GitHub Actions total_count=0؛ branches protected=false؛ لا test files.
- **Root cause:** لا quality gates أو مراجعة آلية.
- **الأثر:** أعطال حرجة وصلت دون اكتشاف، واحتمال regression مرتفع.
- **الحل:** test pyramid وCI وrequired checks وreview/branch protection.
- **اختبار الإصلاح:** PR تجريبي يفشل عند حذف handler أو كسر validator.

## DEP-01 — root dependencies بها ثغرات معروفة

- **الخطورة/الحالة:** HIGH إذا استُخدم root legacy — VERIFIED by pip-audit.
- **الدليل:** `requirements.txt` root يثبت requests/urllib3/aiohttp/cryptography/certifi إصدارات قديمة؛ 131 records.
- **Root cause:** pins قديمة وعدم وجود update/audit process.
- **الأثر:** انكشاف حسب مسارات استخدام المكتبات في التطبيق legacy؛ لا يمكن نسبتها جميعًا إلى target.
- **الحل:** تحديد canonical app، تحديث متوافق أو أرشفة legacy، وlock/audit.
- **اختبار الإصلاح:** pip-audit clean أو accepted documented exceptions مع tests.

## DEP-02 — target builds غير قابلة لإعادة الإنتاج

- **الخطورة/الحالة:** MEDIUM — VERIFIED.
- **الدليل:** `T/requirements.txt:5,8` unpinned/unbounded و`python-dotenv` غير مستخدمة.
- **Root cause:** لا lock/constraints/Python version.
- **الأثر:** dependency drift وبناء مختلف بين البيئات.
- **الحل:** pin tested versions أو lock hashes، إزالة unused، وتحديد Python.
- **اختبار الإصلاح:** clean env rebuild مرتين ينتج نفس versions وsmoke tests.

## DOC-01 — وثائق خاطئة أو غائبة

- **الخطورة/الحالة:** MEDIUM — VERIFIED.
- **الدليل:** root `README.md:45-55` يشير إلى ملفات غير موجودة؛ لا README في target؛ `INTEGRATION_GUIDE.md` و`CHANGELOG.md` legacy.
- **Root cause:** أكثر من generation في repo دون canonical docs.
- **الأثر:** تشغيل خاطئ وإعداد env/DB غير صحيح.
- **الحل:** README للـ target، `.env.example`، entrypoint واحد، runbook، وأرشفة legacy docs.
- **اختبار الإصلاح:** مطور جديد يتبع الوثيقة على clean clone وينجح دون أسئلة.

## MNT-01 — جودة كود وثقل صيانة

- **الخطورة/الحالة:** LOW — VERIFIED.
- **الدليل:** Ruff 267 findings؛ منها 30 F401 و39 BLE001 و19 F541 وE722؛ Bandit 4 findings.
- **Root cause:** لا lint gate وbroad exception/duplicated code.
- **الأثر:** ضوضاء تخفي الأخطاء الحقيقية وتبطئ الصيانة.
- **الحل:** staged lint، إزالة dead code، ومعالجة exceptions المقصودة فقط.
- **اختبار الإصلاح:** CI lint/type checks مع baseline يتناقص دون كبت أعمى.

## PERF-01 — احتمال حجب event loop

- **الخطورة/الحالة:** INFO — UNVERIFIED performance impact.
- **الدليل:** عمليات `sqlite3` synchronous تُستدعى من async handlers في `database/operations.py` ومعظم `admin_operations.py`.
- **Root cause:** sync DB في async application.
- **الأثر المحتمل:** latency تحت concurrency؛ لا يوجد قياس يثبت حجم المشكلة.
- **الحل:** لا تغيير معماري قبل benchmark؛ عند الحاجة bounded executor/async DB وtimeouts.
- **اختبار الإصلاح:** p95/p99 وthroughput وevent-loop lag قبل/بعد وتحت حمل متفق عليه.

---

# P. MASTER REMEDIATION PLAN — خطة الإصلاح

> لا تُنفذ أي مهمة قبل GO. P0/P1 ضرورية، P2 مهمة للجودة والاعتمادية، P3 تحسينية مبنية على الدليل/القياس، P4 اختيارية. يجب تنفيذ migrations على نسخ synthetic أولًا.

## P0 — احتواء انكشاف الحرج

### REM-001 — إبطال الأسرار وإصلاح Configuration

- **المشكلة:** SEC-01.
- **الملفات:** `T/config.py`، root `README.md`، `app_complete.py`، جميع `__pycache__`، CI secret scanning، deployment env.
- **التغيير:** إبطال/تدوير التوكنات؛ `BOT_TOKEN` required env دون fallback؛ حذف القيم من current/history؛ إضافة `.gitignore` وsecret scanning؛ إنشاء `.env.example` بقيمة placeholder فقط.
- **الاعتماديات:** صلاحية مالك البوت على BotFather/الجهاز الإنتاجي؛ قرار نافذة rotation.
- **الاختبارات:** scan للـ current وكل history؛ startup test دون env يفشل برسالة غير حساسة؛ smoke test بالتوكن الجديد.
- **Acceptance:** لا token-shaped values في fresh clone/history بعد rewrite المتفق عليه؛ القديم revoked؛ env هي المصدر الوحيد.
- **Regression risks:** توقف البوت إذا لم تُضبط env قبل deploy؛ يجب staged rollout.
- **التحقق النهائي:** secret scan + startup config test + Telegram smoke test بإذن المالك.

### REM-002 — إزالة قواعد البيانات وPII من Git

- **المشكلة:** SEC-02 وSEC-04.
- **الملفات:** `T/database/fc26_bot.db`، `T/fc26_admin.db`، `.gitignore`، fixtures/schema migrations.
- **التغيير:** إزالة DBs من current/history؛ استبدالها بـ schema فارغ وsynthetic fixtures؛ تقييم ما إذا كانت البيانات حقيقية وتوثيق incident/notification decision؛ فحص logs التاريخية.
- **الاعتماديات:** قرار المالك حول البيانات والتنبيه؛ REM-015 لإنشاء schema بديل.
- **الاختبارات:** secret/PII scan و`git ls-files` assertions؛ fresh install ينشئ DB فارغًا.
- **Acceptance:** لا DB أو payment/phone/Telegram values في current/history؛ لا فقدان للبيانات التي يقرر المالك الاحتفاظ بها بشكل قانوني وآمن.
- **Regression risks:** فقدان بيانات مطلوبة؛ يجب أخذ نسخة مشفرة ومصرح بها قبل التنظيف.
- **التحقق النهائي:** clone جديد + schema init + مراجعة privacy checklist.

## P1 — إصلاح الوظائف الحرجة والأمن عالي الأثر

### REM-003 — توحيد text routing وإصلاح groups

- **المشكلة:** BUG-01 وجزء من SEC-06.
- **الملفات:** `T/services/sell_coins/sell_handler.py`، `T/main.py`، `T/services/admin/admin_handler.py`، اختبارات routing جديدة.
- **التغيير:** إزالة catch-all من `SellCoinsHandler.get_handlers()`؛ إنشاء dispatcher نصي واحد يحدد admin price/sell amount/registration/completed بحسب state. لا تعتمد على تعدد groups كـ priority. منع معالجة الرسالة مرتين.
- **الاعتماديات:** لا شيء قبل البدء؛ يجب تنسيقه مع REM-006 للـ session model.
- **الاختبارات:** ordinary text -> registration؛ sell amount -> sell فقط؛ admin price -> admin مرة واحدة؛ unknown text -> fallback واضح.
- **Acceptance:** E2E registration وsell وadmin تنجح دون swallowed/double messages.
- **Regression risks:** تغيير أولوية admin/sell؛ يلزم matrix tests لكل state.
- **التحقق النهائي:** `Application.process_update` مع mocked Bot API وrouting assertions.

### REM-004 — إنشاء إدارة طلبات دائمة

- **المشكلة:** BUG-02.
- **الملفات:** `database/models.py`، `database/operations.py` أو repository جديد، `sell_handler.py`، admin notifications.
- **التغيير:** جدول orders بمعرف UUID/ULID، user_id، platform، transfer_type، amount، quoted_price، status، idempotency_key، timestamps UTC؛ transaction ثم success؛ إشعار أدمن/outbox قابل لإعادة المحاولة؛ state machine للطلب.
- **الاعتماديات:** REM-003 وREM-005 وREM-009 وREM-015.
- **الاختبارات:** create/restart/read، duplicate callback، DB failure، notification failure، retry دون duplication.
- **Acceptance:** لا رسالة «تم الحفظ» دون order committed؛ الأدمن يرى كل order؛ إعادة التشغيل لا تفقده.
- **Regression risks:** schema migration وازدواج إشعارات؛ يلزم idempotency واختبار rollback.
- **التحقق النهائي:** E2E sale ثم restart ثم استعلام order ومطابقة السعر والحالة.

### REM-005 — توحيد التسعير ووحدات الكمية

- **المشكلة:** BUG-03 والادعاء غير الصحيح في admin messages.
- **الملفات:** `sell_handler.py`، `sell_pricing.py`، `sell_conversation_handler.py`، `sell_messages.py`، `price_management.py`، `admin_messages.py`.
- **التغيير:** pricing service واحد؛ تعريف صريح للوحدة والحدود وnormal/instant وrounding؛ إزالة الثوابت المتعارضة؛ استخدام DB price أو fallback معلن وم logged؛ تصحيح K/M formatting.
- **الاعتماديات:** قرارات المالك عن الكميات والأسعار؛ REM-004 يستهلك الناتج.
- **الاختبارات:** golden tests للقيم 50/199/1000/20000/50000/1M وكل transfer type وplatform وadmin update.
- **Acceptance:** كل الواجهات تعرض نفس السعر لنفس المدخل؛ لا 0 غير مقصود؛ تحديث الأدمن ينعكس في quote الفعلي.
- **Regression risks:** تغيير أسعار معلنة/مالية؛ يلزم اعتماد owner ومقارنة snapshots قبل/بعد.
- **التحقق النهائي:** quote consistency suite + مراجعة يدوية لعينات.

### REM-006 — تقوية callbacks وstate machine

- **المشكلة:** BUG-04.
- **الملفات:** `sell_handler.py`، `sell_keyboards.py`، session repository.
- **التغيير:** callback_data لا يحمل السعر؛ يحمل action ومعرف session opaque؛ الخادم يتحقق من user/session/step/platform/amount/expiry؛ الاستجابة للـ stale/replay تكون idempotent؛ ولا تُقبل طلبات فارغة.
- **الاعتماديات:** REM-003 وREM-004 ويفضل REM-011 لـ TTL.
- **الاختبارات:** forged price، stale callback، double-click، out-of-order، callback بعد restart.
- **Acceptance:** لا تغيير state أو سعر من client-supplied values؛ لا exceptions للمستخدم.
- **Regression risks:** أزرار قديمة في محادثات Telegram تتوقف عن العمل عمدًا؛ يجب رسالة restart واضحة.
- **التحقق النهائي:** security callback suite وE2E.

### REM-007 — exact URL validation وHTML-safe output

- **المشكلة:** SEC-03 وSEC-07.
- **الملفات:** `payment_validator.py`، `url_validator.py`، `main.py`، `messages/*`، admin callback rendering.
- **التغيير:** `urlsplit` exact hostname وhttps؛ رفض userinfo/control chars؛ `html.escape` لكل user/DB value؛ central safe-message helper.
- **الاعتماديات:** لا شيء؛ يجب اختبار التوافق مع روابط InstaPay الحقيقية دون جلبها.
- **الاختبارات:** malicious host/suffix/userinfo/query/HTML payloads وvalid controls.
- **Acceptance:** الروابط المضللة ترفض، والقيم الصالحة تمر دون كسر formatting.
- **Regression risks:** رفض صيغ روابط كانت مقبولة؛ اجمع عينات legitimate بموافقة المالك.
- **التحقق النهائي:** validator suite + mocked Telegram parse tests.

### REM-008 — ضمان سلامة writes ورسائل النجاح

- **المشكلة:** BUG-05.
- **الملفات:** `main.py`، `database/operations.py`، `database/connection.py`.
- **التغيير:** فحص كل boolean؛ transaction للخطوة وما يرتبط بها؛ success بعد commit؛ rollback/رسالة retry؛ عدم إخفاء exceptions المطلوبة للتشخيص.
- **الاعتماديات:** REM-003 وREM-015.
- **الاختبارات:** fault injection على كل write، وقياس state بعد failure.
- **Acceptance:** لا success كاذب ولا partial registration state.
- **Regression risks:** رسائل فشل أكثر ظهورًا عند DB issues؛ هذا مقصود ويجب monitored.
- **التحقق النهائي:** failure-mode integration suite.

### REM-009 — تثبيت مسارات قواعد البيانات

- **المشكلة:** REL-01.
- **الملفات:** `config.py`، `database/connection.py`، `database/admin_operations.py`، deployment docs.
- **التغيير:** base dir من `Path(__file__)` وenv overrides؛ منع الكتابة الصامتة إلى DB جديدة في production؛ log للمسار دون بيانات حساسة.
- **الاعتماديات:** قرار deployment layout؛ تنسيق مع REM-002 حتى لا تُستخدم DB القديمة المكشوفة.
- **الاختبارات:** تشغيل من CWDين وenv paths، والتحقق من نفس absolute path.
- **Acceptance:** deterministic DB path في كل startup.
- **Regression risks:** migration لموقع DB قائم؛ يلزم backup ونقل موثق.
- **التحقق النهائي:** config tests + deployment smoke test.

### REM-010 — تقليل PII وإكمال الحذف

- **المشكلة:** SEC-04 وSEC-05.
- **الملفات:** `main.py`، logger، `database/operations.py`، `profile_delete_handler.py`، sell session/order stores، message templates.
- **التغيير:** redaction/masking؛ إيقاف raw message logs؛ منع تكرار payment details في registration_log؛ حذف/anonymize error_log وorders/sessions وفق retention؛ عدم عرض full card number.
- **الاعتماديات:** قرارات retention والمالك؛ REM-004 وREM-011.
- **الاختبارات:** log capture، DB content assertions، delete-all-stores، وretention tests.
- **Acceptance:** لا PII في logs، والحذف يطابق النص المعروض.
- **Regression risks:** فقدان forensic data أو orders لازمة قانونًا؛ يجب policy معتمدة.
- **التحقق النهائي:** privacy checklist + synthetic E2E deletion.

## P2 — الجودة والاعتمادية

### REM-011 — Rate limiting وbounded state

- **المشكلة:** SEC-06 وREL-02.
- **الملفات:** `utils/locks.py`، dispatcher، sell/admin sessions، config.
- **التغيير:** middleware لكل user/action/global، max input length، TTL للـ sessions وlocks وrate buckets، cleanup scheduler، وbackpressure.
- **الاعتماديات:** REM-003.
- **الاختبارات:** burst/spam/idle eviction/memory churn/restart.
- **Acceptance:** limits فعالة والذاكرة bounded والطلبات المشروعة لا تتأثر ضمن الحدود.
- **Regression risks:** حجب مستخدمين خلف NAT؟ Telegram user IDs individual؛ اضبط limits من owner.
- **التحقق النهائي:** load test مع p95 وmemory snapshots.

### REM-012 — تقوية تعديل الأسعار

- **المشكلة:** BUG-06.
- **الملفات:** `price_management.py`، `admin_handler.py`، `admin_keyboards.py`.
- **التغيير:** strict fullmatch، TTL، confirmation old/new، إلغاء session عند navigation، وربط audit log بالtransaction.
- **الاعتماديات:** REM-005 وREM-010.
- **الاختبارات:** invalid strings/sign/comma/expiry/double submit/concurrent admins.
- **Acceptance:** لا تعديل إلا بقيمة مقصودة ومؤكدة، وكل تعديل logged atomically.
- **Regression risks:** admin workflow أبطأ بخطوة confirmation مقصودة.
- **التحقق النهائي:** admin E2E وDB audit assertions.

### REM-013 — إزالة الأزرار والوحدات الميتة

- **المشكلة:** BUG-07 وARC-01.
- **الملفات:** كل keyboards وhandlers و`start_handler.py` و`continue_handler.py` وlegacy sell modules.
- **التغيير:** حذف/أرشفة dead implementations والأزرار غير المدعومة، أو تنفيذها؛ إنشاء registry واحد للـ callbacks.
- **الاعتماديات:** REM-003 وREM-006.
- **الاختبارات:** static callback coverage + click-through لكل زر.
- **Acceptance:** لا زر بلا handler، ولا كود يشير إلى flow غير canonical.
- **Regression risks:** حذف وظيفة مستخدمة ضمنيًا؛ تحقق عبر dependency graph أولًا.
- **التحقق النهائي:** callback coverage 100% للمسارات المدعومة.

### REM-014 — logging وbackup/restore فعلي

- **المشكلة:** REL-03.
- **الملفات:** `utils/logger.py`، config، deployment scripts/runbook.
- **التغيير:** structured redacted logs مع rotation أو stdout policy؛ backups مشفرة ومجدولة؛ retention وrestore runbook؛ إزالة الادعاءات غير المنفذة.
- **الاعتماديات:** REM-010 وREM-009.
- **الاختبارات:** rotation، امتلاء القرص، corruption، restore drill.
- **Acceptance:** RPO/RTO موثق ومختبر، ولا PII في logs.
- **Regression risks:** استهلاك قرص/تكلفة backup؛ اضبط retention.
- **التحقق النهائي:** restore من نسخة إلى بيئة معزولة ومطابقة counts/checksums.

### REM-015 — migrations وسلامة DB

- **المشكلة:** DB-01 وجزء من REL-01.
- **الملفات:** `database/models.py`، `connection.py`، `admin_operations.py`، migrations.
- **التغيير:** schema_version/migrations، FK enforcement، UTC، busy_timeout/WAL policy، constraints وindexes، وإزالة table-name interpolation حيث يمكن.
- **الاعتماديات:** REM-002 وREM-009.
- **الاختبارات:** upgrade من schema القديم، rollback، FK orphans، concurrent reads/writes.
- **Acceptance:** schema deterministic ومهاجر دون فقدان، والأوقات UTC متسقة.
- **Regression risks:** migration errors؛ backup وdry-run إلزاميان.
- **التحقق النهائي:** migration test على نسخة synthetic وrestore rehearsal.

### REM-016 — CI/CD وdependencies وquality gates

- **المشكلة:** QA-01 وDEP-01 وDEP-02.
- **الملفات:** `.github/workflows/*`، requirements/lockfiles، branch protection، tests.
- **التغيير:** تثبيت target deps واختبارها؛ إزالة unused؛ تحديث أو أرشفة root deps؛ CI لـ compile/lint/tests/pip-audit/secret scan؛ required reviews/checks؛ release/versioning/SBOM.
- **الاعتماديات:** REM-003..015 لتصبح الاختبارات ذات معنى؛ قرار canonical app.
- **الاختبارات:** PR يكسر validator/route/price وCI يفشل؛ vulnerable dependency تُحجب.
- **Acceptance:** لا merge دون checks؛ reproducible build؛ pip-audit policy مطبقة.
- **Regression risks:** تحديثات legacy قد تكسر app_complete؛ افصل مساره أو أرشفه.
- **التحقق النهائي:** pipeline run ناجح وfailed-control run يثبت فعالية البوابات.

### REM-017 — تصحيح التوثيق وentrypoint

- **المشكلة:** DOC-01.
- **الملفات:** target README جديد، root README/docs، `.env.example`، architecture/runbook.
- **التغيير:** توثيق التثبيت والتشغيل والاختبار وDB/backup/privacy/pricing؛ أرشفة أو حذف تعليمات legacy المتضاربة.
- **الاعتماديات:** جميع القرارات المعمارية وREM-009.
- **الاختبارات:** clean-room setup بواسطة مطور لا يعرف المشروع.
- **Acceptance:** setup ناجح دون معرفة ضمنية أو أسرار في docs.
- **Regression risks:** منخفضة؛ يجب إبقاء docs متزامنة عبر CI link checks/review.
- **التحقق النهائي:** documentation walkthrough موقع من المالك.

## P3 — تحسينات الأداء والبنية بعد استقرار P0–P2

### REM-018 — تنظيف معماري تدريجي

- **المشكلة:** ARC-01 وMNT-01.
- **الملفات:** duplicate handlers/services/messages/imports.
- **التغيير:** إزالة side effects من imports، dependency injection خفيف للـ DB/clock، توحيد exceptions وtyping، وإصلاح safe-import `None` pattern.
- **الاعتماديات:** REM-013 وREM-016.
- **الاختبارات:** import side-effect tests وunit isolation وregression suite.
- **Acceptance:** لا import ينشئ DB/dirs؛ لا duplicate implementations؛ lint baseline ينخفض.
- **Regression risks:** refactor واسع؛ نفذ على دفعات صغيرة بعد green tests.
- **التحقق النهائي:** coverage وstatic analysis وbehavior parity.

### REM-019 — Performance وreliability مبنيان على قياس

- **المشكلة:** PERF-01 وREL-02.
- **الملفات:** DB access وdispatcher وstate stores.
- **التغيير:** بعد benchmark فقط: bounded executor/async DB، caching مع invalidation، graceful shutdown، وbackpressure.
- **الاعتماديات:** REM-011 وREM-014 وREM-015.
- **الاختبارات:** load/soak tests، event-loop lag، p95/p99، restart under load.
- **Acceptance:** تحسن مقاس دون كسر correctness وضمن SLOs يحددها المالك.
- **Regression risks:** races/locks جديدة؛ concurrency tests إلزامية.
- **التحقق النهائي:** مقارنة قبل/بعد بنفس الحمل ونفس البيانات.

## P4 — تحسينات اختيارية

### REM-020 — Observability وrelease maturity

- **المشكلة:** صعوبة التشخيص وغياب release discipline.
- **الملفات:** logging/metrics/error handler/release workflow.
- **التغيير:** metrics للطلبات والفشل، correlation IDs، global Telegram error handler، health/heartbeat، versioned releases وrollback/SBOM.
- **الاعتماديات:** REM-014 وREM-016.
- **الاختبارات:** failure injection وalert tests وrollback drill.
- **Acceptance:** كل order يمكن تتبعه دون PII، والتنبيه يسبق شكوى المستخدم.
- **Regression risks:** metric cardinality/تكلفة؛ اجعلها bounded.
- **التحقق النهائي:** game-day exercise واستعادة إصدار سابق في staging.

---

# Q. Required Test Matrix — قائمة الاختبارات المطلوبة

| المجال | الاختبارات الإلزامية | يثبت نجاحه |
|---|---|---|
| Routing | نص عادي، admin price، sell amount، completed user، unknown text | handler واحد صحيح لكل حالة |
| Registration | start -> platform -> WhatsApp -> payment -> details -> completed | لا swallowed/double writes وsuccess بعد commit |
| Sell orders | create/read/restart/duplicate/cancel/expire | persistence وidempotency وعدم فقدان |
| Pricing | كل platforms/types/boundaries/rounding/admin update/fallback | quote واحد متسق وصحيح |
| Callback security | forged price/platform/type، stale/replay/double-click | رفض أو idempotent handling دون state change |
| Admin auth | كل command/callback من admin وnon-admin | لا privileged action لغير admin |
| URL/HTML | exact hosts، userinfo، suffix، query، IDN، markup | لا malicious URL أو broken entities |
| Privacy | log capture، DB assertions، delete/anonymize/retention | لا PII زائدة ولا بقايا بعد الحذف |
| DB failures | timeout/lock/full disk/constraint/rollback | لا success كاذب ولا partial state |
| Migrations | old -> new، backup/restore، FK/UTC | schema وبيانات متسقة |
| Rate limiting | burst/sustained/idle eviction | bounded memory ورفض abuse |
| Telegram network | timeout/retry/restart/drop updates | recovery دون duplication/loss غير موثق |
| Dependencies | pip-audit/SBOM/reproducible clean build | لا known vulns غير مقبولة وversions ثابتة |
| Mutation checks | إزالة handler/كسر validator/تغيير سعر عمدًا | tests تفشل عند وجود الخلل |

**مهم:** يجب إثبات أن الاختبارات تفشل عند إعادة إدخال BUG-01/02/03/04، لا الاكتفاء بتغطيتها شكلًا.

---

# R. Owner Decisions — قرارات مطلوبة من المالك

1. **الأسرار:** ما البوتات التي تخصك فعلًا بين القيم التسع token-shaped؟ ومن سينفذ rotation ومتى؟
2. **البيانات:** هل سجل `fc26_bot.db` لمستخدم حقيقي؟ هل يلزم إخطار أو حذف أو الاحتفاظ بنسخة مشفرة مقيدة؟
3. **التطبيق canonical:** هل المعتمد هو `T/main.py`، أم `app_complete.py`، أم أحد الفروع؟ وما fate ملفات legacy؟
4. **التسعير:** ما وحدة الإدخال الصحيحة، والحدود المسموحة، وعلاقة instant/normal، وسياسة rounding؟ هل الكمية 50 أم 50,000؟
5. **الطلبات:** ما حالات order المطلوبة، ومن يستلم الإشعار، وما SLA، وكيف تُعالج failure/retry/cancel؟
6. **بيانات الدفع:** هل يلزم full Telda card number فعلًا؟ ما masking/encryption/retention المطلوب؟
7. **الاستضافة:** ما OS وPython وCWD وطريقة التشغيل؟ وهل Windows مستهدف فعلًا؟
8. **الخصوصية:** ما retention للـ logs/orders/error logs بعد حذف الحساب؟
9. **الإدارة:** هل admin واحد كافٍ؟ وما سياسة تغيير admin ID والصلاحيات؟
10. **الإصدارات:** ما SLO/RPO/RTO المطلوب، وهل يلزم rollback وstaging قبل الإنتاج؟

---

# S. Audit Scope, Coverage & Limitations — النطاق والقيود

## ما فُحص

- 42/42 Python source files في النطاق، بإجمالي 6,590 سطرًا.
- جميع الوحدات المذكورة في الجرد، وrequirements وDB schemas وعدّادات البيانات.
- Git history والـ token-shaped blobs والفروع وPRs وIssues وActions وReleases/Tags وbranch protection الظاهرة عبر API.
- root README/requirements/docs الصلة، و`app_complete.py` على مستوى syntax/secret/manifest وليس كل سطر وظيفي.
- syntax/import/build، handler routing، validators/pricing/callbacks/session/delete behavior ببيانات synthetic.
- Ruff وBandit وpip-audit وpytest collection.

## ما لم يُفحص أو لم يُثبت

- لم يتم تشغيل البوت بشبكة Telegram، ولم تُستخدم أي tokens حقيقية، ولم تُرسل رسائل أو طلبات لأي طرف.
- لم يتم اختبار Windows أو Python 3.10؛ بيئة الفحص Python 3.13.18 على Linux.
- لم يتم benchmark إنتاجي أو load test واسع أو اختبار اختراق خارجي.
- لم تُفحص صلاحيات GitHub الخاصة/rulesets غير الظاهرة public، أو secret scanning alerts، أو deployment الفعلي.
- لم يتم فك كل PYC ومقارنته سطرًا بسطر؛ ثبت فقط اختلاف token-shaped value بين source وconfig PYC.
- لم يُثبت أن كل string token-shaped صالح أو أن بيانات DB حقيقية.
- لم يُنفذ فحص line-by-line لكل 3,786 سطر في `app_complete.py` legacy؛ أي قرار إبقائه في الإنتاج يتطلب تدقيقًا مستقلًا له.
- اختبار concurrency المصغر للإحصاءات لم يُظهر عيبًا؛ لذلك لم يُصنف كbug مؤكد.

## تأكيد READ-ONLY

لم يتم تعديل ملفات المستودع أو commit/push/PR أو تغيير إعدادات GitHub. بيئة الاختبار والملفات المؤقتة أُنشئت خارج المستودع. يجب أن يظل `git status` نظيفًا بعد هذا التدقيق.

**نهاية التقرير. أتوقف هنا ولا أنتقل إلى أي إصلاح قبل كلمة GO الصريحة.**































تم استلام الرابط الصحيح، والنطاق هو المجلد `FC26_sale_coins_Bot` داخل الفرع `main`. سأتحقق من المستودع والـHEAD أولًا ثم أستنسخه للقراءة فقط.

الفحص الأولي выявил عدة مؤشرات حرجة تحتاج تحققًا مباشرًا: توكن بوت مضمّن في المصدر، مسار تسجيل قد يمنع إدخال بيانات المستخدمين، عدم اتساق جوهري في التسعير، وقواعد بيانات مضمّنة في Git. سأتحقق الآن منها بسيناريوهات معزولة وقراءات aggregate لا تكشف بيانات شخصية.

اكتمل الفحص السلوكي المعزول. تأكدت عمليًا أربعة أعطال جوهرية: ابتلاع handler البيع لرسائل التسجيل، إعلان حفظ طلب بيع دون أي عملية حفظ، قبول روابط InstaPay بنطاقات مضللة، وتعارض صيغ وأسعار الكميات. سأنتقل الآن إلى كتابة التقرير وسجل الأدلة وخطة المعالجة، دون تعديل المستودع.

اكتمل التدقيق ضمن النطاق المتفق عليه، وحُفظ التقرير الكامل في:

**`FC26_Full_Audit_Report.md`**

### النتيجة الجوهرية

الحكم: **غير جاهز للتشغيل الإنتاجي — NOT PRODUCTION READY**. تم توثيق **26 بندًا** مصنفًا حسب الخطورة وحالة التحقق، أهمها أربعة نتائج حرجة:

1. **كسر مسار التسجيل:** محاكاة `python-telegram-bot` أثبتت أن رسائل WhatsApp وتفاصيل الدفع تُوجَّه إلى `SellCoinsHandler` بدل معالج التسجيل بسبب ترتيب catch-all handlers.
2. **فقدان طلبات البيع:** ظهور رسالة «تم حفظ طلبك في النظام» مع بقاء `pending_sales = 0` ومسح الجلسة؛ لا توجد عملية حفظ فعلية في هذا المسار.
3. **أسرار مكشوفة:** وجود سلاسل بصيغة توكنات بوت في المصدر وPYC والجذر والتاريخ. لم تُختبر صلاحيتها ولم تُعرض قيمها.
4. **قواعد بيانات متتبعة في مستودع عام:** قاعدة المستخدمين تحتوي سجلًا populated مكررًا في `registration_log`؛ لم تُعرض البيانات، ولم يُثبت كونها حقيقية أم تجريبية.

كما تأكدت عمليًا:

- تناقض وحدات الكوينز والتسعير؛ ظهور `50 K` بسعر صفر و`1٬000 M` لكمية `1000`.
- قبول نطاقات InstaPay مضللة تعتمد على userinfo أو subdomain أو query string.
- الثقة بسعر قادم من `callback_data`، وحدوث `KeyError` عند callbacks قديمة.
- إرسال رسائل نجاح دون فحص نتيجة كتابة قاعدة البيانات.
- اختلاف قاعدة البيانات المستخدمة بحسب مجلد التشغيل.
- غياب الاختبارات وCI، ووجود 131 سجل ثغرات في **اعتماديات الجذر legacy**، وليس في اعتماديات النطاق المستهدف.

### ما تم تشغيله فعلًا

- فحص 42/42 ملف Python في النطاق: **6,590 سطرًا**، ونجاح syntax compile.
- بناء التطبيق محليًا بـ Python 3.13.18 وPTB 22.8 باستخدام توكن وهمي، دون polling أو اتصال بـTelegram.
- سيناريوهات معزولة للـrouting والتسجيل والبيع والتسعير والـcallbacks والحذف.
- قراءة aggregate/read-only لقواعد البيانات دون كشف القيم.
- Ruff: ‏267 ملاحظة؛ Bandit: ‏4 ملاحظات؛ pip-audit؛ وpytest انتهى بـ **no tests ran / exit 5**، أي غياب الاختبارات وليس نجاحها.

التقرير يتضمن الأقسام A–N، سجل الأدلة التفصيلي، خطة **P0–P4 من 20 مهمة** بمعايير قبول واختبارات ومخاطر regression، ومصفوفة الاختبارات المطلوبة، وقرارات المالك، وحدود التغطية وعدم اليقين.

لم يُعدَّل المستودع؛ بقي HEAD عند:

`b39863319824b9ff990f5d483c2eaf2d47bacf02`

و`git status` نظيف، بلا commit أو push أو تغيير إعدادات. **توقفت هنا ولن أبدأ أي إصلاح قبل كلمة `GO` الصريحة.**

