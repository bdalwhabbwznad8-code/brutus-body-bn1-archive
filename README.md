# Brutus Body — BN1 Network Foundation

مستودع خاص لحفظ وتوثيق تطوير جسم Brutus المبني على OpenManus. يركّز هذا الإصدار على أساس حوكمة الخروج الشبكي قبل أي توسع لاحق.

> **الحالة الحالية:** BN1 مرشحة للحفظ والمراجعة. الأرشيف سليم، لكن القبول النهائي مشروط بحسم هوية مصدر B1 وإغلاق فجوة audit محدودة موثقة في [تقرير المراجعة المستقلة](review-and-prompts/BN1-independent-review-r1.md).

## ما هو المشروع؟

الجسم هو طبقة التنفيذ والأدوات والاحتواء الشبكي لنظام Brutus. لا يحتوي هذا المستودع على Hermes أو Brutus Mind، ولا يضيف ذاكرة أو شخصية أو أهدافاً ذاتية أو self-modification أو sub-agents.

الهدف الحالي ليس إنشاء نظام مستقل جديد. الهدف هو جعل مسارات التنفيذ قابلة للفحص والتدقيق قبل أي دمج مستقبلي يقرره صاحب المشروع خارج هذا المستودع.

## ما الذي أُنجز في BN1؟

أضيفت طبقة Network Egress Gateway لمسار واحد فقط: جلب محتوى نتائج البحث عبر `WebContentFetcher`.

تتكون الطبقة من:

- `network_models.py`: نماذج typed للوجهة والطلب والميزانية والهوية وحدث التدقيق.
- `network_policy.py`: قرار صريح `ALLOW` أو `DENY` مع منع الوجهات المحلية والخاصة وmetadata والمنافذ غير المسموحة.
- `network_gateway.py`: policy قبل transport، resolver قابل للحقن، إعادة تقييم redirects، timeouts، حد bytes، وتدقيق آمن.
- تحديث `WebContentFetcher`: لا يستدعي `requests.get` مباشرة.

يميز التصميم بين حوكمة استدعاء الأداة وحوكمة الاتصال الشبكي داخل الأداة. مرور استدعاء الأداة عبر ExecutionGateway لا يعني أن كل socket داخلي أصبح محكوماً.

![مخطط طبقات BN1](docs/assets/bn1-network-architecture.png)

## ما لم يدخل في BN1

هذه المسارات موثقة كمؤجلة ولم تُدمج في الـGateway الحالي:

- BrowserUse وChromium وCDP.
- Crawl4AI.
- MCP SSE وstdio.
- Daytona control plane وsandbox egress.
- LLM provider transport.
- first-run downloads وtiktoken.
- A2A inbound exposure.
- Docker secure containment، الذي بقي على `network_mode="none"`.
- Hermes أو Brutus Mind.

## خطة العمل

الخطة تعتمد على مراحل صغيرة مع بوابات قبول. لا تبدأ مرحلة جديدة قبل مراجعة المرحلة السابقة.

![خريطة مراحل العمل](docs/assets/bn1-roadmap.png)

- **BN0 — Inventory:** جرد مسارات الشبكة وتحليلها دون تعديل.
- **BN1 — Egress Gateway:** نماذج السياسة والبوابة وربط WebContentFetcher فقط.
- **BN1 verification:** مراجعة checksum وmanifest والاختبارات والتقارير.
- **BN1 narrow fix:** إغلاق فجوة audit المحدودة فقط إذا تقرر تنفيذها.
- **BN2 لاحقاً:** لا تبدأ قبل القبول الخارجي ولا تشمل هذه الحزمة تنفيذها.

## الحالة والاختبارات

| المجال | الحالة الحالية |
|---|---|
| سلامة ZIP وchecksum | PASS، وتم التحقق من التطابق |
| manifest داخل الأرشيف | PASS، 321 ملفاً متسقاً |
| اختبارات BN1 حسب تقرير الوكيل | 89 passed |
| regression حسب تقرير الوكيل | 407 passed بعد إعادة ترتيب packaging |
| Docker-dependent tests | BLOCKED عند غياب Docker daemon |
| TLS/DNS الحي والخدمات الخارجية | NOT RUN |
| هوية B1 بالنسبة إلى تسمية B1 r2 | NEEDS HUMAN DECISION |
| network audit لبعض failures | يحتاج إصلاحاً محدوداً |
| BN2 ودمج العقل | NOT STARTED |

الأرقام أعلاه تميز بين نتائج تقرير الوكيل وبين التحقق المستقل. لم تكن بيئة المراجعة المستقلة تحتوي على pytest، لذلك لم تُعاد الاختبارات من تلك البيئة.

## الأرشيفات

الأرشيفات الكبيرة محفوظة كـRelease Assets لأن GitHub يرفض عادةً الملفات الأكبر من 100 MB داخل Git العادي:

- [BN1 archive release](https://github.com/bdalwhabbwznad8-code/brutus-body-bn1-archive/releases/tag/BN1-archive-2026-12-13)
- `openmanus-phase-bn1-egress-network-gateway-r1.zip`
- `openmanus-phase-bn1-egress-network-gateway-r1.zip.sha256`
- `BN1-storage-2026-12-13.zip`
- `BN1-storage-2026-12-13.zip.sha256`

## خريطة المستودع

- `current-delivery/`: تقرير التحقق وchecksum للأرشيف الحالي.
- `review-and-prompts/`: المراجعة المستقلة وPrompts التنفيذ والإصلاح.
- `reference/`: تقرير BN0 والمسودة السابقة.
- `docs/`: شرح المعمارية والخطة والمخاطر والحالة والرسومات.

## قرار الاستئناف

تخزين هذا المستودع لا يعني إيقاف المشروع. يعني حفظ نقطة عمل قابلة للعودة. عند الاستئناف، ابدأ من [Prompt إصلاح فجوة audit](review-and-prompts/BN1-audit-gap-final-fix-prompt.md)، ثم أعد مراجعة ZIP والتقارير قبل التفكير في BN2.
