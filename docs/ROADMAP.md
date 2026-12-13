# خطة تطوير جسم Brutus

## المبدأ

كل مرحلة تنتج artifact مستقلاً، وتحتفظ بالنسخة السابقة، وتنتظر مراجعة خارجية قبل الانتقال. لا تُستخدم مرحلة لاحقة لتعويض فشل مرحلة سابقة.

![مخطط الخطة](assets/bn1-roadmap.png)

## BN0 — جرد الشبكات

**الهدف:** معرفة كل مسارات egress وinbound في الجسم دون تعديل الكود.

**الناتج:** `bn0-network-inventory-r1.md`.

**قرار المرحلة:** مكتملة. حددت التقرير مسارات LLM والبحث والجلب والمتصفح وMCP وDaytona وDocker وComputerUse وbootstrap وA2A.

## BN1 — Network Egress Gateway

**الهدف:** إنشاء policy/gateway قابلة للاختبار، وربط WebContentFetcher فقط.

**الناتج:** archive BN1، التقارير، manifest، checksum، وPrompts التنفيذ.

**ما يجب إثباته:** القرار قبل socket، منع الوجهات الخاصة، إعادة تقييم redirects، budgets، audit آمن، وعدم وجود fallback مباشر.

**الحالة:** مرشح محفوظ. سلامة الحزمة والmanifest مثبتة. القبول النهائي مشروط بفجوة audit وهوية مصدر B1.

## BN1 narrow verification fix

**الهدف:** تسجيل حالات DNS/transport/redirect failure التي قد تخرج دون audit event واضح.

**النطاق:** `network_gateway.py` واختباراته وتقارير BN1 فقط.

**ممنوع:** تعديل BrowserUse أو MCP أو Daytona أو Docker أو العقل.

**بوابة القبول:** اختبارات deterministic تثبت event آمن لكل failure، مع بقاء fail-closed.

## BN2 — توسعة لاحقة

BN2 ليست جزءاً من هذا المستودع. لا تبدأ إلا بعد:

1. حسم هوية مصدر B1.
2. قبول BN1 خارجياً.
3. إغلاق فجوة audit.
4. تحديد profile شبكة Daytona قبل أي تكامل.
5. إعداد Prompt مستقل ومراجعة نطاقه.

قد تشمل BN2 لاحقاً مسار MCP أو BrowserUse أو Daytona، لكن لا يجوز افتراض ذلك مسبقاً.

## ما يبقى منفصلاً دائماً في هذه الخطة

Hermes وBrutus Mind لا يدخلان في مراحل الجسم الحالية. الدمج المستقبلي قرار مستقل لا تنفذه هذه الخطة.
