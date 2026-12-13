# معمارية الجسم في BN1

## حدود هذه الوثيقة

تصف هذه الوثيقة ما أضيف في BN1 وما بقي خارج الحوكمة. لا تصف دمج العقل ولا تقدم وعداً بأن كل اتصالات الجسم أصبحت محكومة.

## طبقات التنفيذ

### طبقة استدعاء الأداة

توجد في الجسم طبقات تنفيذ مثل ExecutionGateway وArgument Policy وApproval Workflow. هذه الطبقات تقرر هل يجوز تشغيل أداة أو تمرير arguments.

### طبقة النقل الشبكي

Network Egress Gateway هي طبقة مختلفة. تبدأ بعد أن يطلب مسار فعلي فتح اتصال HTTP. في BN1، المسار المتكامل هو WebContentFetcher فقط.

ترتيب المسار هو:

```text
URL input
  → canonical destination
  → destination policy
  → injected resolver
  → address policy for every resolved address
  → pre-connect audit
  → pinned-address transport
  → manual redirect resolution and re-policy
  → response byte/content-type budget
  → outcome audit
```

## نماذج البيانات

`NetworkDestination` تمثل الوجهة ولا تمنح الإذن. `NetworkPolicy` هي التي تعيد `ALLOW` أو `DENY`. تحمل `NetworkIdentity` هوية task/run/correlation عندما تكون متوفرة.

لا تحتوي النماذج الآمنة على credentials أو query secrets. لا يحتوي Network Audit على body أو Authorization أو Cookie.

## سياسة الوجهة

تسمح BN1 بمسار content fetch عبر HTTP/HTTPS والمنافذ المعرفة في الإعدادات. ترفض:

- localhost وloopback.
- RFC1918 وprivate ranges.
- link-local وmetadata endpoints.
- multicast وreserved وunspecified وnon-global addresses.
- credentials داخل URL.
- schemes والمنافذ والmethods غير المسموحة.
- redirects التي تفشل في أي فحص.

`hostname_allowlist=None` يعني عدم إضافة قيد اسم، مع بقاء فحوص العنوان والمنفذ والبروتوكول إلزامية. القائمة الفارغة تعني DENY ALL، وليست allow-all.

## تثبيت العنوان وTLS

يفحص resolver كل العناوين قبل الاتصال. يعطي Gateway للـtransport عنواناً مفحوصاً للاتصال، ويحمل hostname الأصلي فقط لـSNI وcertificate verification وHost header. لا يثبت ذلك أمان resolver نفسه ضد كل تهديد ممكن، لذلك تبقى هذه الحدود موثقة.

## حدود المعرفة

المسارات التالية ليست جزءاً من BN1: BrowserUse، Crawl4AI، MCP، Daytona، LLM transports، bootstrap downloads، وA2A inbound. انظر `BN1_DEFERRED_NETWORK_PATHS.md` داخل الأرشيف والتقرير المرفق.
