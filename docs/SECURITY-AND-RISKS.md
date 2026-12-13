# الأمن والمخاطر في BN1

## تصنيف الحالة

- **Closed:** عولجت في نطاق BN1 واختُبرت في الاختبارات المطلوبة.
- **Open:** ما زالت موجودة وتحتاج إصلاحاً أو قراراً.
- **Deferred:** خارج نطاق BN1 ومذكورة للتكامل اللاحق.
- **Blocked:** لم يمكن اختبارها بسبب البيئة.
- **Needs human decision:** لا يجوز للوكيل حسمها بالافتراض.

## سجل المخاطر

| ID | المسار | الخطر | الحالة | الإجراء التالي |
|---|---|---|---|---|
| BN0-H1 | كل connectors | لا توجد طبقة egress موحدة | Open/Partial | توسيع تدريجي بعد BN1 |
| BN0-H2 | Daytona | sandbox egress ليس fail-closed افتراضياً | Deferred | قرار profile Daytona مستقل |
| BN0-H3 | BrowserUse/fetch | SSRF عبر الوجهة أو redirect | Partial | fetch محكوم؛ BrowserUse مؤجل |
| BN0-M1 | MCP | transport وallowlist غير موحدين | Deferred | مرحلة MCP مستقلة |
| BN0-M2 | ComputerUse | HTTP timeout غير موحد | Deferred | تكامل مستقل |
| BN0-M3 | audit | بعض network failures قد لا تسجل event | Open | تنفيذ Prompt الإصلاح المحدود |
| BN0-M4 | task runtime | budgets وcancellation غير موحدة بين connectors | Deferred | تصميم لاحق مرتبط بالـruntime |
| BN0-L1 | bootstrap/A2A | مسارات خارج نموذج egress | Deferred | threat model مستقل |
| SRC-01 | مصدر B1 | لا يوجد سجل صريح يربط اسم B1 r2 بـ`b1-repair-r1` | Needs human decision | حسم هوية المصدر |
| ENV-01 | Docker tests | غياب daemon يمنع اختبارات containment | Blocked | تشغيلها في بيئة Docker |
| ENV-02 | TLS/DNS الحي | لم تستخدم خدمات خارجية وفق القيود | Not run | اختبار منفصل ومصرح به |

## الضوابط التي لا يجوز كسرها

- لا تغيّر Docker secure containment من `network_mode="none"`.
- لا تستخدم scheme أو regex وحدهما كحماية SSRF.
- لا تجعل proxy أو allowlist fallback لتجاوز policy.
- لا تسجل body أو credentials أو Authorization أو Cookie.
- لا تعتبر ExecutionGateway عزلاً شبكياً كاملاً.
- لا تبدأ BN2 بسبب وجود خطر مؤجل في BN1.

## ملاحظة التدقيق

الإصلاح التالي المقترح ضيق: إضافة audit events لحالات resolution وtransport وredirect failure. لا يهدف إلى توسيع حوكمة الشبكة إلى مسارات أخرى.
