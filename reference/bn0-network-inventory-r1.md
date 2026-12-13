# BN0 — جرد وتحليل شبكات الجسم

## نطاق المرحلة

هذه المرحلة جرد وتحليل ساكن فقط لنسخة:

```text
openmanus-phase-b1-task-runtime-r1.zip
```

لم يتم تعديل أي ملف في الأرشيف، ولم يتم تعديل كود المشروع. تم استخراج الأرشيف إلى مجلد مؤقت للفحص فقط:

```text
/tmp/bn0-b1-r1-1794574175
```

لم يتم دمج Hermes أو Brutus Mind، ولم يتم تنفيذ BN1 أو إضافة Network Gateway.

## هوية المصدر وسلامة الأرشيف

```text
SHA-256:
58a3b273d543dc8939e4ca3184ee66b03423f4d8016331403b7f209a4ef23385

unzip -t: ناجح
الملفات الفعلية: 299
إدخالات المجلدات: 38
ملفات Python: 178
```

## الخلاصة التنفيذية

الجسم يحتوي على عدة عائلات اتصال مختلفة، لكنها لا تستخدم نقطة خروج شبكية واحدة:

1. **اتصال LLM** عبر `AsyncOpenAI` أو `AsyncAzureOpenAI` أو `BedrockClient`.
2. **بحث ويب وجلب محتوى** عبر Google وBaidu وDuckDuckGo وBing و`requests`.
3. **متصفح BrowserUse** يستطيع التنقل إلى URL يقدمه الطلب، مع `disable_security=True` افتراضياً.
4. **Crawl4AI** يقبل عدة عناوين HTTP/HTTPS ويشغل Chromium، وهو مسار legacy غير مسجل ضمن Manus.
5. **MCP client** يدعم SSE إلى `server_url` خارجي وstdio إلى أمر محلي، ولا يفرض مهلة اتصال ظاهرة.
6. **Daytona** يتصل بخادم API خارجي، وينشئ Sandbox عام `public=True`؛ حجب شبكة sandbox اختياري ومغلق افتراضياً.
7. **Docker المحلي** يفرض `network_mode="none"` في السياسة الآمنة، لكن هذا لا يحكم المسارات الخارجية الأخرى.
8. **ComputerUseTool** يرسل HTTP إلى preview link الخاص بـDaytona دون timeout صريح.
9. **A2A server** يستمع محلياً افتراضياً، لكن `host` قابل للتغيير من CLI، وبالتالي قد يصبح سطح شبكة واردة.
10. **first-run setup** ينفذ TCP probe إلى `huggingface.co:443` خارج أدوات الجسم العادية.

النتيجة: توجد ضوابط موزعة ومفيدة، لكنها ليست **Network Governance Plane** موحدة. لا ينبغي ادعاء أن كل اتصال يمر عبر Gateway الشبكة؛ لا توجد هذه الطبقة حالياً.

---

## تصنيف المسارات

### جدول المسارات الفعلية

| ID | المسار | الملف/الموضع | نوع النقل | الوجهة | Gateway المحلي | ضوابط موجودة | حالة BN0 |
|---|---|---|---|---|---|---|---|
| N01 | LLM API | `app/llm.py:228-237` | HTTPS/SDK | `LLMSettings.base_url` أو AWS Bedrock | مسار أداة/وكيل، لا Network Gateway | مفتاح وbase URL من config؛ lazy tokenizer | مفتوح للتحسين |
| N02 | Search engines | `app/tool/search/*.py`, `app/tool/web_search.py:290-407` | HTTP عبر libraries | Google/Baidu/DuckDuckGo/Bing | استدعاء الأداة قد يمر عبر ExecutionGateway؛ النقل نفسه لا | fallback engines، retries، executor thread | مفتوح للتحسين |
| N03 | Fetch result content | `app/tool/web_search.py:106-153,329-358` | HTTP/HTTPS `requests.get` | أي URL يأتي من نتيجة البحث | قد تكون الأداة محكومة؛ fetch الداخلي لا يملك Network Gateway | timeout=10، حد نص 10000 حرف | **SSRF/egress gap** |
| N04 | Browser navigation | `app/tool/browser_use_tool.py:287-295,322-328` | Browser/Chromium | `url` الطلب أو URL أول نتيجة | أداة browser محكومة؛ `page.goto` الداخلي ليس شبكة موحدة | argument policy يفرض http/https ويصعد بعض الكلمات الحساسة | **SSRF/egress gap** |
| N05 | Browser configuration | `app/config.py:70-92`, `browser_use_tool.py:196-227` | Chromium/CDP/WebSocket/proxy | `wss_url`, `cdp_url`, proxy server | لا توجد سياسة وجهة مركزية | config يدعم proxy وCDP وextra args | مفتوح للتحسين |
| N06 | Crawl4AI | `app/tool/crawl4ai.py:65-142,260-268` | Chromium/HTTP | قائمة URLs يحددها caller | غير مسجل مع Manus بحسب registry | scheme http/https، page timeout 5-120، ignore HTTPS errors | **SSRF/egress gap** |
| N07 | MCP SSE | `app/tool/mcp.py:50-69` | SSE/HTTP | `server_url` من config أو caller | MCP proxy مصنف خارج mediation المباشر | تحقق من عدم فراغ URL فقط، cleanup عبر AsyncExitStack | **لا timeout/allowlist ظاهر** |
| N08 | MCP stdio | `app/tool/mcp.py:71-95` | عملية محلية + pipes | `command` و`args` من config | ليس Network Gateway؛ قد يملك child network | لا توجد سياسة command/child environment هنا | **egress غير مباشر** |
| N09 | Daytona control plane | `app/daytona/sandbox.py:21-45,48-75,187-207` | Daytona SDK/HTTPS | `daytona_server_url`, default `https://app.daytona.io/api` | خارج ExecutionGateway كقدرة backend | API key، target، lifecycle methods | مفتوح للتحسين |
| N10 | Daytona sandbox egress | `app/daytona/sandbox.py:145-164` | Provider network | الوجهات التي يسمح بها provider | خارج Gateway | `network_block_all` موجود لكنه `False` افتراضياً؛ allow list فارغة | **High gap** |
| N11 | Daytona internal browser HTTP | `app/tool/sandbox/sb_browser_tool.py:217-270` | `curl` داخل sandbox | `http://localhost:8003/api/automation/...` | أداة الاتصال محكومة، التنفيذ الداخلي غير محكوم | `shlex.quote`، URL query quoting، timeout=30، marker غير محكوم | مفتوح للتحسين |
| N12 | ComputerUse API | `app/tool/computer_use_tool.py:184-223` | `aiohttp` GET/POST | `sandbox.get_preview_link(8000)` | أداة قد تكون محكومة؛ HTTP الداخلي لا | لا timeout صريح في `session.get/post` | **timeout gap** |
| N13 | Docker sandbox | `app/sandbox/core/sandbox.py:98-179`, `app/execution/containment.py:283-306` | Docker API + container exec | Docker daemon محلي؛ داخل container | `sandbox.docker.command` مصنف ungoverned | secure policy: network_mode=none، no host network، read-only root | network-off جيد، governance منفصل |
| N14 | First-run connectivity | `app/utils/first_run_setup.py:199-223` | TCP socket | `huggingface.co:443` | ليس Tool Gateway | timeout=3، لا HTTP request | مسار boot مستقل |
| N15 | A2A inbound server | `protocol/a2a/app/main.py:27-31,103-131` | HTTP server | bind host/port؛ default localhost:10000 | ليس Network Egress؛ سطح وارد | localhost افتراضي، CLI يغير host، `proxy_headers=True` | **inbound exposure gap** |
| N16 | Tokenizer download possibility | `app/llm.py:244-259` | HTTPS ضمن tiktoken | BPE endpoint عند cache miss | خارج Network Gateway | lazy initialization، لا يحدث أثناء construction | egress مخفي/اعتمادي |

---

## تحليل تفصيلي للمسارات الحرجة

### 1. Docker المحلي: أفضل وضع شبكي حالياً، لكن نطاقه محدود

`SandboxContainmentPolicy` يفرض في `SECURE`:

```python
network_mode == "none"
allow_host_network == False
allow_host_pid == False
allow_host_ipc == False
```

ويمنع إعداد `SandboxSettings.network_enabled` من تشغيل الشبكة وحده. هذا إصلاح صحيح من مرحلة 4A.

لكن هذا لا يعني أن الجسم كله بلا شبكة. السياسة تخص Docker sandbox فقط. LLM، BrowserUse، MCP، Daytona، A2A، وfirst-run probe تعمل خارج هذا المسار أو عبر backend مستقل.

كما أن capability profile لـ` sandbox.docker.command` يعلن `uses_network=True` و`governed=False`. هذا تصنيف قدرة/خطر، وليس إثباتاً أن الشبكة متاحة داخل secure Docker. ينبغي الحفاظ على الفرق بين:

- `network_possible_or_sensitive_capability=True`؛
- `network actually enabled by current containment policy=False`.

لا يجوز استعمال profile وحده لإثبات أن Docker متصل أو غير متصل.

### 2. Daytona: الشبكة الخارجية مقصودة ومفتوحة افتراضياً

في `app/config.py`:

```python
daytona_network_block_all: bool = False
daytona_network_allow_list: List[str] = []
```

وفي `app/daytona/sandbox.py`:

```python
network_block_all = bool(...)
allow_list = list(...)
CreateSandboxFromImageParams(
    public=True,
    network_block_all=network_block_all,
    network_allow_list=allow_list,
)
```

التقرير السابق صادق في وصفه: client يستطيع طلب الحجب، لكنه لا يفرضه افتراضياً لأن browser capability تحتاج الشبكة. هذا أكبر فرق شبكي بين Docker وDaytona.

المخاطر الحالية:

- `False` default يعني أن network egress في Daytona ليس fail-closed.
- allow list فارغة تعني provider default، وليس deny-all.
- `public=True` يزيد سطح الوصول/العرض ويحتاج قراراً منفصلاً عن egress.
- client لا يثبت خصائص provider مثل privileged/rootfs/PID namespace.
- إنشاء وتشغيل supervisord يتم داخل Daytona خارج ExecutionGateway.

### 3. BrowserUse: policy الحالية ليست SSRF policy

`BrowserUsePolicy` يفحص:

- وجود action؛
- أن scheme هو `http` أو `https`؛
- بعض كلمات checkout/login/payment؛
- actions حساسة مثل purchase/send/upload تحتاج approval.

لكنها لا تفحص:

- loopback مثل `127.0.0.1` و`::1`؛
- private RFC1918 مثل `10/8`, `172.16/12`, `192.168/16`؛
- link-local وmetadata endpoints؛
- DNS rebinding؛
- redirects إلى شبكة داخلية؛
- IP literal بتنسيقات بديلة؛
- منافذ غير متوقعة؛
- الوجهة الفعلية بعد redirect؛
- روابط تظهر من search result ثم تمر مباشرة إلى `page.goto`.

إضافة http/https وحدها تمنع `file:`, `javascript:` و`data:`، لكنها ليست حماية SSRF.

### 4. WebSearch وfetch content: جلب URL غير محكوم

محرك البحث نفسه متعدد المزودين. عند طلب `fetch_content=True`، تنفذ:

```python
requests.get(url, headers=headers, timeout=10)
```

على URL النتيجة دون فحص شبكة مركزي. توجد مهلة وحد أقصى للنص، لكن لا توجد:

- allowlist/denylist وجهات؛
- منع private/loopback/link-local؛
- قفل DNS؛
- حد redirects موثق؛
- حد استجابة bytes قبل القراءة؛
- ربط بالـtask runtime أو network budget؛
- توحيد logging للوجهة والنتيجة.

### 5. MCP: اتصال خارجي مباشر أو عملية محلية ذات شبكة محتملة

`connect_sse()` يستقبل URL ويدخل `sse_client(url=server_url)`، ولا يظهر timeout أو policy للوجهة في هذا المستوى.

`connect_stdio()` يشغل `stdio_client(StdioServerParameters(command=command, args=args))`. حتى لو كان النقل pipe محلياً، فالعملية الفرعية يمكنها فتح شبكتها الخاصة، ولذلك هي **network-capable indirect path**.

الموجود حالياً:

- session cleanup؛
- tool name sanitization؛
- تصنيف capability؛
- no gateway mediation مباشر لاتصال remote MCP بحسب التقارير السابقة.

المفقود:

- policy موحدة للـserver URL؛
- connection timeout؛
- call/list-tools timeout؛
- maximum response/event size؛
- child environment/network posture؛
- identity تربط session بالـtask/run؛
- stop/cancel فعلي للاتصال.

### 6. ComputerUse: timeout مفقود في عميل HTTP

`ComputerUseTool` يبني `aiohttp.ClientSession()` ثم يستعمل:

```python
session.get(url)
session.post(url, json=data)
```

بدون `ClientTimeout` ظاهر. قد ينتظر الطلب إلى أجل غير محدد حسب defaults والبيئة. هذا لا يساوي SSRF تقليدياً لأن `api_base_url` يأتي من preview link، لكنه مسار egress واتصال يجب إدخاله في سياسة الشبكة وميزانية المهمة.

### 7. first-run setup: شبكة خارج lifecycle العادي

`_has_internet()` يستخدم TCP connect إلى:

```text
huggingface.co:443
```

مع timeout ثلاث ثوانٍ. هذا ليس عيباً بحد ذاته، لكنه يثبت وجود اتصال شبكي أثناء bootstrap لا يمر عبر ExecutionGateway أو task runtime أو audit الشبكي.

كما أن `requirements` وعمليات التثبيت في first-run قد تصل للشبكة حسب خطوات setup. يجب في BN1 تحديد هل bootstrap network جزء من body network policy أم مسار تثبيت مستقل مقيد.

### 8. A2A: سطح شبكة وارد لا egress

الخادم يبدأ افتراضياً على `localhost:10000`، وهذا جيد محلياً. لكن `--host` قابل للتعديل، ويمكن bind إلى واجهة خارجية. لذلك يجب أن يعامل BN1 الشبكة الواردة منفصلة عن egress:

- bind address policy؛
- authentication/authorization؛
- trusted proxy headers؛
- maximum request size؛
- request timeout؛
- audit identity.

هذا التقرير لا يخلط inbound server مع outbound network policy.

---

## ما هو محكوم حالياً وما هو غير محكوم

### محكوم جزئياً

- استدعاء الأداة من ToolCollection يمر عبر ExecutionGateway.
- BrowserUse الداخلي للـweb search يمر عبر `_run_internal_tool()` و`execute_via_gateway` من ناحية **استدعاء الأداة**.
- scheduled tool calls تمر عبر gateway بحسب B1.
- inbound MCP الرئيسي مصنف ومذكور في التقارير.
- argument policy تصعد actions حساسة وبعض URL markers.
- Docker secure sandbox يفرض network off على API payload.

### غير محكوم شبكياً مركزياً

- `page.goto()` وredirects داخل BrowserUse.
- `requests.get()` لجلب صفحات النتائج.
- استدعاءات search engines الداخلية.
- SSE transport إلى remote MCP.
- الشبكة التي تملكها عملية MCP stdio.
- Daytona control plane وsandbox egress.
- HTTP الداخلي من Daytona sandbox إلى automation service.
- aiohttp في ComputerUse.
- LLM HTTP transport.
- tiktoken download عند cache miss.
- first-run TCP probe/install paths.
- A2A bind/request surface.

النقطة الأساسية: **كون tool call محكوماً لا يعني أن كل socket فتحه داخله محكوم.**

---

## الفجوات ذات الأولوية

### BN0-H1 — High: لا توجد طبقة Egress Gateway موحدة

كل connector يملك transport خاصاً به. لا توجد واجهة مركزية تستقبل:

```text
protocol, host, port, task_id, run_id, purpose, budget
```

وتقرر السماح/الرفض/التسجيل قبل فتح الاتصال.

### BN0-H2 — High: Daytona egress غير fail-closed

الحجب افتراضياً `False`، والallow list الفارغة تعني provider default. يجب اتخاذ قرار معماري قبل BN1: هل body يحتاج Daytona browser network دائماً أم profileان منفصلان؟

### BN0-H3 — High: browser/fetch paths بلا SSRF boundary

http/https validation وkeyword heuristics غير كافيين لمنع الوصول إلى شبكة داخلية أو metadata service أو redirect داخلي.

### BN0-M1 — Medium: MCP client بلا timeout وسياسة وجهة واضحة

يشمل SSE وlist-tools وcall-tool، وكذلك process/network capability في stdio.

### BN0-M2 — Medium: ComputerUse بلا timeout صريح

قد يعلق الاتصال HTTP الداخلي ويظل task مفتوحاً.

### BN0-M3 — Medium: لا يوجد network audit موحد

الـaudit الحالي يسجل tool arguments بشكل آمن، لكنه لا يملك سجل اتصال موحداً يثبت:

```text
الوجهة، المنفذ، البروتوكول، القرار، task/run، مدة الاتصال، bytes، redirect chain
```

### BN0-M4 — Medium: الشبكة والـtask runtime غير مترابطين فعلياً

B1 يحمل الهوية إلى request/audit في مسارات معينة، لكن connectors نفسها لا تأخذ `TaskContext` ولا تفرض budget أو cancellation.

### BN0-L1 — Low/Medium: bootstrap وA2A خارج نموذج الشبكة

يجب تعريفهما ضمن threat model بدلاً من اعتبارهما غير موجودين.

---

## حدود ما تم إثباته

تم إجراء تحليل ساكن وقراءة source/tests/reports. لم يتم:

- الاتصال بخدمة خارجية.
- إنشاء Daytona sandbox.
- تشغيل Docker daemon.
- فتح Browser أو Chromium.
- تشغيل remote MCP server.
- تعديل الأرشيف أو كود المشروع.
- الادعاء بأن SSRF أو timeout تم إصلاحه.

هذا التقرير يثبت وجود المسارات من الكود، وليس نجاح اتصال فعلي بها.

---

## توصية BN1 قبل أي تعديل

لا تبدأ بإضافة wrappers عشوائية لكل مكتبة. التصميم الأنسب هو تعريف عقدة شبكية مستقلة، ثم ربط المسارات تدريجياً:

1. **Network identity:** `task_id`, `run_id`, `correlation_id`, `source`, `purpose`.
2. **Destination model:** scheme, hostname, resolved addresses, port, redirect policy.
3. **Egress decision:** default deny أو profile واضح لكل connector.
4. **SSRF resolver:** منع loopback/private/link-local/metadata، مع معالجة DNS وredirects.
5. **Budgets:** connect timeout، total timeout، response bytes، redirects، concurrency.
6. **Audit event:** metadata فقط دون credentials أو body.
7. **Emergency network stop:** يمنع الاتصالات الجديدة، ولا يدعي قطع الموجودة حتى يوجد executor فعلي لذلك.
8. **Connector adapters:** HTTP fetch أولاً، ثم MCP وbrowser وDaytona/ComputerUse حسب المخاطر.
9. **Tests:** fake transports، private-IP cases، redirects، DNS rebinding model، timeout، oversized response، stop-before-connect.

لا ينبغي أن يغيّر BN1 سلوك Docker secure containment أو يفتح شبكة جديدة. كما لا ينبغي أن يدمج Mind أو يضيف autonomy.

## قرار BN0

**BN0 مكتملة كجرد وتحليل. لا توجد تعديلات كودية في هذه المرحلة.**

الخطوة التالية المقترحة هي إعداد Prompt منفصل لـ`BN1 — Egress Policy and Network Gateway`، بعد تثبيت قرار معماري واضح حول Daytona browser network وprofileات الاتصال المسموح بها.
