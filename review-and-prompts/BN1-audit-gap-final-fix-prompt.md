# BN1 — Final Narrow Audit-Gap Fix Only

أنت تعمل على مشروع OpenManus، جسم نظام Brutus. هذه ليست BN2 وليست إعادة بناء لـBN1.

## الهدف الوحيد

إغلاق فجوة network audit التي ظهرت في مراجعة BN1: بعض حالات الفشل الشبكي قد تخرج دون حدث audit واضح، خصوصاً:

- `NetworkResolutionFailed` للوجهة الأصلية.
- `NetworkTimeout` و`NetworkTransportFailed` من transport.
- redirect غير صالح.
- فشل resolver للوجهة الجديدة بعد redirect.

## النطاق المسموح

عدّل فقط ما يلزم في:

- `app/execution/network_gateway.py`
- `app/execution/audit.py` إذا كان ضرورياً مباشرة.
- `tests/test_network_gateway.py`
- تقارير BN1 ذات الصلة.

لا تعدّل BrowserUse أو MCP أو Daytona أو LLM أو A2A أو Docker containment أو العقل.
لا تغيّر `network_mode="none"`.
لا تضف ذاكرة أو شخصية أو أهدافاً أو self-modification أو sub-agents.
لا تضف قدرات شبكة جديدة ولا تغير allow/deny policy إلا إذا كان ذلك ضرورياً لتسجيل الفشل فقط.

## السلوك المطلوب

1. عند فشل resolution، سجّل حدثاً آمناً يتضمن policy id وidentity وerror type وhost المصنف أو host hash، دون credentials أو query secrets أو body.
2. عند timeout أو transport failure، سجّل حدث فشل قبل إعادة رفع typed exception.
3. عند redirect غير صالح أو فشل resolver للredirect، سجّل حدث رفض مع redirect count والوجهة الآمنة المتاحة، ثم ارفض.
4. إذا فشل audit نفسه، ابقَ fail-closed ولا تسمح بأي اتصال أو fallback.
5. لا تسجل URL كاملاً إذا احتوى query أو أسراراً.
6. حافظ على واجهة WebContentFetcher الحالية وعلى الفرق بين network denied وHTTP failure وparse failure.

## الاختبارات الإلزامية

أضف اختبارات deterministic تستخدم fake resolver وfake transport تثبت:

- فشل DNS ينتج typed error وaudit event.
- timeout ينتج typed error وaudit event.
- transport failure ينتج typed error وaudit event.
- redirect غير صالح ينتج deny/failure event.
- فشل resolver بعد redirect ينتج event ولا يفتح transport للوجهة التالية.
- لا يحتوي أي event على body أو Authorization أو Cookie أو API key أو query secret.
- فشل audit يمنع الاتصال ويبقى fail-closed.

لا تستخدم الإنترنت أو Docker أو Daytona أو Browser خارجي.

## التحقق والتسليم

قبل التعديل:

- ثبّت نسخة المصدر واحسب SHA-256.
- اعمل في نسخة منفصلة.
- لا تعدّل الأرشيف الأصلي.

بعد التعديل:

- شغّل اختبارات BN1 الجديدة واختبارات regression المتاحة فعلياً.
- سجّل الاختبارات غير القابلة للتشغيل كـ`BLOCKED` أو `NOT RUN`، ولا تدّعِ نجاحها.
- حدّث التقارير وmanifest.
- أنشئ ZIP خارج مجلد المصدر وchecksum خارجية.
- افحص `unzip -t`.
- اذكر added/modified/removed بدقة.

إذا تطلب الإصلاح تعديل ملف خارج النطاق، توقّف وسجّل `NEEDS HUMAN DECISION` بدلاً من التوسع.
إذا نفدت الموارد قبل إكمال الإصلاح، احفظ النسخة الجزئية مع تقرير واضح؛ لا تحذف النسخة الحالية ولا تدّعِ القبول النهائي.

لا تبدأ BN2 بعد التسليم.
