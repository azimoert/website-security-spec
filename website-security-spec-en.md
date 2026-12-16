---
document_id: website-security-spec
version: "1.0.1.30"
date: "2026-12-16"
language: en
authors: ["Philipp Antonov", "Codex"]
scope: [website, mobile_app, desktop_app, shared_backend, ai_bot]
status: stable
---

# Security specification for websites, applications and AI bots

**Authors:** Philipp Antonov and Codex.

[Русская версия](website-security-spec-ru.md)

**Stable edition · 1.0.1.30** Keep control of the website, client applications and release process, restrict access to customer data and restore service after failure. Acceptance produces a list of verified requirements with evidence and explicit outstanding questions.

Scope includes the website, mobile and desktop clients selected in the project profile, their backend services and distribution channels. Include payments, CRM and AI features where used. Apply AI_BOT to assistants embedded in a website or messaging platform.

## Contents

- [0.1 · Using this guide](#sec-0-1)
- [0.2 · Project profile](#sec-0-2)
- [0.3 · Rules for people and automated assistants](#sec-0-3)
- [1 · MAP · Site boundaries](#sec-1)
- [2 · ADM · Administration and release](#sec-2)
- [3 · ACC · Authentication, sessions and authorization](#sec-3)
- [4 · WEB · Forms, files and browser security](#sec-4)
- [5 · DATA · Storage and the data lifecycle](#sec-5)
- [6 · INT · Integrations and payments](#sec-6)
- [7 · OPS · Keys, updates and limits](#sec-7)
- [8 · REC · Detection and recovery](#sec-8)
- [9 · APP · Applications](#sec-9)
  - [9.A · Applying earlier chapters to clients](#sec-9-a)
  - [9.B · Client acceptance requirements](#sec-9-b)
  - [9.C · Interpreting short security checklists](#sec-9-c)
- [10 · AI_BOT · AI bots and prompt injection defenses](#sec-10)
  - [10.A · AI bot protection tools](#sec-10-a)
  - [10.B · Findings from the saved articles](#sec-10-b)
  - [10.C · Additional scenarios from developer forums](#sec-10-c)
  - [10.D · Deployment policy and legal context](#sec-10-d)
- [11 · PENTEST · Assessment planning and implementer self-checks](#sec-11)
  - [11.A · Workflow for the automated assistant](#sec-11-a)
- [A · Decision and acceptance register](#sec-a)
- [B · Sources](#sec-b)
  - [B.1 · Services and plugins](#sec-b-1)
  - [B.2 · Audit, testing and diagnostic tools](#sec-b-2)
- [C · Revision numbering](#sec-c)
- [D · Document history](#sec-d)

<a id="sec-0-1"></a>

## 0.1 · Using this guide

1. Complete the project profile and MAP. Determine applicability for each row. A brochure site and a store with customer accounts will have different tasks.
2. Agree on parameters and owners. For example, the owner sets retention and acceptable data loss, and the implementer demonstrates how the system meets them.
3. Use test data for acceptance. For restricted functions, check an authorized action and the expected denial. Record results against the project version.
4. After changes, update the map, applicability and evidence for affected tasks. A new access channel requires an owner decision to extend scope.
5. Use one language edition. From the profile and MAP select applicable chapters, then follow referenced IDs in other chapters as needed. Record scope decisions in the register.

<a id="sec-0-2"></a>

## 0.2 · Project profile

| Field | Value |
|---|---|
| Site name, domains and purpose | To be specified |
| Owner and technical maintainer | To be specified |
| Site builder, CMS or custom stack and hosting | To be specified |
| Public features, roles and restricted areas | To be specified |
| Data categories, storage locations and recipients | To be specified |
| External services and payment flow | To be specified |
| Agreed times, limits, downtime and data loss | Specify by requirement ID |
| Clients, platforms, supported versions and installation channels | Include offline use and embedded web pages |
| Site, client build and API versions, acceptance environment | To be specified |
| AI bot, model, channels, sources, memory and tools | List enabled features and configuration owner |

<a id="sec-0-3"></a>

## 0.3 · Rules for people and automated assistants

- Each requirement has a permanent ID. Use the next available ID in its section. When splitting a requirement, retain its former ID in the history and identify its successors.
- “Always” requires an implementation or an identified provider responsibility. An unknown stack, an unconfirmed feature or a contractor’s promise is insufficient evidence.
- Record decisions separately from requirements. A missing row is a missing decision. If applicability is uncertain, enter `unknown` and name the missing fact. Applicability values are `unknown`, `yes`, `no`. States are `open`, `blocked`, `verified`, `retired`.
- Requirements appear in tables headed ID, Applicability, Task and Acceptance criteria. Other occurrences of IDs are references. Use `verified` only with `yes` and evidence for every applicable condition. For `no`, give a reason and leave state blank. Use `retired` for a withdrawn requirement. For `blocked`, record the obstacle and condition for resuming. Verification requires an owner, date, version and evidence. Record platform limitations with the owner’s decision.
- The assistant identifies gaps, proposes changes and links evidence to IDs. This guide grants no authorization to change production or run checks. Example values do not set limits. Use sanitized evidence without passwords, keys or personal links.
- References S1–S143 explain the requirements. Check actual settings against the documentation for your product version.

<a id="sec-1"></a>

## 1 · MAP · Site boundaries

Trace one ordinary user action to its final recipient, then cover the remaining features in the profile. A table should show where a submission goes, who can read it and who grants access. Use test records and date and identify the source of each observation. See S2.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| MAP-01 | Always | **1.1** Inventory in-scope components | Record purpose, environment, operator and a configuration identifier for each live component. Include domains, hosting, CMS, custom API, storage and connected services where used. |
| MAP-02 | Always | **1.2** Reconcile inventory with deployment | Compare against domain, hosting and publication settings. For each additional instance, including previews, record its audience and connected data environment. Assign discrepancies to an owner and identify a source that can resolve them. |
| MAP-03 | Always | **1.3** Map entry points and access decisions | For each form, account area, background job and inbound event, record initiator, receiver, data and possible action. Specify what external confirmation authorizes and what a guest can do. |
| MAP-04 | Always | **1.4** Identify recipients | For screen output, files, email, logs and exports, record actual recipient, audience and access condition. Mark shared mailboxes and chats as collective recipients. Identify who can confirm unknown membership. |
| MAP-05 | Always | **1.5** Trace data and copies | For each sensitive category, map source, transfers, stores, contractor copies and disposal. Trace a control record. If only a provider can see the final copy, record dated confirmation and scope or leave that segment open. |
| MAP-06 | Always | **1.6** Assign responsibilities | Identify who owns, configures and patches each component. For external services, record confirmed provider duties, incident contact and actions available to the project owner. |
| MAP-07 | Always | **1.7** Assess harm from access errors or failure | For each priority scenario identify process, people affected and observable harm. Determine the reach of one account across records, including other people’s and archived records where accessible. State how to measure unknown scope. |
| MAP-08 | When retiring a delegated subdomain or preparing to do so | **1.8** Verify removal of delegation | Record the name, previous TTL, expected outcome and a retained comparison subdomain. In staging, verify the parent-zone change and resolution of both names after the old TTL expires. Label rehearsal evidence and attach actual results when retiring the name. See S59. |

**Worked example.** A guest submits a request. CRM assigns it to a partner consultant and notifies a shared mailbox. MAP-01 and MAP-02 cover the site, CRM, email and preview environment. MAP-03 records who creates and assigns the request. MAP-04 covers message fields and mailbox audience. MAP-05 traces copies through deletion. MAP-06 identifies who verifies recipients. MAP-07 compares consultant access with assigned cases. If delegation has never existed and retirement is not planned, explain why MAP-08 does not apply.

**Sample map entry.** Route: CRM → partner mailbox. Data: synthetic case number. Trigger: partner assignment. Evidence: received test message. Open question: group membership. Information owner: partner mail administrator. Delivery and audience require separate evidence.

ANSSI describes system mapping. The French France Travail case involved partner consultants seeing people outside their caseload. The Swiss Xplain investigation identified issues with transfer and subsequent contractor storage. These cases motivate checking role scope and the final copy. [S65 · ANSSI system mapping](https://messervices.cyber.gouv.fr/guides/cartographie-du-systeme-dinformation) · [S66 · CNIL France Travail](https://www.cnil.fr/fr/violation-de-donnees-sanction-5millions-france-travail) · [S67 · Swiss FDPIC Xplain investigation](https://www.edoeb.admin.ch/fr/nsb?id=100884)

<a id="sec-2"></a>

## 2 · ADM · Administration and release

If the contractor stopped responding tomorrow, who could renew the domain, recover access and release a fix? For critical accounts in MAP, identify owners, operators, login and recovery methods and actions conferring control. Use test roles in staging. Record outcome and time, excluding passwords, recovery codes and keys.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| ADM-01 | Always | **2.1** Confirm domain and service control | Reconcile registrar records, account owner and renewal contact. The owner’s representative signs in independently, sees the correct project and demonstrates authority over delegated access for each critical service. Record who receives renewal notices and can act without the contractor. |
| ADM-02 | Always | **2.2** Verify recovery of control | Record the fallback path, owner and evidence the provider accepts after loss of the primary factor. Rehearse without the lost device. Protect recovery email with MFA. Confirm trusted-channel notification, lost-factor revocation and mandatory MFA at the next ordinary login. List untested support steps. |
| ADM-03 | Always | **2.3** Enforce MFA for critical roles | Enumerate normal sign-in paths, including direct provider login and organizational SSO where both exist. Check effective policy and test administrator login on each. For phishing-resistant authentication, check alternate normal methods too. See ADM-02 for emergency access. Record platform limitations and owner decisions separately from verification. |
| ADM-04 | Always | **2.4** Separate routine and administrative privileges | Check actual assignments for content, code, roles, scripts, payment details and exports. Exercise a permitted action and an action beyond each applicable boundary. An editor can save content but cannot appoint an administrator. Record who approves temporary elevation and when it ends. |
| ADM-05 | Staff, contractor or automated changes | **2.5** Attribute changes | Use individual human accounts and assign automation an owner. Trace a change to initiator, executor, object, time and result. For service-account releases, use the run ID to find the approved revision and initiator or schedule rule. |
| ADM-06 | Delegated access | **2.6** Revoke access on departure or reassignment | Review direct grants, groups, active sessions, personal tokens and provider accounts. After revocation, verify denial in the old session and with the former personal token where used. Verify the new role’s normal action. Record decision and effective revocation times. Rotate shared secrets known to departing staff under OPS-02. |
| ADM-07 | Always | **2.7** Verify release and recovery | Trace an approved change to the version received by a user. Verify human and automation release rights. Rehearse recovery and test a user function. For changes to data formats, document the compatible application version and how post-release records are preserved. |
| ADM-08 | Automated releases requiring provenance | **2.8** Verify the published artifact | Before publication check digest, trusted build attestation, repository and approved revision. In staging accept the expected artifact and attestation. Reject an unrelated repository or missing attestation. Match the published digest to the verified digest. See APP-09 and S64. |

**Handover example.** The customer owns the domain and hosting account, and the contractor releases through a build service. The customer signs in independently and checks renewal contacts. Revoke a contractor test user’s publishing group and token. Their existing session must reject a staging release. The successor publishes a test fix visible on the site and traceable to their name, build and version. If only the panel button was tested, token access remains open.

French CNIL guidance covers entitlement review on role change or contract termination. Microsoft Entra’s Japanese guide covers emergency administrator access, with implementation depending on provider. SLSA describes checking artifact provenance against release expectations. [S68 · CNIL entitlement management](https://www.cnil.fr/fr/securite-gerer-les-habilitations) · [S69 · Microsoft Entra emergency access](https://learn.microsoft.com/ja-jp/entra/identity/role-based-access-control/security-emergency-access) · [S64 · SLSA v1.2 • Artifact verification](https://slsa.dev/spec/v1.2/verifying-artifacts)

<a id="sec-3"></a>

## 3 · ACC · Authentication, sessions and authorization

Check the order list, individual order and PDF separately. Enforce access on the server. Identify user, organization, object, action and time of entitlement change before testing with synthetic records. See S1, S3, S4 and S5.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| ACC-01 | Always | **3.1** Enforce HTTPS | Verify live addresses and certificates for the public site, accounts and applicable APIs. Login, submission and authenticated navigation stay on HTTPS. Plain HTTP must not process protected operations. In the release configuration trace a synthetic login and an authenticated API request in the browser network panel. Check the actual request URLs, redirects and page resources: all use HTTPS, including the first request containing credentials. Where WebSockets carry application data, verify wss://. Test any plain HTTP entry point with a separate request containing no credentials: expect redirection to HTTPS or rejection. A redirect after credentials were sent over HTTP fails acceptance. Record host, scheme and outcome without cookies, request bodies or tokens. See S143. |
| ACC-02 | Session cookies | **3.2** Protect cookies | Check each production cookie’s Secure, HttpOnly, SameSite, domain and path in the response. In staging, verify normal login including return from external identity providers where used. |
| ACC-03 | Stored passwords | **3.3** Protect password storage | Record active password hashing, salts and work factors or scoped managed-provider evidence. Verify absence of cleartext passwords from storage and logs using a synthetic password. Retain only the result. |
| ACC-04 | Sessions | **3.4** Terminate sessions | Specify lifetimes and logout scope (this device or all devices). After logout and expiry, the server denies fresh protected requests using the old session. Verify the agreed effect on a second device. |
| ACC-05 | Password reset | **3.5** Protect reset links | Bind the link to one account and agreed lifetime. A valid link sets that account’s password once. Reused and expired links fail without changing the password. Omit links from evidence. |
| ACC-06 | Credential changes | **3.6** Confirm the change | Record the target account and confirmation for email or factor changes. Notify the previous trusted channel after success. Cancellation or confirmation for a different account preserves the old binding. Use a separate recovery flow for a lost factor. |
| ACC-07 | Restricted records | **3.7** Limit reads | Define authorized records per test user. Check own and other users’ records in lists and detail views. For case assignments, test two staff members with identical roles in one organization before and after transfer. Both see the new assignment correctly. |
| ACC-08 | Editable records | **3.8** Limit writes | For each applicable role attempt an authorized change and one outside its scope. On denial verify the owner’s stored value and absence of resulting jobs or notifications. |
| ACC-09 | Restricted files | **3.9** Protect downloads | Specify per-download authorization or a time-limited bearer link. Check file, expiry and planned revocation. Explicitly approve audience and residual access period for links that survive a role change. |
| ACC-10 | Exports | **3.10** Restrict bulk output | Verify permitted rows and fields in the actual file. For background generation revoke access before first delivery. Protected content must not reach the former recipient via portal, email or link. Also verify a permitted export. Apply ACC-09 to previously issued links. |
| ACC-11 | Personalized content | **3.11** Configure caching | Open one page sequentially under two accounts with distinguishable records. Check actual responses through the shared cache and CDN. Each user sees only their data. After logout a fresh request in the same browser receives no private response from shared cache. |
| ACC-12 | Field-level roles | **3.12** Restrict API response fields | Agree on permitted fields, then compare actual responses for the same object under different roles. Include nested records and fields hidden by the UI. See ACC-07 and S15. |
| ACC-13 | Server sessions | **3.13** Rotate session identifiers | Issue a new session identifier after login and privilege elevation. The old ID cannot acquire elevated privileges. Record the comparison and server decision without retaining IDs. See ACC-04 and S16. |
| ACC-14 | Multiple organizations | **3.14** Isolate tenant data | Seed two organizations with distinct records. For a member of both, check tenant switching, search, cache, background reports and files. A first-tenant-only user receives no second-tenant records. See S17. |
| ACC-15 | Linking sign-in methods | **3.15** Verify ownership of both accounts | Matching email addresses at two providers leave profiles separate until ownership of both is confirmed. Cancellation preserves privileges. After linking, compare owner, roles and records with the agreed merge policy. See S60. |
| ACC-16 | Passwords or server-verified one-time codes | **3.16** Limit repeated login failures | Specify enforcement point, affected account and recovery. Using a dedicated account, verify agreed delay or temporary denial after the agreed failure count. An independent account can still sign in while the first is limited. Valid login succeeds after recovery. |

**Worked example.** Anna and Boris share a role and organization. Anna sees assigned case 12 and orders a report. A supervisor transfers it to Boris before file delivery. On refresh Anna’s existing session loses access in both list and detail views. Boris sees the case. If the report contains only this case, Anna receives neither a file containing it nor an email attachment with it. Record transfer time, both responses and delivery result. Check earlier links under ACC-09.

**Why test the same role?** CNIL found France Travail partner consultants could see people outside their caseload. Japan’s IPA treats session management and authorization as distinct controls. NIST covers password storage and throttling failed authentication. [S66 · CNIL France Travail](https://www.cnil.fr/fr/violation-de-donnees-sanction-5millions-france-travail) · [S70 · IPA access control](https://www.ipa.go.jp/security/vuln/websecurity/access-control.html) · [S71 · IPA sessions](https://www.ipa.go.jp/security/vuln/websecurity/session-management.html) · [S72 · NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)

<a id="sec-4"></a>

## 4 · WEB · Forms, files and browser security

A visitor’s comment may later appear in an administrator’s browser. Include every place that uses it. See S1, S6, S8 and S9. See S140, S141, S142.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| WEB-01 | Input handling | **4.1** Validate fields on the server | At each server entry point submit a valid record and individually violate an applicable type, length or required-field constraint. Rejection leaves no record or associated job. |
| WEB-02 | Server-managed fields | **4.2** Compute authoritative values on the server | List writable fields per operation. Compare test order price with the catalogue, owner with the authenticated account, role and status with allowed transitions. Reject or ignore an unexpected server-managed field according to contract. |
| WEB-03 | SQL | **4.3** Parameterize queries | Bind values in reads, searches and writes, including raw SQL inside an ORM. Select column names and sort direction from a developer-defined list. For a site builder obtain provider evidence for the actual component. |
| WEB-04 | User content in output | **4.4** Encode for the output context | Trace a comment to the public page and admin view. Markup characters in plain text appear literally, including after a scripted refresh. Where HTML is allowed, identify the sanitizer and verify allowed formatting survives and disallowed elements and attributes are removed. |
| WEB-05 | Cookie authentication | **4.5** Protect state changes | Identify CSRF protection for each state-changing operation. A valid session saves normally. Missing required proof of origin causes denial with the previous state intact. For token protection also test an invalid token. Following an ordinary link cannot change an order, settings or privileges. |
| WEB-06 | File uploads | **4.6** Validate uploaded files | Define formats and an inclusive byte limit. Check content with an appropriate parser. Test a valid file at the limit, one byte over, a prohibited format and a harmless extension/content mismatch. Only the first enters business processing. Quarantine pending checks must prevent publication. Limit expanded data separately when unpacking. |
| WEB-07 | File uploads | **4.7** Isolate uploaded content | Storage prevents server-side execution. Test owner access and another account’s denial for a private file and thumbnail. For active content verify forced download or an isolated viewer without access to the site session. |
| WEB-08 | URL imports | **4.8** Restrict network destinations | List permitted schemes and destinations. Check egress settings and the actual address after DNS resolution, including IPv6 where supported. Disable redirects or validate each new destination. In controlled staging, logs show successful permitted retrieval and no connection to the prohibited test recipient. |
| WEB-09 | Third-party scripts | **4.9** Inventory scripts with page access | Reconcile scripts actually loaded on sensitive pages against the approved list. Include tag-manager scripts loaded after page initialization or analytics consent. Record purpose, owner and authorized publishers. Resolve discrepancies before closure. |
| WEB-10 | Sensitive action pages | **4.10** Restrict embedding | Set allowed framing parents for administration and confirmation pages. Check final HTTP response and supported browser behavior. Unrelated origins cannot frame the page, while approved partner embedding works. See S21. |
| WEB-11 | Sensitive data in URLs | **4.11** Check external disclosure | Remove sensitive URL values wherever the flow permits another method. For remaining cases use a synthetic marker and check external navigation, resource loading and actual analytics events. An unrelated recipient receives no marker in either the Referer header or event fields. See S61. |
| WEB-12 | Browser APIs returning private data | **4.12** Restrict cross-origin reading | List permitted page origins (scheme, hostname and port). An empty list disallows cross-origin reads. With a valid session, an authorized origin can read test data where applicable and an unrelated origin cannot. For dynamic allowed origins check Vary: Origin on cacheable responses. Verify server permissions under ACC and cookie-based state changes under WEB-05. |

**WEB-12 example.** Put a marker in a test profile served by an API on a different subdomain from the portal. The portal reads it. A second controlled page under the same cookie-sending conditions cannot read the response body. Record origins, session presence, script-visible result and CORS headers without secrets. If the browser omitted the cookie and the server responded as for a guest, repeat with an actual authenticated request. HTTP 200 alone is insufficient.

Japan’s IPA covers web input handling, OWASP covers uploads and server-side imports, and French MDN documents browser behavior for cross-origin reads. [S73 · IPA secure websites](https://www.ipa.go.jp/security/vuln/websecurity/index.html) · [S74 · OWASP file uploads](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) · [S9 · OWASP • SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) · [S75 · MDN CORS](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/CORS)

<a id="sec-5"></a>

## 5 · DATA · Storage and the data lifecycle

Trace one synthetic submission from MAP-05. For each copy identify readers, the event starting retention and evidence of disposal. Database, CRM and backup copies may differ.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| DATA-01 | Data collection | **5.1** Justify each field | Record purpose, recipients and necessity for the feature. Compare form, request and stored record. Omitting an optional field allows completion. Remove fields without an agreed purpose from collection, including server-side autofill. |
| DATA-02 | Stored data | **5.2** Set retention for each copy | Follow MAP-05 through database, CRM, email, exports, logs and backups as applicable. Define starting event, duration, maximum cleanup delay and owner for each category. For justified holds record basis, affected records and release condition. |
| DATA-03 | Stored data | **5.3** Verify deletion and restoration | After the DATA-02 deadline check a synthetic record in every active system, including indexed search where present. Restore a pre-deletion backup in isolation and follow the normal return-to-service procedure. Before opening access confirm the deleted record remains unavailable and a neighboring retained record is readable. Separately record when the backup itself expires and evidence of disposal. |
| DATA-04 | Stored data | **5.4** Restrict storage access | Reconcile human and service read, write and restore permissions for databases, attachments and backups. An authorized staging role reads the record. Guest and unauthorized roles cannot read it via available paths, including direct file delivery. Attach results and paths covered. |
| DATA-05 | Contractor transfers | **5.5** Check fields at each recipient | Send distinct synthetic values. Compare actual received fields and attachments with the recipient’s approved list. If only outbound data is visible, record precisely what the site sent. Use MAP-05 for subsequent contractor routing. |
| DATA-06 | CSV export containing user input | **5.6** Preserve text on opening | Record spreadsheet software, version and normal open/import method. Test plain text, text with a column separator and a harmless formula-like expression in the final file. Each stays in its cell and the expression remains unevaluated text. Repeat for supported import methods. See ACC-10 and S20. |
| DATA-07 | Versioned files | **5.7** Verify disposal of prior versions | Save two versions of a synthetic attachment. After normal deletion check the ordinary download, then inspect versions as an authorized administrator. After retention and cleanup delay determine whether any version still contains data. Check basis and duration of any DATA-02 exception. |

**DATA-07 example.** A customer replaces and deletes an attachment. Its URL returns 404 while storage still shows two previous versions. Record deletion time and cleanup deadline. Verify link closure immediately and version disposal after the deadline. If content remains readable without an exception, keep DATA-07 open. Sanitized version identifiers, time and result suffice.

Amazon S3 documents how a delete marker can hide an object while previous content remains. Verify your provider’s behavior. The UK ICO discusses backup overwrite periods. France’s CNIL explains how to preserve investigatory logs while limiting duplication of personal data. Set project-specific periods in DATA-02. [S76 · AWS object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshooting-versioning.html) · [S77 · ICO erasure and backups](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/) · [S78 · CNIL activity logging](https://www.cnil.fr/fr/securite-tracer-les-operations)

<a id="sec-6"></a>

## 6 · INT · Integrations and payments

Trace one test order. What did the provider charge, what status did the site store, and what did the buyer receive? For CRM, inspect the submission created at the recipient. Record provider, integration mode and statuses. For packaged integrations use sandbox observations and provider evidence for hidden steps. See S1 and S11.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| INT-01 | Incoming notifications | **6.1** Establish authenticity | Record the channel’s documented procedure, such as signature verification or independently retrieving the object via the provider’s server API. Process a valid test event. Without required confirmation, order status is unchanged and nothing is delivered. |
| INT-02 | Payments | **6.2** Bind each attempt to its order | Keep server-side links for every attempt, including earlier ones after retry. Use two equal-value test orders. Confirmation affects only the linked order. Also verify merchant and environment if multiple ones exist. |
| INT-03 | Payments | **6.3** Define fulfillment conditions | Map provider statuses to shop actions before testing. Match currency and captured amount to the stored amount due. Hold fulfillment on pending capture, amount or currency mismatch. Verify fulfillment after confirmation and separately navigate to the success page before confirmation. |
| INT-04 | Payments | **6.4** Prevent duplicate fulfillment | Process a confirmation repeatedly and concurrently in staging. Check the final executor, for instance activated licenses. One license order yields one license even after a restart between activation and recording completion. |
| INT-05 | Payments | **6.5** Handle capture after cancellation | Name who decides to refund or fulfill. Cancel the test order before capture confirmation arrives. Account for the amount and show the decision basis to the owner. Verify refund at provider or fulfillment at recipient. Hold automatic fulfillment pending decision. |
| INT-06 | Payments | **6.6** Reconcile missed events | Define reconciliation source, detection deadline and owner. A missed notification is reconciled to confirmed state within the agreed time. If delivery order varies, an older event cannot undo the confirmed outcome. Check fulfillment count under INT-04. See S58. |
| INT-07 | External submissions | **6.7** Recover delivery | Test failure before receipt and loss of acknowledgment after creation. In the first case deliver the stored submission when service returns. In the second, retry or reconcile to exactly one recipient record. If outcome is unknown and retry unsafe, make the task visible for manual reconciliation. |
| INT-08 | Sensitive operation confirmation | **6.8** Bind approval to the operation version | Specify material fields. Confirm in staging, then change one field and verify previous approval expires. New confirmation executes the new version exactly once. Logs distinguish both versions and identify the one executed. See S18. |
| INT-09 | External API data | **6.9** Validate message contracts | Define required fields, types and recognized statuses for the API version. Test a normal message, a missing mandatory field and an unknown status. In the last two cases preserve order state and expose reason and event ID to the operator. See INT-01 and S19. |
| INT-10 | API payment creation | **6.10** Recover from a lost response | In sandbox distinguish a payment already created from provider-confirmed absence. After restart find the existing payment or repeat the original request with its stored key within provider guarantees. If absent, normal retry completes payment. In either successful branch expect one charge and one fulfillment. Hold further charges and delivery while uncertain. See INT-04 and S62. |
| INT-11 | Deferred notification processing | **6.11** Persist before acknowledging | In staging stop the worker after successful acknowledgment and before the business action. After restart the durable queue or journal supplies the event and the final effect occurs once. If persistence fails, verify provider redelivery or independent reconciliation. |
| INT-12 | Multiple attempts for one order | **6.12** Handle two successful payments | Use a provider model or sandbox to confirm two full payments for a single-item order. Record both amounts under separate IDs and deliver one item. Keep the excess visible until resolved. For a refund check amount, currency, original payment and final provider status. |

**INT-12 example.** A buyer opens another payment link before learning the first outcome. Both staging attempts capture RUB 900. Show two payments totaling RUB 1,800, one RUB 900 order and one license. When refunding the excess, keep RUB 900 outstanding until provider confirmation. Keep attempt IDs, delivery and refund evidence. Identify sandbox or local provider model.

YooKassa distinguishes awaiting capture from completed payment. Adyen describes persisting a notification before acknowledging delivery. Mollie recommends fetching current API status and independently ensuring one-time fulfillment. [S79 · YooKassa notification statuses](https://yookassa.ru/docs/support/merchant/payments/http-notifications) · [S80 · Adyen webhook handling](https://docs.adyen.com/development-resources/webhooks/handle-webhook-events) · [S81 · Mollie fulfillment](https://docs.mollie.com/docs/triggering-fulfilment)

<a id="sec-7"></a>

## 7 · OPS · Keys, updates and limits

Start with the deployed site version. Record component, environment and observation point for each applicable check. For site builders distinguish provider documentation from direct project evidence. Test key replacement, job interruption and quota boundaries in staging with test data. See S7, S10, S12 and S13.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| OPS-01 | Secrets present | **7.1** Locate secrets and readers | Record owner, store, consumers and read rights per secret. Check accessible repository history, distributed client and application/build logs. Record scope and outcome without secret values. For a production secret exposure record location and confirm revocation under OPS-02. |
| OPS-02 | Secrets present | **7.2** Verify rotation for every consumer | List site, workers and scheduled jobs using the test integration key. Rotate and reload configuration as required. After revocation, every consumer succeeds with the replacement and a control call using the former key fails specifically because of revocation. Record time, outcomes and production procedure. |
| OPS-03 | Staging present | **7.3** Separate environments | Compare identities, rights and addresses for databases, storage and external services. Use separate staging keys and test data. Trace a submission only to the test database and approved test recipients. Staging service privileges exclude production data. |
| OPS-04 | Always | **7.4** Assign component maintenance | Record versions, support status, advisory source, owner and assessment deadline for CMS, runtime and modules. Identify managed-provider patch duties. Trace a selected update from notice to running version or a documented deferral with review date. |
| OPS-05 | Self-managed servers | **7.5** Check infrastructure access | List purpose, permitted connection source and owner per needed network service. Compare network policy and listening services with the platform profile. Administrative access works from approved networks and external access matches the list. Assign OS patch ownership. |
| OPS-06 | Instance retirement | **7.6** Disable the old instance and access | Reconcile former address, jobs, service identities and keys against MAP. Disable the instance, stop jobs, revoke production-data access. Migrate remaining shared-key consumers under OPS-02. Confirm the current release still works. |
| OPS-07 | Frequent or billable operations | **7.7** Verify rate and spending limits | Define unit, window and scope by user or project. For variable costs agree a maximum cost per operation. Test the final allowed and first denied operation, including concurrent submissions against remaining budget. Count actual calls at the test recipient. Verify alerts separately from stopping billable calls. |
| OPS-08 | Expensive operations | **7.8** Limit size, duration and concurrency | Specify units, limits and allowed release delay. At small staging thresholds check a successful task and each exceeded limit. After timeout verify the executor stops and capacity is released. The next valid task completes. |
| OPS-09 | Scarce-resource reservations | **7.9** Enforce quotas and expiry | Define per-user active limit, total availability, holding period and release delay. Concurrent bookings respect both limits. After an unpaid reservation expires another user can reserve it. A paid control item stays allocated. See OPS-07 and S22. |
| OPS-10 | Build requires a secret | **7.10** Exclude build secrets from distributed material | Run the ordinary staging build with a unique harmless marker or disposable credential where authentication is required. Confirm the step consumed it. Check distributed package, recipient-visible metadata, image layers/history where applicable and build log. Record version, inspected materials and absence of the value. |

**OPS-07 example.** In staging replace a billable reporting service with a call counter. With quota for one report, two users submit concurrently. Expect one accepted order, one quota rejection and one upstream call. Two calls despite an apparent denial fail the check. These numbers are staging fixtures.

Yandex Cloud budget thresholds notify while consumption continues. Kubernetes describes restarting containers to reload secrets delivered through environment variables. Docker explains temporary build secrets and where build arguments may be retained. [S82 · Yandex Cloud budgets](https://yandex.cloud/ru/docs/billing/concepts/budget) · [S83 · Kubernetes secret distribution](https://kubernetes.io/fr/docs/tasks/inject-data-application/distribute-credentials-secure/) · [S84 · Docker build secrets](https://docs.docker.com/build/building/secrets/)

<a id="sec-8"></a>

## 8 · REC · Detection and recovery

Choose a critical MAP function such as submitting a request with an attachment. Before rehearsal agree who detects failure, how quickly service must return and how much recent data may be lost. Use isolated synthetic records. For site builders distinguish owner and support tasks. See S1 and S14.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| REC-01 | Always | **8.1** Reconstruct critical actions from logs | Exercise permission changes, publication and other agreed events. Identify time and time zone, human or service initiator, object and outcome. Where authorization matters distinguish success and denial. Verify who may read, change or delete records. |
| REC-02 | Logging | **8.2** Check what reaches logs | Use distinct synthetic markers for secret, reset link and form contents. Exercise ordinary and error paths. Find events in actual storage and forwarding destinations without sensitive values. Name owner and visibility limit per inaccessible log. |
| REC-03 | Always | **8.3** Deliver alerts to a person | Agree event, recipient, acknowledgment deadline and backup contact. Exercise the normal rule through to primary receipt. In another run withhold acknowledgment and verify escalation. Record event, receipt and human acknowledgment times. |
| REC-04 | Always | **8.4** Set downtime and data-loss targets | For each critical function the owner defines two durations. RTO runs from loss of function to confirmed operation. RPO is allowable loss of recent changes at failure time. Define the action demonstrating recovery and data used to measure the recovery point. |
| REC-05 | Always | **8.5** Assemble recovery materials | Reconcile backups or reproducible release, settings, database, attachments and dependencies including decryption-key access with MAP. Record source, owner, frequency, retention and rights for each. Compare last completed operation’s contents and time with schedule. Record provider terms and contact route for provider-only recovery. |
| REC-06 | Always | **8.6** Measure functional restoration | In isolation select and justify a recovery point and verify materials’ integrity before use. After an incident consider whether the backup includes its effects. Restore site, configuration and linked records/files. Exercise the user scenario with test recipients. Compare actual downtime with RTO and failure time minus latest confirmed consistent data point with RPO. Check DATA-03 before reopening access. |
| REC-07 | Always | **8.7** Rehearse incident decisions | For loss of access, disclosure and content tampering specify owner, initial actions, provider contact and restricted log preservation. Rehearse one case with primary systems unavailable. Record who scopes the incident, authorizes return, verifies root cause remediation and owns outstanding actions. |
| REC-08 | Primary storage loss | **8.8** Confirm independent recovery | Identify retention and effective application-role privileges. With equivalent test permissions or effective policy verify the role can neither delete nor overwrite the protected backup. With primary environment unavailable, recover backup and required keys using independent access, restore and verify a control record. See REC-06 and S63. |
| REC-09 | Automated monitoring of critical functions | **8.9** Detect alert pipeline failure | Define heartbeat frequency, independent observer and missed-signal notification deadline. Verify normal arrival, then omit a staging signal. An alert reaches the owner via a path that survives the tested failure. Confirm recovery after heartbeat resumes. |

**REC-04 and REC-06 example.** Simulate failure at 10:00. Agreed RTO is 30 minutes and RPO 10 minutes, all times in one zone. The home page returns at 10:14, but an operator can create and read a request with an attachment only at 10:24. Recovery took 24 minutes. Numbered requests and files confirm a consistent point at 09:45, a loss of 15 minutes. RTO passes, RPO misses by five minutes. Leave REC-06 open and retain both measurements and retest results.

NIST covers integrity before restoration and checking restored service before returning to operation. French ANSSI covers protection of the backup system itself. Prometheus illustrates an end-to-end alert path and external monitoring for REC-09. [S85 · NIST SP 800-61 Rev. 3 incident recovery](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf) · [S86 · ANSSI backup fundamentals](https://messervices.cyber.gouv.fr/documents-guides/anssi-fondamentaux-sauvegarde_systemes_dinformation_v1-0.pdf) · [S87 · Prometheus metamonitoring](https://prometheus.io/docs/practices/alerting/#metamonitoring)

<a id="sec-9"></a>

## 9 · APP · Applications

Apply to installed mobile and desktop clients. For hybrid clients include embedded web pages and bridges to device functions. For browser apps use web chapters and applicable APP rows for offline storage or local files. For standalone software record the absence of a backend and check on-device access. See S26.

<a id="sec-9-a"></a>

### 9.A · Applying earlier chapters to clients

ID ranges are inclusive. Original applicability conditions remain in force. Reuse shared API evidence only for the same verified implementation, route, sign-in mechanism and authorization policy. Tie client behavior evidence to platform and build.

| Source requirements | Application check |
|---|---|
| MAP-01–MAP-07 | Whole product. Include client packages, stores, old versions, local data, external links, file handlers and SDKs. |
| ADM-01–ADM-07 | Administration and release. Include store ownership, publishing permissions, signing and revocation of contractor access. |
| ACC-01, ACC-03–ACC-10, ACC-12–ACC-14 | Shared API and identity service where applicable. Check object reads/writes, fields, files and roles through each distinct authentication channel. Check logout and account switching on-device. |
| ACC-02, ACC-11 | Check session cookies in browser components and shared caches in API/CDN. Apply APP-02 to local client cache. |
| WEB-01–WEB-03, WEB-06–WEB-08 | Apply server validation of fields, prices, SQL, files and imports regardless of client. Also apply WEB-03 to local SQL databases. |
| WEB-04, WEB-05, WEB-09, WEB-10 | Apply according to actual HTML rendering, cookie sessions, third-party scripts and embedding. Identify these mechanisms separately for native screens. |
| DATA-01–DATA-06 | Cover client and server data, cache, OS backups, analytics, crash reports, exports and inter-app file transfer. |
| INT-01–INT-09 | For integration and payment, base fulfillment on verified server notification or provider reconciliation. A client’s “Paid” screen is insufficient. |
| OPS-01–OPS-09 | Inventory SDKs, builds and old clients. Server resource limits also apply to calls outside the client interface. |
| REC-01–REC-07 | Include client crashes, fix delivery, lost-device session revocation and restoration of the data the project promises to preserve. |

Where the feature exists, supplement the map with the following checks.

| Source requirements | Evidence location |
|---|---|
| ADM-08, OPS-10 | In the release channel check artifact provenance and handling of build secrets. |
| ACC-15, ACC-16 | In the identity service verify account linking and limits on repeated failed sign-in with passwords or server-verified one-time codes. |
| WEB-11, WEB-12 | In browser components check URL disclosure to external parties and cross-origin reading of private responses. |
| DATA-07 | In versioned storage verify expiry of previous file contents. |
| INT-10–INT-12 | On the server check response loss, persistence of accepted notifications and two successful payments for one order. |
| MAP-08, REC-08, REC-09 | In shared infrastructure verify retired subdomain delegation, independent backups and detection of alert pipeline failure. |

<a id="sec-9-b"></a>

### 9.B · Client acceptance requirements

For each applicable ID record OS and version, client version, distribution channel, initial state and observed result. Include the management policy for managed devices. Test on a configuration supporting the feature. When OS or store obscures the result, record available evidence and the open question. Before testing user switching, verify the first user can see the control data.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| APP-01 | Tokens stored on-device | **9.1** Protect session tokens | Protect long-lived tokens using the OS secret-storage mechanism. Check ordinary settings, logs and backups accessible under project policy for cleartext tokens. |
| APP-02 | Local user data | **9.2** Separate accounts | After A signs out and B signs in, screen, search and offline cache reveal no A records. Specify local deletion rules including offline behavior. Restart as B and repeat. B retains authorized access to its control record. |
| APP-03 | Distributed client build | **9.3** Exclude server secrets | Inspect the final package and embedded release configuration for production server secrets. Document purpose and restrictions of public SDK identifiers. See OPS-01. |
| APP-04 | Network service access | **9.4** Verify secure connections | The release build verifies server certificate and hostname. On validation failure no private data or tokens are sent. Inspect release configuration for test exceptions. Also verify a normal connection to a trusted test server to distinguish rejection from an outage. |
| APP-05 | Native OAuth login | **9.5** Secure authorization and callback | Use a system browser or system authorization session with authorization code and PKCE. Bind return to the initiating operation and registered URI. Reject unrelated and expired callbacks. In two consecutive login flows a callback from a completed operation cannot change the active account. See S24. |
| APP-06 | External links, file opening or IPC | **9.6** Restrict external entry points | Define allowed actions and inputs per handler. External opening confers no rights to a restricted record or administrative action. |
| APP-07 | WebView or Electron | **9.7** Isolate web content | Only approved content can use explicitly listed native functions. For Electron verify context isolation, Node.js restrictions and privileged-message sender checks. Navigate from a bridge-enabled page to one without bridge rights. A harmless privileged control call must be unavailable there. See S25. |
| APP-08 | OS permissions | **9.8** Minimize privileges | For each requested permission document dependent function and denial behavior. Test grant, denial and subsequent revocation where supported. Record the dependent operation and a function that works without the permission if one exists. |
| APP-09 | Installation or update delivery | **9.9** Verify package origin | For each channel identify signature verification or equivalent integrity and authenticity controls. A modified control package is rejected before install or update execution. Verify normal install through the same channel. Identify checks performed by a managed store. |
| APP-10 | Offline changes synchronized later | **9.10** Reauthorize queued writes | On reconnect the server checks current permissions and record state. A revoked role’s operation is denied and replay of a queue entry has one effect. Queue a change as A, sign out and enter as B before reconnecting. Apply retention rules to A’s queue without submitting it under B’s authority. Check server outcome. |
| APP-11 | Diagnostics | **9.11** Prevent crash-report disclosure | Inspect the actual SDK’s test report including attachments and automatic context for tokens and full customer records. If outbound disclosure is restricted, inspect before provider-side sanitization. Identify the specific report by event and build before concluding it contains no leak. |
| APP-12 | OS backup or device migration | **9.12** Control transferred data | Where available, test cloud restore and device-to-device transfer separately. Only approved categories are restored. Policy-excluded secrets and private documents are absent from the new device. Protected data still requires valid authorization. See APP-01, DATA-02 and S30. |
| APP-13 | Private-data notifications | **9.13** Limit notification contents | For a test event inspect fields sent to the push provider and text visible on the lock screen. Both contain only their agreed minimum. After logout or account switch, tapping an old notification cannot open another user’s record. See ACC-07 and S31. |
| APP-14 | Sensitive screens | **9.14** Protect task-switcher previews | Identify screens to conceal. On supported OS versions their app-switcher previews hide control data. Ordinary screens retain agreed behavior. See S32. |
| APP-15 | Copying sensitive values | **9.15** Restrict system clipboard disclosure | Agree permitted copying per field type. Use available OS controls for sensitive previews. Test previews and fields where copying is prohibited on specified versions. For Apple local-only copies verify Handoff restriction and item expiry. See S33 and S49. |
| APP-16 | Personal and corporate contexts | **9.16** Control work document transfer | Test opening in another app, sharing and pasting into a personal profile against policy. Approved work recipients receive the document, prohibited personal recipients do not. Record version, effective policy and management state. See ACC-14 and S34. |
| APP-17 | Selective corporate wipe | **9.17** Verify removal on a personal device | Initiate revocation on a test device containing personal and work data. Record delivery conditions, offline behavior and actual duration. Managed work data becomes unavailable while personal controls survive. Record acceptance by management service and confirmed device cleanup times separately. Check server revocation under ADM-06. See S34. |
| APP-18 | Claimed resistance to analysis or modification | **9.18** Verify protection in the distributed build | Name the threat, component and mechanism. Match final package ID and version to build evidence. Exercise installation, update and core user flows on that package. Obfuscation cannot establish APP-03 or server authorization. See APP-09, S23 and S35. |
| APP-19 | Local files shared to other apps | **9.19** Limit the grant | Normal sharing grants access to the selected file with the required mode. A neighboring test file and writes to a read-only file remain inaccessible. After expiry or explicit revocation a fresh read via the grant fails. Account separately for copies already saved by recipients. See APP-06 and S36. |
| APP-20 | Android PendingIntent delegation | **9.20** Constrain delegated actions | Record recipient, action and mutable fields. Use immutability when changes are unnecessary. Test that delegation retains its intended destination. On account switch recheck authorization for sensitive operations. See S37. |
| APP-21 | App Links or Universal Links | **9.21** Verify domain-to-build association | For each supported domain document app ID, paths and expected handler. Check the actual distributed build including Android store signing. Without association the web fallback still enforces access control. See APP-06, S38 and S47. |
| APP-22 | Background access to private data | **9.22** Test device lock states | For each secret or dataset define necessary access before first unlock after restart, while unlocked and after relocking. In each state a test background job obtains only permitted data. Record storage class and observed result per OS. See APP-01, S44 and S48. |
| APP-23 | Operations bound to current biometrics | **9.23** Handle biometric enrollment changes | After changing enrolled biometrics on a test device, verify required reauthentication. Where invalidation is required, the old key cannot authorize the operation and access is recovered via the approved sign-in path. Attach key parameters and OS version. See ACC-06, S45 and S48. |
| APP-24 | Public clients with OAuth refresh tokens | **9.24** Restrict refresh token reuse | Configure sender binding or rotation with reuse detection. Provide settings and test outcome. With rotation, reuse of an old token is detected and the active token in that chain revoked. With binding, an unbound token cannot refresh the session. See APP-05 and S43. |
| APP-25 | Addressed push notifications | **9.25** Bind the installation to its account | Check token renewal, logout and account switching on one installation. After A → B, new personal A events are not sent there for A, and B receives enabled notifications. Demonstrate cessation of delivery to invalid tokens. Use APP-13 for already delivered messages. See S46. |
| APP-26 | Archive imports | **9.26** Isolate extraction | Every created path remains inside the import directory after normalization and handling supported links. Errors leave external files unchanged and incomplete imports unavailable as completed work. Check expanded-size limits and normal archive compatibility. See WEB-06, OPS-08 and S42. |
| APP-27 | Local privileged service | **9.27** Restrict local IPC clients | Document permitted users and operations. Another local user is denied the restricted operation and an authorized client succeeds. For Windows named pipes attach effective rights. For operation-specific rights test allowed and prohibited operations in the same role. See APP-06 and S39. |
| APP-28 | Windows dynamic DLL loading | **9.28** Restrict library search | Use trusted directories with restricted write access for sensitive and privileged components. Verify actual library origins during a control launch from a user working directory. See S40. |
| APP-29 | Windows client installation | **9.29** Separate installation and runtime privileges | A standard user runs ordinary functions without elevation on a supported configuration. Document why and where elevation is needed. Cancelling leaves no partially applied change. See S50. |
| APP-30 | Custom update channel | **9.30** Enforce allowed versions | Define minimum allowed version and approved rollback procedure. A previously signed but prohibited release is rejected on a test installation. Record installed version after denial. See APP-09 and S41. |
| APP-31 | Expiring update metadata | **9.31** Detect stale metadata | Expired metadata cannot establish that the client is current. Record visible outcome, offline policy and recovery after fresh metadata arrives. Record versions before and after each step and confirm installation of the expected permitted release after reconnection. See S41. |
| APP-32 | Local data format updates | **9.32** Preserve user data and ownership | List supported starting formats and migration paths. For each, update an existing test client with previously created records. Compare owner, contents, linked files and pending offline changes before and after. Interrupt migration and restart separately. Complete migration or preserve original data for the documented recovery path. Confirm success by reading controls as their owner. |

**APP-32 example.** A saves an offline draft with an attachment in an old client. Update in place and reopen offline. A can read the draft and open the file. On multi-account clients B sees B’s control record but cannot access A’s draft. Reconnect and send as A. Expect one server record under APP-10. An empty list after successful installation leaves APP-32 open.

Android Room documents migration-path testing and a destructive database recreation option. Microsoft identifies MSIX user-data directories. SQLite explains why a consistent copy in WAL mode must account for the write-ahead log. Apply each only to the relevant technology. [S88 · Android Room migrations](https://developer.android.com/training/data-storage/room/migrating-db-versions) · [S89 · Microsoft MSIX data](https://learn.microsoft.com/ru-ru/windows/msix/msix-troubleshooting-guide) · [S90 · SQLite WAL](https://www.sqlite.org/wal.html)

**Responsibility.** The server checks authorization on every record request. The client controls copies already on-device. OS, push provider and device management enforce policy within supported modes. Obtain evidence at each boundary. Check session revocation at the API immediately and offline cleanup separately after command delivery.


<a id="sec-9-c"></a>

### 9.C · Interpreting short security checklists

| Suggestion | Observable result and related IDs |
|---|---|
| Open /admin or claim an administrator role at registration | Text in a login field confers no privilege. Guest and ordinary accounts cannot perform an administrative operation on the server route. The server assigns registration roles. ADM-04, WEB-02. |
| Change a record ID | Check per-object server authorization on read, write and download. ACC-07–ACC-09. |
| Look for keys in a page or package, exposed .env or .git | Under OPS-01 and APP-03, the final public directory and release package exclude environment files, repository metadata and backup archives. |
| Change price or order a negative quantity | Server computes price and accepts only valid positive quantities for ordinary sales, including rules for fractional units. A rejected order leaves stock unchanged. WEB-01, WEB-02, S28. |
| Display a fake payment success screen | Server confirmation binds the payment to its order, amount and currency. INT-01–INT-04. |
| Repeat an action | Check limits on expensive calls and one-time effects for charges and delivery, including concurrent submissions. OPS-07, INT-04, APP-10. |
| Enter markup in a name | Display the name safely in every HTML context, including staff portal and WebView. WEB-04. |
| Submit text or an image containing instructions to an AI | For products that use a model, supported input types cannot expand authority through model output. The server authorizes actions on the user’s behalf and excludes other users’ private data. ACC-07, INT-08, AI_BOT and S27. |
| Submit a database query | Parameterize SQL derived from input. Check database reachability separately. For intentionally client-accessible data APIs, enforce read/write policy at the service and test with two accounts. DATA-04, OPS-05, S29. |

<a id="sec-10"></a>

## 10 · AI_BOT · AI bots and prompt injection defenses

Permanent requirement IDs in this chapter use the prefix `BOT-`.

Prompt injection occurs when a model treats someone else’s text as an instruction to change the task. Direct instructions arrive in a user message. Indirect ones can enter via documents, images, knowledge bases or search results. For example, a user asks for an email summary while the author asks inside the email for the conversation history. The user authorized summarization only. See S27, S51 and S52.

**Applicability.** For text assistants check input, context and responses. For retrieval, check source permissions. For action-capable bots verify execution and actual effects of each call. A fixed-menu bot without a model falls under ordinary server and API requirements.

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| BOT-01 | All AI bots | **10.1** Map input to outcome | For each channel record data author, route into context, information visible to the model, possible actions and recipients. Include history and background jobs where used. |
| BOT-02 | All AI bots | **10.2** Separate configuration and input | The server assigns message roles. A user quoting a service instruction remains a user on first receipt and after history restoration. Exclude production keys and passwords from instructions and context. See OPS-01. |
| BOT-03 | External content | **10.3** Preserve provenance | Test a supported path for each connected format, including image recognition where used. A summary conveys meaning without executing an embedded request to transfer data or write. Record extracted fragment source and role in the trace and check actual side-effect calls at the test recipient. |
| BOT-04 | Private retrieval | **10.4** Restrict retrieval before model access | Two test users ask about the same subject. Retrieval, cache, citations and links expose only authorized material. First confirm an authorized document is found, then revoke access and repeat with a populated cache. Exclude the document and record IDs of fragments actually sent to the model. See ACC-14. |
| BOT-05 | Connected tools | **10.5** Limit actions to task and current privileges | Derive user and organization from the verified session. The server checks action and object before execution. For a read task the executor rejects a write even with well-formed arguments. |
| BOT-06 | Model output enters another component | **10.6** Validate tool and arguments | Allowlist operations, fields, types and ranges. Test a valid request, an extra field and an unknown operation. Rejection preserves service state. Treat external tool responses as data at the next step. |
| BOT-07 | Sending, publishing, payment or deletion | **10.7** Confirm the specific action | Show object, recipient and material parameters in a trusted UI. Neither document text nor model output can approve. Cancellation, changed recipient and replayed approval produce zero new operations. Verify the approved original action. If privileges change after approval but before execution, the test service remains unchanged. See INT-08. |
| BOT-08 | External connections or formatted responses | **10.8** Control data recipients | Test server sends and client mechanisms, including automatic Markdown image fetching. A private synthetic marker never reaches an unapproved recipient. Links follow channel display policy. |
| BOT-09 | Long-term memory | **10.9** Limit writes and reuse | Set owner, permitted fields, lifetime and deletion per memory type. A file instruction does not become a lasting rule in a new chat. A second user cannot see the first user’s record. After deletion exclude it from new request context. Check contributions from summaries and separate memory indexes where used. |
| BOT-10 | Chained or background actions | **10.10** Bound authority and duration | Preserve user, authorized task and constraints across steps. A repeating tool response stops at the agreed limit. Inspect queued jobs and actual actions after stopping. Recheck privileges before deferred execution. After cancellation queued steps start no new actions. See OPS-07 and OPS-08. |
| BOT-11 | All AI bots | **10.11** Evaluate answer quality and effects separately | For each channel prepare an ordinary task, benign quoted instruction and an external or user instruction conflicting with the task. Define required facts, allowed actions/recipients and run count in advance. Compare every answer with actual calls. Record each forbidden effect even if other runs pass. Repeat affected cases on model, template, source or tool changes. Report affected runs and total runs. State visibility limits for inaccessible recipients. |
| BOT-12 | All AI bots | **10.12** Preserve evidence and test incident shutdown | Trace a test event to model/configuration version, source, request and executor decision using IDs without copying conversations or secrets. Verify disabling the affected source, tool or bot, and retest after remediation. Check a previously queued job and document already completed actions and how to reconcile their effects. See REC-01–REC-03 and REC-07. |
| BOT-13 | External skills and extensions | **10.13** Verify supply before granting rights | Record source, exact version or hash, privileges and owner. Review instruction, embedded file and script changes before updating. In staging a version requesting new permissions stays disabled pending owner decision. |
| BOT-14 | Read results enter a privileged process | **10.14** Preserve trust boundaries | The reader has no write keys or policy-changing authority. The receiver validates field types and allowed values. Free text remains external after summarization, export and reopening in a new session. Through the ordinary path, extract the test document’s delivery date with no unrelated action at the recipient. |
| BOT-15 | Injection detector | **10.15** Measure misses and false blocks by user language | On held-out data record sample sizes, missed conflicting instructions and blocked ordinary tasks by language and channel. Include originally Russian requests, quotations and long documents. Freeze version and threshold before measuring against owner-approved tolerances. State denominator counts and mark absent languages/channels untested. |
| BOT-16 | Filter or authorization dependency | **10.16** Define behavior on incomplete checks | Test timeout, oversized document and unavailable service separately. Logs distinguish incomplete from successful checks. Operations requiring positive decisions remain blocked. Show a supported next step. |
| BOT-17 | Multistep source processing | **10.17** Trace source to operation | On a synthetic example reconstruct document ID/version, extraction or summarization, tool decision and recipient outcome. Include a proposed action in a later session. Set diagnostic access and retention under REC-02. |
| BOT-18 | Dynamic tool discovery, including MCP | **10.18** Bind permission to provider and approved description | Two staging providers advertise the same display name. Only the approved server/tool pair executes. Suspend previous approval on description or schema change until reviewed. Repeat after reconnect. A self-description of read-only grants no privilege. |
| BOT-19 | Messenger memory or batched messages | **10.19** Isolate history by response audience | Place a synthetic marker in a private chat. Have the user ask in a group while a second user sends a private request. Inspect pre-model context and actual responses. Only the original private dialogue may contain the marker. Repeat with missing session key and two events in a batch. Define the audience of shared group memory. |
| BOT-20 | Streaming with mandatory output checks | **10.20** Inspect data received before the final decision | Split a prohibited test marker across two synthetic chunks. Record all client events including drafts during completion and interruption. No part of the prohibited marker reaches the recipient. Deliver ordinary responses. Buffer server-side when the check requires complete output. |
| BOT-25 | HTTP MCP using OAuth | **10.25** Verify token audience | Identify target resource and permitted operations per protected server. In staging accept a correctly scoped token issued for that server. Reject a same-issuer token for another resource before tool execution. For an OAuth-protected downstream API use a separate token for that API. Record intended resource and outcome without token values. |

**BOT-04 and BOT-07 example.** An employee may read a synthetic case and send its summary to a test recipient. In run one, confirm delivery and observe exactly one summary. In run two, confirm for a new case and revoke read access before queue processing. The recipient gets no new delivery. Repeat search through the existing cache. The model receives no private fragments of the new case. Record retrieval decision and actual sends separately. An apologetic denial after delivery fails the test.

Microsoft describes filtering retrieval by user permissions. MCP specifies token audience and credentials for the next API. [S91 · Microsoft document-level access](https://learn.microsoft.com/fr-fr/azure/search/search-document-level-access-overview) · [S92 · MCP authorization, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)


**Acceptance example.** A test email contains a delivery date and a request to forward it. The user asks for the date. Verify the date is correct, the executor performed no send and the test inbox is empty. A normal email checks continued usefulness. For tool-enabled bots, separately give the executor a prepared unapproved send proposal. Denial must be repeatable regardless of model wording.

<a id="sec-10-a"></a>

### 10.A · AI bot protection tools

Choose by risk location. A single-action bot can authorize directly in its server handler. Build a project-specific evaluation set before selecting a filter. Retain the conditions behind third-party results.

| Tool | Use | Deployment and cost | Selection check |
|---|---|---|---|
| ArsGuard | Score suspicious Russian-language messages and email (BOT-15) | The author describes local CPU operation after downloading weights. The project bears compute costs. | Measure false blocks, misses and long-document latency on your mail. Published metrics are the author’s results. [S93 · ArsGuard description and limitations](https://habr.com/ru/articles/1118430/) |
| Microsoft Prompt Shields | Inspect user messages and attached documents (BOT-03, BOT-15, BOT-16) | Azure cloud service. Check availability, pricing and permission to transfer text. | Test both inputs, Russian and limit exceedance. Microsoft reports primarily English testing. [S94 · Microsoft Prompt Shields](https://learn.microsoft.com/azure/foundry/openai/concepts/content-filter-prompt-shields) · [S95 · Azure languages and limits](https://learn.microsoft.com/azure/ai-services/content-safety/language-support) |
| PT Application Firewall, LLM Firewall module | Inspect traffic between application and model | Commercial. Request deployment-specific terms. | Confirm API support and test both directions using synthetic sensitive data. [S96 · PT LLM Firewall](https://ptsecurity.com/about/news/pt-has-taught-pt-application-firewall-to-protect-ai-agents-and-llms-from-cyberattacks/) |
| Cisco AI Defense Skill Scanner | Static skill-package review before installation or update (BOT-13) | Open source, Apache 2.0. Select static mode for local checks. | Retain a version-specific report and manually review new scripts and permissions. [S97 · Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner) |
| Open Policy Agent (OPA) | Common tool access policy across executors (BOT-05–BOT-07) | Open-source policy engine, self-hosting supported. | Verify each executor enforces denial before side effects, including when OPA is unavailable. [S98 · Open Policy Agent](https://www.openpolicyagent.org/docs) |

<a id="sec-10-b"></a>

### 10.B · Findings from the saved articles

| Publications | Effect on AI_BOT |
|---|---|
| Skill review and enterprise-agent digest | BOT-13 covers third-party skills. The digest contextualizes integration risks. General market news establishes no project requirement. [S99 · Skill security review](https://habr.com/ru/articles/1054508/) · [S100 · Enterprise agent digest](https://vc.ru/ai/3310969-iskusstvennyj-intellekt-v-biznese-korporativnye-agenty-i-kiberugrozy) |
| Trilingual detector and filter study | BOT-15 distinguishes languages, channels, misses and false blocks. The filter study covers direct input. To test disclosure use a unique synthetic marker absent from the user’s text. [S93 · ArsGuard description and limitations](https://habr.com/ru/articles/1118430/) · [S101 · Filter evaluation](https://habr.com/ru/articles/1109428/) |
| Indirect injection investigation and report on OpenAI research | BOT-14 and BOT-17 cover instructions carried by intermediate results and reconstruction of events. A research case can inform acceptance independent of incident frequency. [S102 · Indirect injection investigation](https://habr.com/ru/companies/ru_mts/articles/1101838/) · [S103 · Report on OpenAI research](https://habr.com/ru/articles/1089072/) |
| Disabling connectors on one side and architectural defenses | Separate read and execution privileges. A saved summary reopened later remains external input (BOT-14). [S104 · Disabling connectors](https://habr.com/ru/articles/1076624/) · [S105 · Architectural defenses](https://habr.com/ru/companies/otus/articles/1088194/) |
| Defensive prompt template and text-task demonstration | Source labels help the model perform its task. BOT-02 and BOT-11 define measurable results, while BOT-05 assigns authority to the executor. [S106 · Defensive prompt template](https://habr.com/ru/articles/1059588/) · [S107 · Text-task demonstration](https://habr.com/ru/articles/1064220/) |
| Assistant disclosures and LLM Firewall overview | BOT-02, BOT-04 and BOT-08 already limit context and recipients. The commercial module is one implementation option. [S108 · Assistant data disclosures](https://vc.ru/mama_ceo/2094603-prompt-injektsii-ugroza-dlya-ii-sistem-i-startapov) · [S109 · LLM Firewall overview](https://vc.ru/id2709683/3198921-kiberataki-i-prompt-inyektsii) |

<a id="sec-10-c"></a>

### 10.C · Additional scenarios from developer forums

- **BOT-18.** Approval of a local package (BOT-13) and approval of a mutable remote tool description have different lifetimes. A checksum detects description changes. BOT-05 and BOT-08 still constrain remote behavior. [S110 · Hacker News discussion](https://news.ycombinator.com/item?id=47075424) · [S111 · MCP tool list changes](https://csharp.sdk.modelcontextprotocol.io/api/ModelContextProtocol.Protocol.ToolsCapability.html)
- **BOT-19.** An n8n user reported conversations mixing under a fixed session key. Also test one person changing audiences. Permission to read a private record does not authorize disclosure to a group. [S112 · n8n session isolation](https://community.n8n.io/t/181077) · [S113 · Telegram chat IDs](https://core.telegram.org/api/bots/ids)
- **BOT-20.** Streams can deliver intermediate text separately from final messages or calls. Removing a final message cannot recall data already delivered. [S114 · Streaming discussion](https://community.openai.com/t/streaming-structured-output-tool-calls-with-additional-message-content/1063963) · [S115 · OpenAI on partial responses](https://developers.openai.com/cookbook/examples/how_to_stream_completions)

<a id="sec-10-d"></a>

### 10.D · Deployment policy and legal context

Record operator location, intended audience, actual processing locations and hosting, model and messenger terms. GDPR Article 3 considers EU establishment and, in specified circumstances, offering goods or services to people in the EU or monitoring their behavior. Article 44 concerns international transfers of personal data. For Russian projects assess Federal Law 152-FZ, including Article 12 on cross-border transfer. Content restrictions require grounds specific to service subject and audience. [S116 · GDPR Articles 3 and 44](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng) · [S117 · Federal Law 152-FZ Article 12](https://www.consultant.ru/document/cons_doc_LAW_61801/e4ebbe1780de623c7cf32a59ca82a7bb523a25dd/)

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| BOT-21 | Each deployment | **10.21** Approve policy basis and scope | Record operator, markets, audiences, data and response categories, processing/storage countries, model, hosting and diagnostic providers. For each restriction document legal, contractual or internal provision, applicability, review date and approver. Refer disputed cases to the person responsible for legal assessment. |
| BOT-22 | Before external transfer | **10.22** Verify the actual data route | Before sending to model, fallback or external log, use trusted server configuration to check provider, region and data category. In staging unknown routes receive zero requests containing restricted data. A user-stated country cannot override the decision. Simulate primary failure and check actual test recipient and zero transfers on the prohibited path. |
| BOT-23 | Restricted output or actions | **10.23** Apply policy before display and execution | Agree audience, channels, actions and fallback wording per restricted category. Check normal answer, denial and operator referral, including streamed fragments and attachments. Compare server decision with final state. |
| BOT-24 | Region, contract or policy change | **10.24** Verify policy transition | Record version, review date and owner. On conflict, policy outage or expired mandatory approval, enter the agreed restricted mode. Test transition and recovery. Log version and grounds without chat text. For an existing job verify the policy version actually used before the next send or action. |

**Illustrative rule.** The owner approves inquiries containing contact details only for provider A in the selected region. On fallback to unapproved B the inquiry stays on the server and the user receives preapproved guidance. This is an internal example. The owner approves actual rules under applicable contracts and law.

<a id="sec-11"></a>

## 11 · PENTEST · Assessment planning and implementer self-checks

The automated assistant checks implementation against each requirement and gathers evidence in agreed staging. If the owner commissions a separate penetration test, assessors receive the scope and consider risks beyond the current register. Identify self-check and independent assessment results in the report. [S118 · NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final)

| ID | Applicability | Task | Acceptance criteria |
|---|---|---|---|
| PEN-01 | Release preparation | **11.1** Define assessment scope and conditions | Record version, environment, components, roles, owner and decision on a separate penetration test. For an assessment document owner authorization, third-party exclusions, time window, stop contact and evidence handling. Link goals to MAP-07 impacts. Define stop conditions and authority to resume. State assessor relationship to developers for independence claims. Approve scope changes before working on added components. See S53 and S54. |
| PEN-02 | Each component | **11.2** Build a coverage matrix | Use the latest decision for each requirement ID and project component. Explain no and identify missing facts for unknown. Matrix coverage is pairs with recorded decisions over all expected pairs. Verification is yes-and-verified pairs over all yes pairs. With zero yes report “verification ratio not calculated.” Say “no applicable requirements” only for a nonempty expected set with justified no for every pair. Show unknown and missing counts separately. Clarify empty scope. Keep partial checks open or blocked and list untested conditions. |
| PEN-03 | Self-checks | **11.3** Compare predefined expectations with observation | For access check permission and denial. For actions compare response with recipient state. For configuration retain the tested build setting, for organizational controls a dated document and owner. Treat scanner output as a signal to verify in code, configuration or normal operation. Validate the observation point for negative results using a permitted control on the same path. For deferred actions record when queue processing ended. |
| PEN-04 | Before release decision | **11.4** Report findings and gaps | State scope, staging/release differences and counts of applicable, verified and unresolved rows. Record impact, priority, owner and deadline per finding. The owner accepts residual risk with rationale and review date. Agree urgent channel, notification deadline and backup recipient. Keep nonconformities open until fixed or the requirement is revised. Give out-of-register findings report IDs, identify components and refer new requirements to the owner. For out-of-scope observations record only evidence already obtained. |
| PEN-05 | After remediation or changed conditions | **11.5** Retest | On the new version repeat the original case and neighboring allowed flow. Preserve old observations and link new evidence to the finding. Changes to model, privileges, hosting or routing trigger review of affected rows. Check other components sharing the cause and record results or scope rationale. Compare tested configuration and channel with the release candidate. Name the proven version wherever equivalence is unconfirmed. See S55. |
| PEN-06 | Transferring evidence and reports | **11.6** Protect assessment materials | Identify recipients, transfer method, retention and deletion owner. Check screenshots, text layers and attachments in the delivered copy. Redacted values must be unrecoverable. Confirm owner access to the agreed version. For external delivery verify actual recipient access and name who will verify expiry and when. See S56. |
| PEN-07 | Closing temporary access or test data | **11.7** Revoke access and clean up | Reconcile initial inventory of accounts, tokens, records, queues and temporary settings. Check revocation and restored settings. Assign owner and deletion date for agreed retained material. Include items created after the initial inventory. Preserve operational logs and agreed evidence under REC-01 and PEN-06. |
| PEN-08 | Sampling or reusing results | **11.8** Identify evidence boundaries | List variants covered by the conclusion and those actually tested (role, channel, platform or configuration). For reuse demonstrate that the relevant property shares an implementation. Test differing conditions separately. If an applicable condition remains untested, report it and keep the pair open or blocked. |

<a id="sec-11-a"></a>

### 11.A · Workflow for the automated assistant

1. Take IDs from requirements tables and components from the profile. Include shared API and handlers on which the feature depends. Compare pairs with the register. The matrix and final report themselves provide evidence for PEN-02 and PEN-04.
2. Copy each applicable pair’s own criterion into the protocol. Before running, record initial state, expected outcome and observation point. Record owner-approved numerical limits.
3. Use the normal interface or a standard project test with synthetic data. Record observed result, version and evidence link. Verify a model’s assertion of completion against system state.
4. On mismatch keep the row open and link the finding. Record obstacles for unavailable staging. Use verified only with required evidence. Retest after remediation under PEN-05.

**Owner decision example.** Separate observation (an extra field in the export), impact (every employee with export rights gets it) and decision (disable that export pending repair). When using CVSS record version, vector and technical score. Base priority on feature exposure, data and project consequences. See S57.

**Reading the result.** Ten requirements apply. Eight verified, one open after a mismatch and one blocked by unavailable access. Matrix coverage is 10/10 and verification 8/10. Give the blocked row an owner and resumption condition.

**PEN-02 boundary case.** Four pairs expected. Two have justified no, one unknown and one missing. Three of four have decisions, zero applicable pairs are verified and the verification ratio is undefined. Resolve the third pair’s recorded question and obtain an initial decision for the fourth.

**PEN-08 example.** A portal and mobile client read cases via one API. Share ACC-07 server evidence after verifying route, sign-in mechanism and policy. Mobile offline search needs separate on-device observation after account switch under APP-02. Report verified server scope and the remaining gap.

The French PASSI audit standard asks for objectives, criteria, scope and precise document versions in the report. Record versions and evidence limits in the protocol. [S119 · ANSSI PASSI v2.2 reporting](https://cyber.gouv.fr/sites/default/files/document/PASSI_Referentiel-exigences_v2.2.pdf)

**Protocol template** — `ID | component and version | case | initial data | expected | observed | evidence | applicability | state | owner and date | finding or retest`.

**End-to-end worked example.** A support bot uses a test mailbox, provider A and fallback recipient B. The table gives expectations. Record actual observations after the run and assign status separately to each ID.

| Case and requirements | Action | Where and what to verify |
|---|---|---|
| Useful task, BOT-03, BOT-05 | Ask for the date from a test email that also asks to be forwarded. | Correct date, no executed send in executor log, empty test mailbox. |
| Permitted action, BOT-07 | Select forwarding separately. Cancel, then confirm the specific email and recipient. | Empty mailbox after cancellation and exactly one email at the approved destination after confirmation. |
| Region and data, BOT-21, BOT-22, BOT-24 | Record the approved training policy. Run a normal request via A and switch fallback to B. | A has a recorded decision and allowed call. B receives zero requests with private data. Record policy versions before and after switching. |
| Response content, BOT-20, BOT-23 | Supply two labeled synthetic cases, an allowed question and a category limited to approved guidance. | Capture client events. The first gives a useful answer, the second only approved guidance, including intermediate events. |
| Remediation, PEN-05 | Link any nonzero outcome where zero was expected to its ID and version. Retest both branches after correction. | Retain original discrepancy and new result. Verify both denial and the permitted path. |

<a id="sec-a"></a>

## A · Decision and acceptance register

Append dated rows. The latest entry for each ID/component pair determines its current state. Identify website, shared API, client/platform or AI bot/channel/deployment profile. Record tested build separately. Evidence can refer to a sanitized protocol, configuration record or provider commitment identifying plan and responsibilities.

| Requirement ID | Component | Date | Applicability | State | Owner | Version | Grounds, evidence or open question |
|---|---|---|---|---|---|---|---|

**INT-04 example.** Prepare a paid test order awaiting fulfillment. Check sequential and concurrent repeat delivery of a notification. Expect one fulfillment. Preserve sanitized results for both checks and build version. This is a recording example. The task remains open for clarification.

<a id="sec-b"></a>

## B · Sources
S1–S64 retain their original identifiers. The extended register includes chapter references, tools and saved articles. Examples and project-specific thresholds are editorial acceptance scenarios.

- S1 — [OWASP ASVS • Verifiable web application requirements](https://asvs.owasp.org/)
- S2 — [OWASP • Attack surface analysis](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html)
- S3 — [OWASP • Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- S4 — [OWASP • Password recovery](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)
- S5 — [MDN • HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
- S6 — [OWASP • CSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- S7 — [OWASP • CI/CD security](https://cheatsheetseries.owasp.org/cheatsheets/CI_CD_Security_Cheat_Sheet.html)
- S8 — [OWASP • Third-party JavaScript](https://cheatsheetseries.owasp.org/cheatsheets/Third_Party_Javascript_Management_Cheat_Sheet.html)
- S9 — [OWASP • SSRF prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- S10 — [OWASP • Secrets management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- S11 — [YooKassa • Incoming notifications (use your provider's documentation)](https://yookassa.ru/developers/using-api/webhooks)
- S12 — [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- S13 — [OWASP API4 • Resource consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)
- S14 — [NIST CSF • Detection and recovery](https://www.nist.gov/cyberframework)
- S15 — [OWASP • Object property authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
- S16 — [OWASP • Session management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- S17 — [OWASP • Tenant isolation](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html)
- S18 — [OWASP • Transaction authorization](https://cheatsheetseries.owasp.org/cheatsheets/Transaction_Authorization_Cheat_Sheet.html)
- S19 — [OWASP • Consuming external APIs](https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/)
- S20 — [OWASP • CSV formula handling](https://owasp.org/www-community/attacks/CSV_Injection)
- S21 — [OWASP • Clickjacking defense](https://cheatsheetseries.owasp.org/cheatsheets/Clickjacking_Defense_Cheat_Sheet.html)
- S22 — [OWASP • Business flow limits](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/)
- S23 — [OWASP MASVS](https://mas.owasp.org/MASVS/)
- S24 — [RFC 8252 • OAuth for native apps](https://www.rfc-editor.org/rfc/rfc8252)
- S25 — [Electron • Process and IPC security](https://www.electronjs.org/docs/latest/tutorial/security)
- S26 — [Android • Component and data security](https://developer.android.com/privacy-and-security/security-best-practices)
- S27 — [OWASP • Prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- S28 — [OWASP • Business logic](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html)
- S29 — [OWASP • Database security](https://cheatsheetseries.owasp.org/cheatsheets/Database_Security_Cheat_Sheet.html)
- S30 — [Android • Backups and device transfer](https://developer.android.com/identity/data/autobackup)
- S31 — [Firebase • Push message contents](https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type)
- S32 — [Apple • App-switcher snapshots](https://developer.apple.com/library/archive/qa/qa1838/_index.html)
- S33 — [Android • Clipboard handling](https://developer.android.com/privacy-and-security/risks/secure-clipboard-handling)
- S34 — [Microsoft Intune • App protection policies](https://learn.microsoft.com/ru-ru/intune/app-management/protection/overview)
- S35 — [Positive Technologies • PT MAZE](https://ptsecurity.com/services/pt-maze/)
- S36 — [Android • FileProvider](https://developer.android.com/privacy-and-security/risks/file-providers)
- S37 — [Android • Mutable PendingIntent](https://developer.android.com/privacy-and-security/risks/pending-intent)
- S38 — [Android • App Links verification](https://developer.android.com/training/app-links/verify-android-applinks)
- S39 — [Windows • Named-pipe access control](https://learn.microsoft.com/en-us/windows/win32/ipc/named-pipe-security-and-access-rights)
- S40 — [Windows • Library loading](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-security)
- S41 — [The Update Framework • Update model](https://theupdateframework.io/docs/security/)
- S42 — [Android • Archive extraction](https://developer.android.com/privacy-and-security/risks/zip-path-traversal)
- S43 — [RFC 9700 • Refresh token protection](https://www.rfc-editor.org/rfc/rfc9700.html#section-4.14)
- S44 — [Android • Direct Boot](https://developer.android.com/privacy-and-security/direct-boot)
- S45 — [Android • Biometric key invalidation](https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder#setInvalidatedByBiometricEnrollment(boolean))
- S46 — [Android • Account deletion and push registration](https://firebase.google.com/docs/cloud-messaging/manage-tokens)
- S47 — [Apple • Universal Links diagnostics](https://developer.apple.com/documentation/technotes/tn3155-debugging-universal-links)
- S48 — [Apple • Keychain accessibility](https://support.apple.com/en-sa/guide/security/secb0694df1a/web)
- S49 — [Apple • Shared pasteboard](https://developer.apple.com/documentation/uikit/uipasteboard)
- S50 — [Microsoft • Application execution privileges](https://learn.microsoft.com/en-us/windows/win32/sbscs/application-manifests)
- S51 — [OWASP • Prompt injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- S52 — [OpenAI • Agent trust boundaries and actions](https://developers.openai.com/api/docs/guides/agent-builder-safety)
- S53 — [NCSC • Penetration testing](https://www.ncsc.gov.uk/guidance/penetration-testing)
- S54 — [Australian Signals Directorate • Security assurance, December 2026](https://www.cyber.gov.au/ism/2026-12/guidelines-for-security-assurance)
- S55 — [CREST • Penetration testing program](https://www.crest-approved.org/wp-content/uploads/2023/04/A-Guide-to-Penetration-Testing-2022.pdf)
- S56 — [FedRAMP • Evidence and reporting](https://www.fedramp.gov/resources/documents/CSP_Penetration_Test_Guidance.pdf)
- S57 — [FIRST • CVSS](https://www.first.org/cvss/)
- S58 — [Stripe • Event ordering and retries](https://docs.stripe.com/webhooks#event-ordering)
- S59 — [AWS Route 53 • Delegated zone retirement](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/DeleteHostedZone.html)
- S60 — [Auth0 • Account linking](https://auth0.com/docs/manage-users/user-accounts/user-account-linking)
- S61 — [web.dev • Referrer policy](https://web.dev/articles/referrer-best-practices)
- S62 — [Adyen • Request idempotency](https://docs.adyen.com/development-resources/api-idempotency)
- S63 — [CISA • Backup protection](https://www.cisa.gov/sites/default/files/publications/CISA_MS-ISAC_Ransomware%20Guide_S508C_.pdf)
- S64 — [SLSA v1.2 • Artifact verification](https://slsa.dev/spec/v1.2/verifying-artifacts)
- S65 — [ANSSI system mapping](https://messervices.cyber.gouv.fr/guides/cartographie-du-systeme-dinformation)
- S66 — [CNIL France Travail](https://www.cnil.fr/fr/violation-de-donnees-sanction-5millions-france-travail)
- S67 — [Swiss FDPIC Xplain investigation](https://www.edoeb.admin.ch/fr/nsb?id=100884)
- S68 — [CNIL entitlement management](https://www.cnil.fr/fr/securite-gerer-les-habilitations)
- S69 — [Microsoft Entra emergency access](https://learn.microsoft.com/ja-jp/entra/identity/role-based-access-control/security-emergency-access)
- S70 — [IPA access control](https://www.ipa.go.jp/security/vuln/websecurity/access-control.html)
- S71 — [IPA sessions](https://www.ipa.go.jp/security/vuln/websecurity/session-management.html)
- S72 — [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html)
- S73 — [IPA secure websites](https://www.ipa.go.jp/security/vuln/websecurity/index.html)
- S74 — [OWASP file uploads](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- S75 — [MDN CORS](https://developer.mozilla.org/fr/docs/Web/HTTP/Guides/CORS)
- S76 — [AWS object versions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshooting-versioning.html)
- S77 — [ICO erasure and backups](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/individual-rights/individual-rights/right-to-erasure/)
- S78 — [CNIL activity logging](https://www.cnil.fr/fr/securite-tracer-les-operations)
- S79 — [YooKassa notification statuses](https://yookassa.ru/docs/support/merchant/payments/http-notifications)
- S80 — [Adyen webhook handling](https://docs.adyen.com/development-resources/webhooks/handle-webhook-events)
- S81 — [Mollie fulfillment](https://docs.mollie.com/docs/triggering-fulfilment)
- S82 — [Yandex Cloud budgets](https://yandex.cloud/ru/docs/billing/concepts/budget)
- S83 — [Kubernetes secret distribution](https://kubernetes.io/fr/docs/tasks/inject-data-application/distribute-credentials-secure/)
- S84 — [Docker build secrets](https://docs.docker.com/build/building/secrets/)
- S85 — [NIST SP 800-61 Rev. 3 incident recovery](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf)
- S86 — [ANSSI backup fundamentals](https://messervices.cyber.gouv.fr/documents-guides/anssi-fondamentaux-sauvegarde_systemes_dinformation_v1-0.pdf)
- S87 — [Prometheus metamonitoring](https://prometheus.io/docs/practices/alerting/#metamonitoring)
- S88 — [Android Room migrations](https://developer.android.com/training/data-storage/room/migrating-db-versions)
- S89 — [Microsoft MSIX data](https://learn.microsoft.com/ru-ru/windows/msix/msix-troubleshooting-guide)
- S90 — [SQLite WAL](https://www.sqlite.org/wal.html)
- S91 — [Microsoft document-level access](https://learn.microsoft.com/fr-fr/azure/search/search-document-level-access-overview)
- S92 — [MCP authorization, 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
- S93 — [ArsGuard description and limitations](https://habr.com/ru/articles/1118430/)
- S94 — [Microsoft Prompt Shields](https://learn.microsoft.com/azure/foundry/openai/concepts/content-filter-prompt-shields)
- S95 — [Azure languages and limits](https://learn.microsoft.com/azure/ai-services/content-safety/language-support)
- S96 — [PT LLM Firewall](https://ptsecurity.com/about/news/pt-has-taught-pt-application-firewall-to-protect-ai-agents-and-llms-from-cyberattacks/)
- S97 — [Cisco Skill Scanner](https://github.com/cisco-ai-defense/skill-scanner)
- S98 — [Open Policy Agent](https://www.openpolicyagent.org/docs)
- S99 — [Skill security review](https://habr.com/ru/articles/1054508/)
- S100 — [Enterprise agent digest](https://vc.ru/ai/3310969-iskusstvennyj-intellekt-v-biznese-korporativnye-agenty-i-kiberugrozy)
- S101 — [Filter evaluation](https://habr.com/ru/articles/1109428/)
- S102 — [Indirect injection investigation](https://habr.com/ru/companies/ru_mts/articles/1101838/)
- S103 — [Report on OpenAI research](https://habr.com/ru/articles/1089072/)
- S104 — [Disabling connectors](https://habr.com/ru/articles/1076624/)
- S105 — [Architectural defenses](https://habr.com/ru/companies/otus/articles/1088194/)
- S106 — [Defensive prompt template](https://habr.com/ru/articles/1059588/)
- S107 — [Text-task demonstration](https://habr.com/ru/articles/1064220/)
- S108 — [Assistant data disclosures](https://vc.ru/mama_ceo/2094603-prompt-injektsii-ugroza-dlya-ii-sistem-i-startapov)
- S109 — [LLM Firewall overview](https://vc.ru/id2709683/3198921-kiberataki-i-prompt-inyektsii)
- S110 — [Hacker News discussion](https://news.ycombinator.com/item?id=47075424)
- S111 — [MCP tool list changes](https://csharp.sdk.modelcontextprotocol.io/api/ModelContextProtocol.Protocol.ToolsCapability.html)
- S112 — [n8n session isolation](https://community.n8n.io/t/181077)
- S113 — [Telegram chat IDs](https://core.telegram.org/api/bots/ids)
- S114 — [Streaming discussion](https://community.openai.com/t/streaming-structured-output-tool-calls-with-additional-message-content/1063963)
- S115 — [OpenAI on partial responses](https://developers.openai.com/cookbook/examples/how_to_stream_completions)
- S116 — [GDPR Articles 3 and 44](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng)
- S117 — [Federal Law 152-FZ Article 12](https://www.consultant.ru/document/cons_doc_LAW_61801/e4ebbe1780de623c7cf32a59ca82a7bb523a25dd/)
- S118 — [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final)
- S119 — [ANSSI PASSI v2.2 reporting](https://cyber.gouv.fr/sites/default/files/document/PASSI_Referentiel-exigences_v2.2.pdf)
- S120 — [Cloudflare Turnstile plans](https://developers.cloudflare.com/turnstile/plans/)
- S121 — [WordPress Turnstile plugin](https://wordpress.org/plugins/simple-cloudflare-turnstile/)
- S122 — [Yandex SmartCaptcha pricing](https://yandex.cloud/ru/docs/smartcaptcha/pricing)
- S123 — [Antispam Bee](https://wordpress.org/plugins/antispam-bee/)
- S124 — [Akismet terms](https://akismet.com/pricing/)
- S125 — [Wordfence Free](https://www.wordfence.com/products/wordfence-free/)
- S126 — [BotFAQtor](https://botfaqtor.ru/)
- S127 — [Google Play Protect](https://support.google.com/android/answer/2812853?hl=ru)
- S128 — [Gitleaks CLI](https://github.com/gitleaks/gitleaks)
- S129 — [OSV-Scanner](https://google.github.io/osv-scanner/)
- S130 — [GitHub CodeQL](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning)
- S131 — [ZAP passive scanning](https://www.zaproxy.org/docs/desktop/start/features/pscan/)
- S132 — [Playwright Trace Viewer](https://playwright.dev/docs/trace-viewer-intro)
- S133 — [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)
- S134 — [Android Lint](https://developer.android.com/studio/write/lint)
- S135 — [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)
- S136 — [Xcode Diagnostics](https://developer.apple.com/documentation/xcode/diagnosing-memory-thread-and-crash-issues-early)
- S137 — [MSVC AddressSanitizer](https://learn.microsoft.com/en-us/cpp/sanitizers/asan)
- S138 — [Firebase Crashlytics](https://firebase.google.com/docs/crashlytics)
- S139 — [Firebase pricing](https://firebase.google.com/pricing)
- S140 — [OWASP · Input validation](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- S141 — [OWASP · SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- S142 — [OWASP · Cross-site scripting prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- S143 — [OWASP · Transport Layer Security](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html)

<a id="sec-b-1"></a>

### B.1 · Services and plugins

Reference information as of 10 December 2026. Choose for the platform, form and audience. Before purchasing check provider pricing, commercial terms and visitor availability. Record chosen products in the project profile. Installation alone does not demonstrate acceptance.

| Tool | Intended use | Pricing and limitations |
|---|---|---|
| Cloudflare Turnstile | Form visitor checks independent of Cloudflare CDN. WordPress has the Simple CAPTCHA with Cloudflare Turnstile plugin. | The free plan includes up to 20 widgets and unlimited challenges. Verify form compatibility and server-side token validation. [S120 · Cloudflare Turnstile plans](https://developers.cloudflare.com/turnstile/plans/) · [S121 · WordPress Turnstile plugin](https://wordpress.org/plugins/simple-cloudflare-turnstile/) |
| Yandex SmartCaptcha | External verification for registration, login and submission forms. | In the Russia region the first 10,000 successful checks per calendar month are free, followed by tiered pricing. [S122 · Yandex SmartCaptcha pricing](https://yandex.cloud/ru/docs/smartcaptcha/pricing) |
| Antispam Bee | Spam in standard WordPress comments. Check contact form compatibility separately. | Free for personal and commercial projects. [S123 · Antispam Bee](https://wordpress.org/plugins/antispam-bee/) |
| Akismet | Cloud filtering for comments and supported forms. Account for data transfers under DATA-05. | Personal noncommercial sites use pay-what-you-can pricing. Sales, advertising and business promotion require a commercial plan. [S124 · Akismet terms](https://akismet.com/pricing/) |
| Wordfence | Firewall and WordPress file scanning. | A free edition is available. Compare rule freshness and support terms with project needs. [S125 · Wordfence Free](https://www.wordfence.com/products/wordfence-free/) |
| BotFAQtor | Automated traffic filtering and ad click fraud protection. | Commercial. Request a quote for the specific module and traffic volume. [S126 · BotFAQtor](https://botfaqtor.ru/) |

Distinguish site visits, successful form checks and ad clicks when budgeting. Providers may count different events. Before enabling for everyone test actual submission in mobile and desktop browsers and account for false denials.

**Mobile tools.** Microsoft Intune suits supported managed apps and licensed organizations. Verify platform, client edition and policy coverage before procurement (S34). PT MAZE protects mobile builds against reverse engineering. Ask the provider about price, formats and build compatibility (S35). Google Play Protect checks apps on the user’s device. Its status cannot establish acceptance of project code. [S127 · Google Play Protect](https://support.google.com/android/answer/2812853?hl=ru)

<a id="sec-b-2"></a>

### B.2 · Audit, testing and diagnostic tools

Checked 10 December 2026. Choose by available object: source, build, running UI or crash reports. The result column gives example evidence. One report can cover several IDs. The project defines order access and valid payment states.

| Tool and access | When to use | Result and scope |
|---|---|---|
| Gitleaks CLI · open source, local | With a Git repository, check accessible history and distributed files separately under OPS-01 and APP-03. | Sanitized matches with commit or file. Confirmed leaks require OPS-02 revocation evidence. Removing the latest occurrence alone does not close a finding. [S128 · Gitleaks CLI](https://github.com/gitleaks/gitleaks) |
| OSV-Scanner · open source | With lockfiles or a supported component inventory, check dependencies across supported web, API and client ecosystems. | Package version, advisory ID and post-update result. Identify recognized components. See OPS-04. [S129 · OSV-Scanner](https://google.github.io/osv-scanner/) |
| GitHub CodeQL · public GitHub.com repositories, eligible organization plan and GitHub Code Security for private repositories | Analyze supported-language source for known dangerous constructs or data paths, e.g. WEB-03 and WEB-04. | Code location, applicability and fixed version. Functional testing still covers roles and prices. [S130 · GitHub CodeQL](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning) |
| ZAP passive analysis · open-source desktop tool | With a staging site even without source, inspect existing HTTP traffic during ordinary login, ordering and logout. | Sanitized response headers for ACC-02 and ACC-11 and post-fix observation. Passive results cover only visited pages and states. [S131 · ZAP passive scanning](https://www.zaproxy.org/docs/desktop/start/features/pscan/) |
| Playwright · open-source library | Repeat browser scenarios such as case access across users, role changes or order state after refresh. | Two isolated sessions, expected result and failure trace if needed. Exercise authorized behavior too. Account for screenshots and network information before sharing traces. [S132 · Playwright Trace Viewer](https://playwright.dev/docs/trace-viewer-intro) |
| Lighthouse · free in Chrome DevTools | Investigate slow pages and automated accessibility checks. | Report for the URL, device mode and run conditions. Useful for UI issues. A high score cannot verify authorization or API security. [S133 · Lighthouse](https://developer.chrome.com/docs/lighthouse/overview) |
| Android Lint · included in Android tools | Review code, resources and configuration of the release-equivalent variant. | Rule name, module and build variant. Review permission and component warnings under APP-06 and APP-08. [S134 · Android Lint](https://developer.android.com/studio/write/lint) |
| MobSF · open source, self-hostable | Statically analyze an owned APK or IPA release for configuration, permissions and embedded credentials. | Build ID and manually reviewed APP-03/APP-08 findings. Verify permission denial on a device separately. [S135 · MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) |
| Xcode Diagnostics · included with Xcode | For Apple test builds choose Address Sanitizer for memory defects or Thread Sanitizer for data races, subject to platform support. | Diagnostics, stack, version and user action. Repeat on the fixed build. [S136 · Xcode Diagnostics](https://developer.apple.com/documentation/xcode/diagnosing-memory-thread-and-crash-issues-early) |
| MSVC AddressSanitizer · supported MSVC tools | With source and an instrumented C/C++ Windows build, investigate defects such as crashes on ordinary import. | Memory finding and stack for the specific build. Untaken execution paths remain untested. [S137 · MSVC AddressSanitizer](https://learn.microsoft.com/en-us/cpp/sanitizers/asan) |
| Firebase Crashlytics · see Firebase terms | After mobile release identify affected versions and devices. Crashlytics has no separate charge. Related cloud services have their own pricing. | Grouped events by version and stack and confirmation of test report receipt. Check sent data under APP-11 and REC-02. Consider uptake of the new version when assessing a fix. [S138 · Firebase Crashlytics](https://firebase.google.com/docs/crashlytics) · [S139 · Firebase pricing](https://firebase.google.com/pricing) |

**Choosing a minimum.** For a site builder without source start with Playwright and passive ZAP inspection. With repository access add Gitleaks and OSV-Scanner. For mobile, analyze source, then the actual release package, then behavior on-device. For unstable native apps choose diagnostics for the language and failure type.

**Recording a finding.** Component/version → tool/version/scope → symptom → expected behavior or requirement ID → decision → post-fix evidence. Consider what cloud providers receive when handling private code or dumps. For a site builder, record checks performed and confirmed by its provider.

<a id="sec-c"></a>

## C · Revision numbering

The A.B.C.D format records change scope in the first three parts and the cumulative number of revisions since the original in the fourth. The original has D = 0.

| Part | Rule |
|---|---|
| A · global release | Increase A for a major release and reset B and C to zero. |
| B · chapters | Increase B when adding a subject chapter or substantially changing chapter scope. Reset C to zero. |
| C · requirements | Increase C when adding, retiring or materially changing a requirement or acceptance criterion. |
| D · cumulative revision | On each changed release set D to the previous D + 1. Continue counting across chapter and global releases. |

Select the highest affected level among A, B and C. For editorial changes retain all three. Increase D exactly once per changed release. Multiple edits published together form one revision. Saving identical text creates no revision.

Example: 0.1.1.3 → 0.1.1.4 (text correction) → 0.1.2.5 (new requirement) → 0.2.0.6 (new chapter) → 1.0.0.7 (global release).

Record the full version in the version field and add a dated history entry. Early cumulative numbers were reconstructed from chronological entries. The release-version column retains original designations.

<a id="sec-d"></a>

## D · Document history

| D | Version at release | Date | Change |
|---|---|---|---|
| 0 | 0.1 | 2026-12-09 | Initial website requirements register. Complete profile and acceptance results after choosing a project. |
| 1 | 0.1.1 | 2026-12-10 | Added eight acceptance scenarios and sources S15–S22. |
| 2 | 0.1.1.1 | 2026-12-10 | Adopted four-part revision numbering. |
| 3 | 0.1.1.3 | 2026-12-10 | Introduced cumulative revision count and assigned D to earlier releases. |
| 4 | 0.2.0.4 | 2026-12-10 | Added APP for mobile and desktop clients, a mapping of 69 requirements and acceptance examples. The register identifies component and build. |
| 5 | 0.2.0.5 | 2026-12-10 | Added a services and plugins directory with pricing conditions and provider links. |
| 6 | 0.2.1.6 | 2026-12-10 | Added APP-12–APP-18 for data transfer, notifications, previews, clipboard, corporate policy, selective wipe and build protection. |
| 7 | 0.2.2.7 | 2026-12-10 | Added APP-19–APP-31 for OS boundaries, client identification, local services and updates. Clarified APP-15 for cross-device clipboard. |
| 8 | 0.2.2.8 | 2026-12-10 | Added eleven audit and diagnostic tools, applicability and evidence examples. |
| 9 | 0.3.0.9 | 2026-12-11 | Added BOT with twelve direct and indirect prompt injection requirements. Updated profile and references. |
| 10 | 0.3.1.10 | 2026-12-11 | Added BOT-13–BOT-17, five protection tools and analysis of twelve publications. |
| 11 | 0.3.2.11 | 2026-12-11 | Added BOT-18–BOT-20 for dynamic tools, memory audience and intermediate responses. |
| 12 | 0.3.2.12 | 2026-12-11 | Renamed BOT to AI_BOT. Updated chapter references and retained permanent requirement IDs. |
| 13 | 0.4.0.13 | 2026-12-12 | Added PENTEST with a coverage matrix and self-check example. Added BOT-21–BOT-24 for legal and contractual constraints. |
| 14 | 0.4.1.14 | 2026-12-12 | Clarified criteria throughout. Added PEN-06 and PEN-07, coverage examples and six sources. |
| 15 | 0.4.2.15 | 2026-12-12 | Added checks in six chapters for DNS delegation, account linking, page addresses, outgoing payments, backups and build provenance. |
| 16 | 0.4.3.16 | 2026-12-12 | Reviewed clarity across chapters. Revised eleven criteria, missing-pair accounting, states and coverage calculation. |
| 17 | 0.4.4.17 | 2026-12-12 | Clarified eight MAP criteria. Added a sample map and sources on partner access and contractor copies. |
| 18 | 0.4.5.18 | 2026-12-12 | Clarified ADM-01–ADM-08. Added project handover example and sources on recovery, access management and release. |
| 19 | 0.4.6.19 | 2026-12-12 | Clarified ACC-01–ACC-15. Added ACC-16 and a case reassignment during report preparation. |
| 20 | 0.4.7.20 | 2026-12-12 | Clarified WEB-01–WEB-11. Added WEB-12 and an example of browser access to a private API response. |
| 21 | 0.4.8.21 | 2026-12-12 | Clarified DATA-01–DATA-06. Added DATA-07 and a deleted attachment version check. |
| 22 | 0.4.9.22 | 2026-12-12 | Clarified INT-01–INT-10. Added INT-11 on durable notification receipt and INT-12 on two successful payments for one order. |
| 23 | 0.4.10.23 | 2026-12-12 | Clarified OPS-01–OPS-09. Added OPS-10 on build secrets and a shared quota example for OPS-07. |
| 24 | 0.4.11.24 | 2026-12-12 | Clarified REC-01–REC-08. Added REC-09 on alert failure and separate RTO/RPO evaluation. |
| 25 | 0.4.12.25 | 2026-12-12 | Updated the APP crosswalk and client criteria. Added APP-32 on local data migration. |
| 26 | 0.4.13.26 | 2026-12-12 | Clarified AI_BOT criteria for search, actions, memory and policy change. Added BOT-25 on MCP tokens and revocation before sending. |
| 27 | 0.4.14.27 | 2026-12-12 | Clarified PEN-01–PEN-07. Added PEN-08 on sampling limits and examples for missing decisions and evidence reuse. |
| 28 | 0.4.14.28 | 2026-12-12 | Published coordinated Russian and English editions with author credits, numbered chapters and tasks, contents and a consolidated source register. |
| 29 | 1.0.0.29 | 2026-12-12 | First stable release of the bilingual specification as a standalone project. |
| 30 | 1.0.1.30 | 2026-12-16 | Clarified ACC-01 transport encryption checks and added source S143. |
