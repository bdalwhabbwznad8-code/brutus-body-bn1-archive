# BN1 - Verification and correction report

**Phase BN1.** A verification and correction pass over the BN1
delivery, closing the eight items that were raised.

**The result in one line:** the scope of BN1 is implemented and
verified; the final acceptance is conditional on the documented
cases below.

---

## 1. The status of every check

| # | the check | the status |
|---|---|---|
| 1 | the failing test in the B1 regression list is identified, with its traceback, and the verification order is corrected | **PASS** |
| 2 | every failure and error of the full suite is extracted, with its traceback, and classified | **PASS** |
| 3 | the identity of the source is evidenced | **NEEDS HUMAN DECISION** - see 3.1 |
| 4 | the manifest separates added, modified, removed and unchanged correctly | **PASS** |
| 5 | the seven required reports exist inside the final archive, with real content | **PASS** |
| 6 | the final texts are clean of mangled or mixed-language text | **PASS** |
| 7 | the claim about connecting to the checked address is proven | **PASS** - see 8 |
| 8 | the scope of BN1 is unchanged | **PASS** - see 9 |

---

## 2. Item 1 - the failing test, and the corrected order

**The failing test was:**

    tests/test_execution_containment_r3.py::test_the_manifest_matches_the_files_on_disk

**Its full traceback, in the run that produced 406 passed / 1 failed:**

    ________________ test_the_manifest_matches_the_files_on_disk __________________
    E   AssertionError: the manifest does not list:
    E     ['tests/test_network_gateway.py',
    E      'tests/test_network_models.py',
    E      'tests/test_network_policy.py']
    E   assert not missing, f"the manifest does not list: {missing}"
    tests/test_execution_containment_r3.py:756: AssertionError
    =========================== short test summary info ============================
    FAILED tests/test_execution_containment_r3.py::test_the_manifest_matches_the_files_on_disk
    1 failed, 406 passed, 35 warnings in 10.43s

**The cause.** The manifest still described the tree **before** the
three new test files existed in it. The test was run at the wrong
moment: it was run on the working tree, before the manifest was
generated.

**The corrected order.** The manifest is now generated as the last
step of the packaging, and **every** test is run against the
**packaged archive**, not against the working tree:

    1. implement
    2. generate the final manifest
    3. build the ZIP and the external checksum
    4. extract the ZIP into a clean directory
    5. run the BN1 tests, the manifest test, the regression list and
       the full suite **there**

**The result after the correction**, from the final archive:

    $ python -m pytest -q <the 12 mandated B1 regression files>
    407 passed, 35 warnings

    $ python -m pytest -q \
        tests/test_execution_containment_r3.py::test_the_manifest_matches_the_files_on_disk
    1 passed, 6 warnings

    $ python -m pytest -q tests/test_network_models.py \
        tests/test_network_policy.py tests/test_network_gateway.py
    89 passed, 6 warnings

The failure is gone, and it is gone because the order changed - not
because the failure was explained away.

The regression set is the one the B1 delivery mandated, unchanged:
`407 passed, 0 failed`. The base's `406 passed, 1 failed` becomes
`407 passed` for exactly one reason - the manifest is generated
before the archive is built, and every test is then run **on the
archive**, not on the working tree.

---

## 3. Item 3 - the identity of the source

### 3.1 What the evidence says

| | |
|---|---|
| **the name** | openmanus-phase-b1-repair-r1.zip |
| **the sha256** | 534cdefdec596fd32b5c4abfb39555bb584c51216b94b9e7a962976d9f9b6e17 |
| **the external checksum** | openmanus-phase-b1-repair-r1.zip.sha256, and `sha256sum -c` says **OK** |
| **the date** | 2026-11-24 19:24 |
| **the size / files** | 148 976 742 bytes, 307 files |
| **the delivery record** | the archive contains REPAIR_LOG.md (26 406 bytes) and REPAIR_FINAL_REPORT.md (15 263 bytes), which name the deliverable and its own base |
| **the chain** | it is the newest **B1** artefact in the workspace - the previous B1 delivery, openmanus-phase-b1-task-runtime-r1.zip, is from 2026-11-11. The only artefact in the workspace newer than it is this phase's own BN1 delivery, which is built **from** it |
| **an acceptance marker** | **there is none** - no file in the workspace records an acceptance |

### 3.2 The decision

    NEEDS HUMAN DECISION - source identity not verified

**What is verified and what is not.** The evidence above identifies
**unambiguously** which artefact is the latest B1 delivery: there is
only one corrective B1 archive, it verifies against its own external
checksum, it carries its own delivery record, and it is the newest
one. The BN1 work was done against that tree and the tree was never
modified.

What is **not** verified is the prompt's *label*. It names the base
"B1 r2" (the corrective B1 r2), and **no artefact in the workspace
bears the name "B1 r2"** - the corrective release was published
under this project's convention as `-repair-r1`. Nor is there any
signed acceptance record; the acceptance is implicit in the
continuation of the work.

So the honest position is: **the base is the latest B1 delivery, and
its identity is proven; the prompt's "B1 r2" cannot be matched to a
named artefact, and the acceptance is not recorded anywhere.** The
question is therefore whether "B1 r2" means this corrective
release under a different name, or a further corrective release that
was never delivered.

**What this means for the delivery.** If "B1 r2" is a further
corrective release that was never produced, then BN1 was built on the
**predecessor** of the intended base, and the BN1 changes would have
to be re-applied on top of it. The BN1 work is a self-contained diff
against a known tree (the 307-file base, recorded in the manifest), so
re-applying it is mechanical - but that decision is not mine to take
by assumption.

**The one thing this does not affect:** the BN1 archive is complete,
internally consistent, and verified on its own.

---

## 4. Item 2 - every failure and error of the full suite, classified

The full suite, from the final archive:

    7 failed, 1227 passed, 258 warnings, 18 errors

The four tests more than the previous build (1223 -> 1227) are the
four address pinning tests this pass adds to the BN1 module (85 ->
89 BN1 tests).

The Docker-dependent tests on their own:

    $ python -m pytest -q tests/sandbox -rEf
    7 failed, 1 warning, 18 errors

**All 25 of them are in tests/sandbox/, and every one of them fails
with the same exception.** The traceback, verbatim:

    self = <docker.transport.unixconn.UnixHTTPConnectionPool object>
    method = 'GET', url = '/version', body = None
    headers = {'User-Agent': 'docker-sdk-python/7.2.0', ...}
    ...
    E   docker.errors.DockerException: Error while fetching server API
        version: ('Connection aborted.', FileNotFoundError(2, 'No such
        file or directory'))

and, checked directly:

    $ python3 -c "import docker; docker.from_env().ping()"
    DockerException
    Error while fetching server API version: ('Connection aborted.',
    FileNotFoundError(2, 'No such file or directory'))

**The Docker socket file does not exist.** There is no daemon.

### The classification

| class | count | which | the proof |
|---|---|---|---|
| **a real failure in BN1's code** | **0** | - | the failing set is **byte-identical** to the base's (the diff is empty), and every failure carries the DockerException above |
| **environmental - no Docker daemon** | **25** | 5 FAILED + 18 ERROR, all in tests/sandbox/ | the DockerException above, and `docker.from_env().ping()` fails the same way |
| **a missing dependency** | **0** | - | every import the suite needs is installed; the 25 failures are not import errors |
| **an incompatible test** | **0** | - | none of the 25 fails for a reason other than the daemon |
| **another proven cause** | **0** | - | - |

The 7 failures and the 18 errors, by name:

    ERROR tests/sandbox/test_docker_terminal.py::TestAsyncDockerizedTerminal::test_basic_command_execution
    ERROR tests/sandbox/test_docker_terminal.py::TestAsyncDockerizedTerminal::test_environment_variables
    ERROR tests/sandbox/test_docker_terminal.py::TestAsyncDockerizedTerminal::test_working_directory
    ERROR tests/sandbox/test_docker_terminal.py::TestAsyncDockerizedTerminal::test_command_timeout
    ERROR tests/sandbox/test_docker_terminal.py::TestAsyncDockerizedTerminal::test_multiple_commands
    ERROR tests/sandbox/test_docker_terminal.py::TestAsyncDockerizedTerminal::test_session_cleanup
    ERROR tests/sandbox/test_sandbox.py::test_sandbox_working_directory
    ERROR tests/sandbox/test_sandbox.py::test_sandbox_file_operations
    ERROR tests/sandbox/test_sandbox.py::test_sandbox_python_execution
    ERROR tests/sandbox/test_sandbox.py::test_sandbox_file_persistence
    ERROR tests/sandbox/test_sandbox.py::test_sandbox_python_environment
    ERROR tests/sandbox/test_sandbox.py::test_sandbox_network_access
    ERROR tests/sandbox/test_sandbox_manager.py::test_create_sandbox
    ERROR tests/sandbox/test_sandbox_manager.py::test_max_sandboxes_limit
    ERROR tests/sandbox/test_sandbox_manager.py::test_get_nonexistent_sandbox
    ERROR tests/sandbox/test_sandbox_manager.py::test_sandbox_cleanup
    ERROR tests/sandbox/test_sandbox_manager.py::test_idle_sandbox_cleanup
    ERROR tests/sandbox/test_sandbox_manager.py::test_manager_cleanup
    FAILED tests/sandbox/test_client.py::test_sandbox_creation
    FAILED tests/sandbox/test_client.py::test_local_command_execution
    FAILED tests/sandbox/test_client.py::test_local_file_operations
    FAILED tests/sandbox/test_client.py::test_local_volume_binding
    FAILED tests/sandbox/test_client.py::test_local_error_handling
    FAILED tests/sandbox/test_sandbox.py::test_sandbox_cleanup
    FAILED tests/sandbox/test_sandbox.py::test_sandbox_error_handling

### 4.1 What the runnable suite does **not** prove

    python -m pytest -q --ignore=tests/sandbox

is **not** evidence that the full suite passes. It is evidence that
everything **except** the 25 Docker-dependent tests passes. The 25
themselves were **not run** - they could not be - and that is recorded
here as **BLOCKED**, not as a pass.

**What was therefore never tested in this environment:**

* every container-level control of the Phase-4A containment - the
  dropped capabilities, the read-only root filesystem, the network
  being none, the PID limit - because they need a daemon;
* the TLS handshake of the pinned connection, because no external
  server may be contacted;
* the Daytona path, because there is no account;
* the search engines, BrowserUse, Crawl4AI, the MCP client and the LLM
  provider, because they need the internet.

---

## 5. Item 4 - the manifest's classification

Recomputed from the trees, independently of the manifest:

    unchanged = 302    modified = 5    added = 14    removed = 0    total = 321

The manifest says exactly the same:

    # summary: 302 unchanged, 5 modified, 14 added, 0 removed  (total 321)

**The three network modules are in ADDED, not MODIFIED:**

    ADDED   28254  eb5a1da1...  app/execution/network_gateway.py
    ADDED    8332  fa566f73...  app/execution/network_models.py
    ADDED   16086  d04b353b...  app/execution/network_policy.py

**The five modified** are the four source files and the manifest
itself:

    MODIFIED  19299  502dc0cd...  app/config.py
    MODIFIED  16076  98cfa8af...  app/execution/audit.py
    MODIFIED  20365  3d2bfaeb...  app/execution/capabilities.py
    MODIFIED  20523  dd92466a...  app/tool/web_search.py
    MODIFIED      -  -             manifests/FILE_MANIFEST.txt

The manifest is the only file that is both **modified** and
self-referential: its own size is measured after it is written and
patched back in, and the field is width-padded, so the patch never
changes its length. Its exact size is therefore **not restated
here** - this report is inside the archive, and the length of this
report moves the length of the manifest with it. The manifest prints
that it records itself exactly, and the manifest test proves it.

**The fourteen added** are the three network modules, the three new
test modules, the seven required reports, and this verification
report:

    ADDED   28254  app/execution/network_gateway.py
    ADDED    8332  app/execution/network_models.py
    ADDED   16086  app/execution/network_policy.py
    ADDED   24270  tests/test_network_gateway.py
    ADDED    5833  tests/test_network_models.py
    ADDED    9111  tests/test_network_policy.py
    ADDED    5690  BN1_NETWORK_GATEWAY_CONTRACT.md
    ADDED    4680  BN1_CHANGED_FILES.md
    ADDED   13279  BN1_IMPLEMENTATION_REPORT.md
    ADDED    7429  BN1_TEST_REPORT.md
    ADDED    5440  BN1_DEFERRED_NETWORK_PATHS.md
    ADDED    7480  BN1_SECURITY_NOTES.md
    ADDED    8154  UPIRF_BN1_PROMPT_TEST_REPORT.md
    ADDED      -  BN1_VERIFICATION_REPORT.md   (this file)

**removed = 0.** Nothing was deleted.

---

## 6. Item 5 - the seven reports, inside the final archive

Each was read back **out of the final archive**, not out of the
working tree:

| the report | in the archive | bytes | headings | table rows |
|---|---|---|---|---|
| BN1_NETWORK_GATEWAY_CONTRACT.md | yes | 5 690 | 8 | 17 |
| BN1_CHANGED_FILES.md | yes | 4 680 | 6 | 23 |
| BN1_IMPLEMENTATION_REPORT.md | yes | 13 279 | 14 | 54 |
| BN1_TEST_REPORT.md | yes | 7 429 | 7 | 42 |
| BN1_DEFERRED_NETWORK_PATHS.md | yes | 5 440 | 10 | 47 |
| BN1_SECURITY_NOTES.md | yes | 7 480 | 11 | 26 |
| UPIRF_BN1_PROMPT_TEST_REPORT.md | yes | 8 154 | 12 | 12 |
| BN1_VERIFICATION_REPORT.md | yes | - | - | - |

They are not names and not empty templates: each carries headings,
tables of real values, and the file-level content the brief asked for.
The eighth report, this one, is added by this verification pass; its
own byte count is not restated here, because it moves as the file is
written.

---

## 7. Item 6 - the texts

A search of the whole delivered tree for CJK characters found only the
project's own Chinese, Japanese and Korean documents - README.md,
README_zh.md, README_ja.md and README_ko.md - all of them
pre-existing and unchanged by this phase. **No BN1 deliverable
contains a CJK character.** The only Arabic anywhere in the BN1
deliverable set is the single mandated closing sentence at the end of
this report (60 Arabic characters, in one place, in the place the brief
asked for). No file mixes a language with another by accident, and no
file mixes a language with another on purpose either.

The mangled phrase named in the request was in the **assistant's chat
reply of the previous turn**, not in the delivered files - it is
searched for and absent from both the tree and the archive. The reply
has been corrected.

---

## 8. Item 7 - the address pinning, proven

### 8.1 The test that shows the transport connects to the checked address

    def test_the_transport_connects_to_the_checked_address_not_the_name():
        request = TransportRequest(
            scheme="https", hostname="example.com", port=443,
            path="/", query="", resolved_address="93.184.216.34",
            headers={},
        )
        pool = Urllib3Transport._build_pool(request)
        assert pool.host == "93.184.216.34"
        assert pool.host != "example.com"

### 8.2 The test that prevents an unobserved re-resolution

    def test_the_transport_never_resolves_a_name():
        # the transport's source contains no getaddrinfo, no
        # gethostbyname, no create_connection

    def test_the_resolver_is_consulted_once_per_hop():
        # the fake resolver records its calls:
        #   ["example.com"] for one hop,
        #   ["example.com", "other.example"] for a redirect,
        # and the transport is given the address that was checked.

### 8.3 How the TLS hostname is preserved

    def test_the_tls_hostname_is_preserved_for_a_pinned_address():
        pool = Urllib3Transport._build_pool(request)
        assert pool.host == "203.0.113.9"          # the address
        assert pool.conn_kw["server_hostname"] == "example.com"   # the SNI
        assert pool.assert_hostname == "example.com"               # the certificate
        assert pool.headers["Host"] == "example.com"             # the header

The pool construction was moved into one method,
`Urllib3Transport._build_pool`, precisely so that it could be
inspected like this.

**What this proves, and what it does not.** It proves that the
connection is made to an address the policy checked, that the name is
resolved **once per hop** by the gateway's resolver, and that the TLS
name is preserved while the address is pinned. It does **not** prove
that a hostile resolver cannot lie in a way the address check cannot
see, and it does **not** prove a live TLS handshake (no external
server may be contacted). The claim in the reports is narrowed to
match exactly that.

### 8.4 A defect this pass found

The new test caught a real mistake in my own test: `assert_hostname`
is a **named attribute** of the urllib3 pool, not an entry in its
`conn_kw`. The first version of the assertion would have passed for
the wrong reason. It is corrected, and the corrected test is in the
delivered tree.

---

## 9. Item 8 - the scope

| | |
|---|---|
| the Docker network | **not opened** |
| network_mode | **unchanged - still none** |
| the mind | **not merged** |
| memory, personality, goals, self-modification, sub-agents | **none added** |
| BrowserUse, MCP, Daytona | **not modified** |
| the internet or an external service | **not used** |
| files deleted | **none** |
| the tool set | **unchanged** |
| the security posture | **not loosened** |

---

## 10. The governed paths and the deferred ones

**Governed now - exactly one:** the content fetch of
WebContentFetcher. The decision is made before a socket is opened,
every redirect is re-evaluated, the budgets are enforced, and the audit
is part of the decision.

**Deferred, with the reason in each case:** the four search engines,
BrowserUse, Crawl4AI, the MCP client (a deadline, but no endpoint
allowlist), the Daytona control plane and the sandbox egress, the LLM
provider transport, the setup-time downloads, and the A2A inbound
exposure.

---

## 11. The remaining risks

The risks are the ones in BN1_SECURITY_NOTES.md, with the DNS item
now bounded more precisely:

| the risk | the severity | the note |
|---|---|---|
| the search engines and BrowserUse still reach the network directly | HIGH | the libraries own their transport |
| the MCP client has a deadline but no endpoint allowlist | MEDIUM | a configured endpoint is the operator's decision |
| the Daytona sandbox has a network; the Docker one does not | MEDIUM | the provider's posture |
| the LLM provider transport is ungoverned | MEDIUM | the SDK owns it |
| the resolver could be hostile in a way the address check cannot see | LOW | the connection is pinned to the checked address; the rest is out of this design's reach |
| no live TLS handshake, no live DNS, no daemon, no Daytona, no internet | - | the cases are recorded as NOT RUN / BLOCKED, not as passes |
| the source identity | - | **NEEDS HUMAN DECISION**, see 3.2 |

---

## 12. The deliverable

| | |
|---|---|
| **the archive** | openmanus-phase-bn1-egress-network-gateway-r1.zip |
| **the external checksum** | openmanus-phase-bn1-egress-network-gateway-r1.zip.sha256, delivered beside the archive, and `sha256sum -c` verifies **OK** |
| **the tree inside it** | 321 files, at the root of the archive, no bytecode, no cache directories |
| **the base it was diffed against** | openmanus-phase-b1-repair-r1.zip, sha256 534cdefdec596fd32b5c4abfb39555bb584c51216b94b9e7a962976d9f9b6e17 |
| **the base's state** | **unmodified** - the BN1 work was done in an isolated copy |

**The archive's own SHA-256 is deliberately not printed inside this
report**, because this report is inside the archive: a hash of the
archive cannot be a part of the archive. It is in the external
`.sha256` file beside the archive, and it is quoted in the delivery
note.

**This build supersedes the previous build of the same delivery**
(sha256 647215cb594cc89d4db2eb3f065f3e7c839c1dc2f750fec29832ec4a233a7428,
320 files), which lacked the four address pinning tests and this
report. That archive is not the deliverable any more.

**How it was verified - the same order every time:**

    1. the manifest is regenerated (it is the last file written)
    2. the ZIP and the external checksum are built outside the tree
    3. the ZIP is extracted into a clean directory
    4. the extracted tree is diffed against the source tree - identical
    5. every test is run **in the extracted tree**

---

## 13. The closing statement

**تم تنفيذ نطاق BN1 البرمجي، والقبول النهائي مشروط بالحالات
الموثقة التالية:**

1. **NEEDS HUMAN DECISION - source identity not verified.** The base
   is provably the latest B1 delivery
   (openmanus-phase-b1-repair-r1.zip, sha256 534cdefd..., external
   checksum OK, with its own delivery record inside), but no artefact
   bears the prompt's name "B1 r2" and no acceptance record exists.
2. **BLOCKED - 25 Docker-dependent tests** could not run: there is no
   Docker daemon and no /var/run/docker.sock. The failing set is
   byte-identical to the base's, and none of the 25 mentions a BN1
   module.
3. **BLOCKED - the container-level controls of the Phase-4A
   containment** were never exercised, for the same reason: the
   dropped capabilities, the read-only root, the network being none
   and the PID limit all need a daemon to be observed.
4. **NOT RUN - the live TLS handshake, a live hostile resolver, the
   Daytona path, the search engines, BrowserUse, Crawl4AI, the MCP
   client and the LLM provider**: no external server and no account
   are available, and none of it was replaced by a claim.
5. **NOT VERIFIED - the resolver's honesty.** The connection is pinned
   to the address the policy checked, the name is resolved once per
   hop, and the TLS name is preserved at the pinned address. A
   resolver that lies in a way the address check cannot see is out of
   this design's reach, and no DNS-rebinding-completeness claim is
   made.
