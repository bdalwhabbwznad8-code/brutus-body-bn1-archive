# مسودة Prompt — Phase BN1
# Egress Policy and Network Gateway

أنت تعمل على مشروع OpenManus، وهو جسم نظام Brutus.

هذه المرحلة هي **BN1 فقط** بعد اكتمال جرد BN0. الهدف هو إنشاء أساس شبكي محكوم وقابل للاختبار، دون دمج العقل ودون إضافة استقلالية أو ذاكرة أو أهداف.

## مصدر العمل

اعمل على نسخة منفصلة من آخر نسخة مقبولة من الجسم. لا تعدّل الأرشيف الأصلي.

إذا كانت نسخة B1 r2 التصحيحية لم تُقبل بعد، فلا تعتبر BN1 بديلاً عنها ولا تدّعِ أن BN1 تصلح عيوب B1. يجب الاحتفاظ بسجل واضح لنسخة الأساس المستخدمة.

قبل أي تعديل:

1. احسب SHA-256 للنسخة المصدر.
2. نفذ `unzip -t` أو تحققاً مكافئاً.
3. استخرج نسخة عمل منفصلة.
4. احفظ نسخة pristine لا تُعدّل للمقارنة.
5. وثّق عدد الملفات.
6. لا تلمس الأرشيف الأصلي.

## الهدف المحدد

إنشاء طبقة أولية باسم **Network Egress Gateway** تكون مسؤولة عن:

- تمثيل الوجهة الشبكية بوضوح.
- تطبيق قرار allow/deny قبل فتح اتصال HTTP مباشر.
- منع الوجهات المحلية والخاصة والخطيرة افتراضياً.
- فرض مهلات وحجم استجابة وحد redirects.
- تسجيل metadata آمنة للاتصال دون الأسرار أو body.
- حمل هوية المهمة عندما تكون متوفرة: `task_id`, `run_id`, `correlation_id`.
- إبقاء default deny للمسارات غير المعروفة.
- دمج أول مسار فعلي فقط: جلب محتوى نتائج البحث عبر `requests`.

هذه ليست مرحلة دمج كامل لكل الشبكات. هي تأسيس قابل للتدقيق قبل توسيعها إلى BrowserUse وMCP وDaytona.

## قواعد غير قابلة للتفاوض

1. لا تدمج Hermes أو Brutus Mind.
2. لا تضف ذاكرة أو شخصية أو أهدافاً أو agents أو self-modification.
3. لا تضف شراء أو مراسلات أو معاملات أو صلاحيات مالية.
4. لا تفتح network في Docker secure containment.
5. لا تغيّر `network_mode="none"` للسياسة الآمنة.
6. لا تجعل proxy أو allowlist طريقاً لتجاوز policy.
7. لا تعتمد على denylist نصية وحدها كحماية SSRF.
8. لا تعتبر `http://` أو `https://` دليلاً كافياً على أمان الوجهة.
9. لا تسجل API keys أو passwords أو cookies أو Authorization headers أو request body أو response body في audit.
10. لا تتصل بخدمة خارجية أثناء الاختبارات؛ استخدم fake transport أو local test server معزولاً.
11. لا تدّعِ اختبار DNS أو provider أو Daytona فعلياً إذا لم يُشغّل فعلاً.
12. لا تعدّل اختبارات قديمة لإخفاء فشل.
13. لا تحذف أي أداة أو قدرة أو تقرير.
14. لا تُصلح BrowserUse أو MCP أو Daytona بالكامل في BN1؛ سجّلها كـdeferred للتكامل اللاحق.
15. لا تغيّر سلوك الأدوات غير المستهدفة.
16. لا تدّعِ أن كل اتصالات الجسم أصبحت محكومة بعد BN1؛ التكامل في هذه المرحلة جزئي ومعلن.

---

# الملفات المستهدفة للتعديل

## A. ملفات جديدة — إلزامية

### 1. `app/execution/network_models.py`

أنشئ نماذج typed مستقلة، مثل:

```text
NetworkProtocol
NetworkPurpose
NetworkDecision
NetworkIdentity
NetworkDestination
NetworkBudget
NetworkRequest
NetworkResponseMetadata
NetworkAuditEvent
```

المتطلبات:

- `scheme`, `hostname`, `port` و`path` منفصلة عن body.
- لا تخزن credentials أو query secrets في النموذج الآمن.
- identity اختيارية للتوافق مع المسارات الحالية، لكنها مطلوبة عندما يكون الاتصال تابعاً لـTaskContext.
- لا تجعل `NetworkDestination` تمنح الإذن؛ هي تمثيل فقط.
- لا تستخدم `Any` لتجاوز التحقق في الحقول الحساسة.
- اجعل النماذج قابلة للتحويل إلى audit-safe dictionaries.

### 2. `app/execution/network_policy.py`

أنشئ محرك سياسة مركزي بقرار صريح:

```text
ALLOW
DENY
```

لا تضف `ALLOW_WITH_WARNING` أو fallback يسمح بالاتصال.

يجب أن يفحص:

- البروتوكول المسموح: في BN1 HTTP/HTTPS فقط لمسار fetch.
- hostname صالحاً وغير فارغ.
- المنفذ الافتراضي والمنافذ المسموح بها.
- loopback وlocalhost.
- RFC1918/private IPv4.
- link-local IPv4/IPv6.
- unspecified/reserved/multicast/broadcast.
- IPv6 loopback وunique-local/link-local.
- metadata endpoints المعروفة، مع منع عناوين link-local عموماً.
- IP literals وتنسيقات IPv4 غير القياسية التي قد تتجاوز parser سطحياً.
- username/password داخل URL؛ ارفضها في BN1 ولا ترسلها.
- scheme smuggling أو control characters أو whitespace.
- redirects: لا تسمح بتجاوز السياسة؛ كل redirect يحتاج إعادة تقييم.

مهم:

- لا تعتمد على `startswith` أو regex وحدها لفحص IP.
- استخدم `urllib.parse` و`ipaddress` بعد تطبيع مضبوط.
- لا تحل DNS وتثق بالاسم فقط؛ يجب تحديد سياسة تمنع إعادة التقييم غير الآمن عند resolution.
- إذا تعذر التحقق من الوجهة، ارفض fail-closed.
- لا تنفذ DNS أو اتصالاً أثناء دالة policy نفسها في اختبارات unit؛ افصل resolver قابل للحقن.

### 3. `app/execution/network_gateway.py`

أنشئ gateway رفيعاً وقابلاً للحقن، وليس خدمة daemon جديدة.

العقد الأدنى:

```text
request()
get()
post()
```

أو واجهة مكافئة واضحة.

يجب أن:

1. ينشئ destination canonical قبل الاتصال.
2. يستدعي policy قبل transport.
3. يرفض دون فتح socket عند DENY.
4. يطبق:
   - connect timeout؛
   - read timeout؛
   - total timeout؛
   - maximum response bytes؛
   - maximum redirects؛
   - response content-type policy لمسار content fetch.
5. يعيد metadata محدودة، لا body في audit.
6. يعيد exceptions typed ومفهومة.
7. يستخدم transport قابل للحقن في الاختبارات.
8. لا يملك fallback مباشر إلى `requests.get` عند فشل gateway.
9. لا يقرأ proxy credentials من arguments أو يسجلها.
10. يسجل decision وسبب الرفض والمدة والحجم دون body أو headers الحساسة.

لا تستخدم retry غير محدود. إذا أضيف retry لاحقاً، يجب أن يكون budget-bound ومذكوراً في policy.

---

## B. ملفات موجودة — تعديلات إلزامية ومحدودة

### 4. `app/config.py`

أضف نموذج إعدادات منفصلاً، مثلاً:

```text
NetworkSettings
```

ويشمل حدوداً آمنة ومحدودة:

- `enabled` أو وضع policy، على أن يكون غير معروف = deny.
- connect/read/total timeouts.
- maximum response bytes.
- maximum redirects.
- allowed schemes.
- allowed ports.
- optional explicit hostname allowlist لمسار fetch.
- log/audit size limits.

القواعد:

- لا تجعل `network_enabled=True` وحدها تفتح Docker network.
- لا تستخدم allowlist فارغة بمعنى allow-all في طبقة BN1؛ يجب تعريف المعنى صراحة.
- لا تضع secrets جديدة في defaults.
- لا تسجل API key أو password أثناء تحميل الإعدادات.
- إذا كان config غير صالح، ارفض الاتصال بدلاً من fallback permissive.

اربط النموذج بمسار تحميل config الحالي بأقل تغيير ممكن.

### 5. `app/tool/web_search.py`

هذا هو **التكامل الفعلي الوحيد الإلزامي** في BN1.

عدّل `WebContentFetcher.fetch_content()` لكي يستخدم `NetworkGateway` بدلاً من:

```python
requests.get(url, headers=headers, timeout=timeout)
```

المطلوب:

- policy decision قبل الاتصال.
- timeout gateway لا timeout منفصل غير منسق.
- حد bytes قبل تحميل body كاملاً إن كان transport يسمح.
- إعادة تقييم كل redirect قبل المتابعة.
- رفض content types غير المناسبة حسب policy.
- إبقاء حد المحتوى النصي الحالي أو جعله جزءاً من budget، دون تضخيمه.
- احتفاظ صريح بفرق `network denied` و`HTTP failure` و`parse failure`.
- لا تسجل محتوى الصفحة كاملاً في log أو audit.
- لا تغير واجهة `SearchResponse` أكثر مما يلزم.

لا تعدّل search engines الأربعة نفسها في BN1 إلا إذا كان ذلك ضرورياً لتمرير transport قابل للحقن. إذا بقيت استدعاءات engines المباشرة خارج gateway، اذكرها صراحة في deferred report ولا تدّعِ أن WebSearch بالكامل صار محكوماً.

### 6. `app/execution/capabilities.py`

عدّل فقط إذا لزم تعريف capability واضح لـNetwork Gateway، مثلاً:

```text
network.gateway.http_fetch
```

افصل بين:

- `uses_network=True` كتوصيف لقدرة؛
- `governed=True` فقط إذا كان الاتصال نفسه يمر فعلاً عبر gateway.

لا تغيّر profiles الخاصة بـDocker أوDaytona لتدّعي أنها أصبحت محكومة. لا تحذف markers الحالية.

### 7. `app/execution/audit.py`

أضف حقول network audit الآمنة فقط إذا لم يوجد module audit مستقل أنسب:

```text
network_decision
network_policy_id
network_protocol
network_host_hash أو host المصنف
network_port
network_duration_ms
network_response_bytes
network_redirect_count
network_error_type
```

القواعد:

- لا تسجل URL كاملاً إذا احتوى query أو credentials.
- لا تسجل Authorization أو Cookie أو body.
- استخدم canonical host أو hash ثابتاً عند الحاجة.
- لا تجعل audit failure يسمح بالاتصال؛ إذا كان تسجيل الحدث جزءاً من safety decision وفشل، اختر fail-closed وسجّل السبب المحلي بأمان.
- لا تخلط NetworkAuditEvent مع arguments_summary.

إذا قررت إنشاء `app/execution/network_audit.py` بدلاً من تعديل `audit.py`، وثّق السبب ولا تضف مسارين متنافسين.

---

# ملفات تُراجع ولا تُعدّل في BN1

هذه الملفات يجب فحصها للتأكد من عدم حدوث regression، لكن لا تعدّلها في هذه المرحلة إلا إذا كان التغيير ضرورياً مباشرة لعقد gateway، ويجب تبريره:

```text
app/tool/browser_use_tool.py
app/execution/argument_policy.py
app/tool/crawl4ai.py
app/tool/mcp.py
app/agent/mcp.py
app/daytona/sandbox.py
app/daytona/tool_base.py
app/tool/sandbox/sb_browser_tool.py
app/tool/computer_use_tool.py
app/sandbox/core/sandbox.py
app/execution/containment.py
protocol/a2a/app/main.py
app/llm.py
app/utils/first_run_setup.py
```

لا تعتبر قراءة هذه المسارات أو تصنيفها تكاملاً معها.

تُسجل موضوعات التكامل اللاحق في:

```text
BN1_DEFERRED_NETWORK_PATHS.md
```

ويجب أن تشمل على الأقل:

- BrowserUse navigation وredirects وCDP/proxy.
- Crawl4AI.
- MCP SSE timeout/allowlist/call budgets.
- MCP stdio child network posture.
- Daytona control plane وsandbox egress.
- `curl` داخل Daytona.
- ComputerUse aiohttp timeout.
- LLM provider transport.
- tiktoken/bootstrap downloads.
- A2A inbound exposure.

---

# الاختبارات المطلوبة

## Unit tests جديدة

أضف:

```text
tests/test_network_models.py
tests/test_network_policy.py
tests/test_network_gateway.py
```

اختبر فعلياً:

1. HTTP وHTTPS مسموحان فقط حيث تسمح policy.
2. `file:`, `data:`, `javascript:`, `ftp:` مرفوضة.
3. localhost مرفوض.
4. 127.0.0.1 و`::1` مرفوضان.
5. RFC1918 مرفوض.
6. link-local وmetadata targets مرفوضة.
7. IPv6 unique-local/reserved مرفوضة.
8. credentials داخل URL مرفوضة.
9. control characters وwhitespace الخطير مرفوضة.
10. hostname غير صالح أو DNS failure مرفوض.
11. redirect إلى وجهة خاصة مرفوض بعد إعادة تقييمها.
12. redirect يتجاوز الحد مرفوض.
13. response يتجاوز maximum bytes يتوقف أو يفشل بوضوح.
14. connect/read/total timeout يعيد typed error.
15. transport لا يُستدعى عند قرار DENY.
16. audit لا يحتوي body أو Authorization أو Cookie أو API key.
17. task/run/correlation identity تنتقل إلى event عند توفيرها.
18. فشل audit لا يحول DENY إلى ALLOW.
19. لا يوجد fallback مباشر عند فشل gateway.
20. WebContentFetcher يستخدم gateway ولا يستدعي `requests.get` مباشرة.

استخدم fake transport وlocal deterministic server فقط. لا تستخدم مواقع الإنترنت الحقيقية.

## اختبارات regression

شغّل فعلياً مجموعة B1 الحالية بعد الإصلاح، وبالأخص:

```text
python -m pytest -q tests/test_execution_gateway.py
python -m pytest -q tests/test_argument_policy.py
python -m pytest -q tests/test_approval_workflow.py
python -m pytest -q tests/test_execution_containment.py
python -m pytest -q tests/test_execution_containment_r3.py
python -m pytest -q tests/test_execution_containment_r3_1.py
python -m pytest -q tests/test_phase3b_execution_paths.py
python -m pytest -q tests/test_phase3b_capability_boundaries.py
python -m pytest -q tests/test_phase3b_r1_1_fallback_closure.py
python -m pytest -q tests/test_phase4a_container_containment.py
python -m pytest -q tests/test_task_runtime.py
python -m pytest -q tests/tools/test_task_scheduler_execution.py
```

شغّل full suite إن كانت البيئة تسمح. لا تدّعِ نجاح اختبارات لم تُشغّل.

---

# تقارير BN1 المطلوبة

احتفظ بكل التقارير السابقة، وأضف:

```text
BN1_NETWORK_GATEWAY_CONTRACT.md
BN1_CHANGED_FILES.md
BN1_IMPLEMENTATION_REPORT.md
BN1_TEST_REPORT.md
BN1_DEFERRED_NETWORK_PATHS.md
BN1_SECURITY_NOTES.md
```

يجب أن يذكر التقرير بوضوح:

- المسارات التي أصبحت تمر فعلياً عبر gateway.
- المسارات التي بقيت خارجه.
- ما إذا كانت DNS resolution فعلية أم policy-only.
- ما الذي اختُبر باستخدام fake transport.
- ما الذي لم يُختبر بسبب غياب Docker/Daytona/Chromium/external MCP.
- أن BN1 لا تعني أن كل شبكات الجسم أصبحت محكومة.

---

# تحقق المصدر والتسليم

قبل إنشاء ZIP:

1. تحقق من عدم تعديل archive المصدر.
2. قارن pristine وworking copy.
3. احسب `added`, `modified`, `removed` فعلياً.
4. افحص عدم وجود `__pycache__`, `.pyc`, `.pytest_cache`, logs، secrets، archives داخلية.
5. شغّل `unzip -t`.
6. حدّث manifest بعد اكتمال الملفات.
7. احسب checksum خارجية بعد إنشاء ZIP.
8. أخرج الملفات خارج مجلد المصدر:

```text
openmanus-phase-bn1-egress-network-gateway-r1.zip
openmanus-phase-bn1-egress-network-gateway-r1.zip.sha256
```

لا تعدّل المصدر الأصلي.

## شرط قبول BN1

لا تُقبل المرحلة إلا إذا ثبت:

```text
الـNetwork Gateway يرفض قبل فتح socket.
لا توجد حماية SSRF مبنية على scheme أو regex فقط.
كل redirect يعاد تقييمه.
المهلات والحجم والredirect budget مطبقة فعلياً على HTTP fetch.
لا توجد أسرار في network audit.
WebContentFetcher لا يستخدم requests.get مباشرة.
Docker secure network ما زال none.
الـfallback غير موجود أو fail-closed.
الفرق بين governed tool call وgoverned network transport موثق.
الاختبارات الجديدة والقديمة نجحت فعلياً.
```

بعد التسليم لا تبدأ BN2 ولا تكامل Browser/MCP/Daytona حتى تتم مراجعة BN1 وقبولها خارجياً.
