# Swiss Federal Act on Data Protection (revised FADP / nLPD) (Swiss nLPD)

- Scope id: `swiss-nlpd` (regulation)
- Jurisdiction: Switzerland (extraterritorial via Art. 3 for processing affecting CH)
- Version: SR 235.1 (revFADP / nLPD, in force 2023-09-01) (2023-09-01)
- Official text: https://www.fedlex.admin.ch/eli/cc/2022/491/en
- Requirements: 28 (5 implemented, 1 configurable, 16 facilitated, 6 out-of-scope)
- Browse: https://pryv.github.io/compliance-matrix/#/scope/swiss-nlpd

## Swiss nLPD Art.5: Definitions

Coverage: facilitated · effort saved: medium · mode: primitive · draft

Requirement: Defines key terms, including personal data, sensitive personal data,
processing, controller, processor. Sensitive personal data under
revFADP is broader than GDPR Art. 9, includes social-assistance
measures and administrative or criminal proceedings + sanctions.

**What Pryv does for you**

The same primitive
mapping that handles GDPR Art. 4 carries here (event = personal
data, access = consent / authorization, etc.). The Swiss-
specific item is the broader "sensitive personal data"
category: implementer responsibility to design the stream
layout so social-assistance / administrative-proceeding data
sit on streams permissioned at the heightened-protection scope
you apply to it.

**Detail**

Practical Pryv pattern: dedicate stream subtrees per sensitive-
data category (e.g., `health/`, `social-assistance/`,
`criminal-record/`), and grant accesses with `permissions[]`
restricted to the smallest necessary subtree. Sensitive-data
classification of a category is a written editorial decision,
Pryv carries the classification but doesn't assign it.

**Evidence**

- derives from: gdpr.Art.4
- primitives: event, stream, system-streams, clientData

## Swiss nLPD Art.6: Principles

Coverage: implemented · effort saved: high · draft

Requirement: Processing must be lawful, in good faith and proportionate.
Personal data may only be collected for a specific purpose
recognisable to the data subject; data accuracy must be ensured;
data destroyed or anonymised when no longer needed. Where consent
is required it must be voluntary and informed, and explicit for
sensitive personal data and high-risk profiling.

**What Pryv does for you**

Same Pryv contributions as GDPR Art. 5: permissions enforce
purpose-limitation technically; audit + access versioning give
the accountability artefact; events.update addresses accuracy
(keeping the prior value only with
`versioning.forceKeepHistory: true`, off by default). The Swiss-specific "recognisability" criterion
(purpose recognisable to the subject at collection) maps to the
consent UX layer, where the purpose written into
`access.clientData.purpose` should be the same purpose presented
to the subject.

**Detail**

Storage limitation: revFADP Art. 6 para. 4 requires data to be
destroyed or anonymised as soon as they are no longer needed for
the purpose (the GDPR Art. 5(1)(e) equivalent). The configurable
erasure mechanics from `gdpr.Art.17` apply equivalently; the
subject's own deletion claim is under Art. 32 para. 2 lit. c.

**Evidence**

- tests: GLHP, UZEV, AA01
- derives from: gdpr.Art.5
- primitives: access, permissions, clientData, audit

## Swiss nLPD Art.7: Data protection by design and data protection by default

Coverage: facilitated · effort saved: high · mode: infrastructure · draft

Requirement: Controller must arrange the processing, technically and
organisationally, so that the data protection rules (in particular
the Art. 6 principles) are respected, from the planning stage;
measures must be appropriate to the state of the art, the nature
and extent of the processing and the risk. Para. 3: suitable
default settings must limit processing to the minimum required for
the purpose, unless the data subject specifies otherwise.

**What Pryv does for you**

Pryv's architecture is
designed to satisfy Art. 7's "from planning through
implementation" directive, per-user storage isolation, stream-
scoped permissions, separate personal/app/shared access types,
system streams for privileged data, audit-by-default. What
stays on the implementer is the per-deployment default
configuration (token scopes minted, retention chosen, notice
shown at registration).

**Detail**

Same principle as GDPR Art.25, which this row derives from. The
architectural commitments and the catalogue of Pryv defaults are
in `context/privacy-by-design-and-default.md`.

**By default (para. 3).** Pryv defaults lean privacy-protective
by construction: smallest-permission default is "none"; system
streams isolate privileged data; per-user storage isolates
subjects. The operator's deployment-time choices (token-scope
defaults, retention policy, MFA-on) determine whether the
by-default posture is fully exercised.

**Evidence**

- derives from: gdpr.Art.25
- primitives: access, permissions, stream, system-streams
- context notes: privacy-by-design-and-default

## Swiss nLPD Art.8: Data security

Coverage: facilitated · effort saved: high · mode: infrastructure · draft

Requirement: Controller and processor must guarantee a level of data security
appropriate to the risk through suitable technical and
organisational measures, so that breaches of data security can be
avoided. The Federal Council issues the minimum requirements (Data
Protection Ordinance, DPO, SR 235.11).

**What Pryv does for you**

Pryv contributes the
same multi-aspect technical baseline as for GDPR Art. 32: TLS
in transit (letsEncrypt-integration); operator-side at-rest
encryption; AES-256-GCM for at-rest operator secrets; stream-
scoped permissions; MFA; multi-core HA via rqlite;
`bin/backup.js` restoration. The DPO minimum-requirements
detailing remains the operator's compliance verification work.

**Evidence**

- derives from: gdpr.Art.32
- primitives: permissions, system-streams, letsEncrypt-integration, multi-core-mTLS, encryption-at-rest-secrets, backup-restore, MFA, data-residency

## Swiss nLPD Art.19: Duty to provide information when collecting personal data

Coverage: facilitated · effort saved: medium · mode: storage · draft

Requirement: Controller must inform the data subject appropriately of any
collection of personal data (whether from the subject or from a
third party); the information must include at least the
controller's identity and contact details, the processing purpose
and the recipients. Para. 3: when the data is not collected from
the subject, also the categories of data processed. Para. 4: when
data is disclosed abroad, the State or international body and the
Art. 16 para. 2 guarantees or the Art. 17 exception relied on.
Para. 5: for indirect collection, within one month at the latest.

**What Pryv does for you**

Same mapping as GDPR
Art. 13/14: notice text lives in
`access.clientData.privacy_notice` (or a dedicated `consent/*`
event when CMC is in play), kept with every previous version on
the access (on an event, only with
`versioning.forceKeepHistory: true`). The customer-
facing `app-web-auth3` template is the surface where the notice
is typically shown. Pryv records what you presented;
presentation itself is your editorial responsibility.

**Detail**

revFADP Art. 19 unifies the GDPR Art. 13 (direct collection) and
Art. 14 (indirect collection) into a single information duty.
The Pryv artefact set is the same, `access.clientData` +
provenance metadata on event.clientData when data didn't come
from the subject directly.

The additional disclosures (paras. 3-5) are stored alongside the
baseline notice in `access.clientData.privacy_notice` (or as
additional `consent/notice` events for clarity). The
disclosure-abroad element ties to Art. 16 / Art. 17; the duty to
inform of an automated individual decision is Art. 21.

**Evidence**

- derives from: gdpr.Art.13, gdpr.Art.14
- primitives: access, clientData, app-web-auth3, event

## Swiss nLPD Art.21: Duty to provide information in the case of an automated individual decision

Coverage: facilitated · effort saved: low · mode: evidence · draft

Requirement: Controller must inform the data subject of any decision based
exclusively on automated processing that has a legal consequence
for or a considerable adverse effect on the subject; on request the
subject may express their point of view and ask for a review by a
natural person. Exceptions: decision directly connected with a
contract and the request granted, or explicit consent.

**What Pryv does for you**

Automated decisioning is the
implementer's application logic, not Pryv's. What Pryv
contributes: the audit log lets you record when automated-
decision processing ran and on which input data, and `events`
are the carrier for the subject's expressed view (e.g., a
`decision/objection` event on a designated stream).

**Evidence**

- derives from: gdpr.Art.22
- primitives: audit, event, access

## Swiss nLPD Art.22: Data protection impact assessment

Coverage: facilitated · effort saved: low · mode: evidence · draft

Requirement: Controller must carry out a data protection impact assessment in
advance for processing that may entail a high risk to the
personality or fundamental rights of the data subject.

**What Pryv does for you**

The DPIA itself is a written
assessment artefact that you (the controller) produce. Pryv
contributes to its inputs: the data-residency primitive tells
you where each subject's data lives; audit + access-version
data describe the processing-flow technical layer with concrete
artefacts; system-streams isolation gives a defensible "scope
of sensitive data" boundary. The legal-side methodology + the
writing of the assessment remain yours.

**Evidence**

- derives from: gdpr.Art.35
- primitives: audit, data-residency, access

## Swiss nLPD Art.24: Notifications of data security breaches

Coverage: facilitated · effort saved: high · mode: evidence · draft

Requirement: Controller must notify the Federal Data Protection and Information
Commissioner (FDPIC) of a data security breach that is likely to
result in a high risk to the personality or fundamental rights of
the data subject as quickly as possible. Para. 3: the processor
must notify the controller of any breach of data security as
quickly as possible. Para. 4: notification to the affected subject
only when necessary for their protection or upon FDPIC request;
para. 5 allows it to be limited, delayed or dispensed with in
defined cases. Para. 5bis (in force since 2025-04-01): with the
controller's consent, the FDPIC may forward the notification to the
Federal Office for Cybersecurity for analysis of the incident.

**What Pryv does for you**

Same Pryv contribution as
GDPR Art. 33: the shipped `bin/breach-scope.js` toolchain +
audit data + access-version chain let you scope the breach
(which subject, which streams in scope, by which access).
The Swiss-specific point: revFADP Art. 24 says "as quickly as
possible" rather than GDPR's 72-hour hard cap, but the FDPIC
2025-02-06 guideline still expects "immediately" for high-risk
breaches. Plan your incident-response cadence to match either
regime if you face both.

**Detail**

The downstream subject-notification trigger differs from GDPR
(revFADP Art. 24 makes it more conditional). Your incident-
response decision matrix should encode: "high risk to subject?
→ notify FDPIC immediately + assess whether subject notification
necessary for their protection". Pryv data feeds both the risk
assessment (audit scope of access) and the safe-harbor
determination (was the leaked artefact encrypted at rest?).

**Processor to controller (para. 3).** When the Pryv operator
acts as processor, the breach-notification channel to the
controller is the operator's contractual commitment. Pryv's
audit + observability + access primitives give the operator the
scoping data needed for the notification; CMC's cross-platform
messaging is a structured channel when both sides run Pryv.

**Evidence**

- derives from: gdpr.Art.33, gdpr.Art.28
- primitives: audit, encryption-at-rest-secrets, access, CMC, observability-provider

## Swiss nLPD Art.25: Right to information

Coverage: implemented · effort saved: high · draft

Requirement: Any person may request information from the controller as to
whether personal data concerning them are being processed.
Controller must provide the information necessary to enable the
subject to assert their rights, in every case: the controller's
identity and contact details, the personal data processed as such,
the purpose, the retention period (or its criteria), the available
information on the source, any automated individual decision and
its logic, and the recipients with the disclosure-abroad
information of Art. 19 para. 4. Free of charge as a rule, in
general within 30 days.

**What Pryv does for you**

Same implementation as GDPR Art. 15: subject holding a personal
token reads everything via the standard Pryv API (events, streams,
accesses with history, audit, attachments) in the canonical
data-types JSON shape. revFADP Art. 25 para. 2 lists the minimum
information (controller identity, the data as such, purpose,
retention, source, automated decisions, recipients and
disclosure abroad), the same artefacts as GDPR Art. 15: the
"source" item maps to `event.clientData.source` when data wasn't
from the subject directly, the disclosure-abroad item to the
basis recorded under `Art.16` / `Art.17`.

**Evidence**

- tests: AA01, EGSQ, UZEV
- specs: EVENT.BASE, STREAM.BASE
- derives from: gdpr.Art.15
- primitives: access, stream, event, audit, data-types, account-backup-tool

## Swiss nLPD Art.28: Right to data portability

Coverage: implemented · effort saved: high · draft

Requirement: Data subject has the right to receive personal data concerning
them, which the subject has disclosed to the controller, in a
conventional electronic format, where the controller processes the
data automatically and the processing rests on consent or a
contract. Right to have it transferred to another controller where
no disproportionate effort is required; free of charge.

**What Pryv does for you**

Same implementation as GDPR Art. 20: `events.get` + `streams.get`
return canonical JSON validated against `data-types` schemas.
For controller-to-controller transmission (para. 2), the CMC capability-
access flow mints a URL the receiving controller can read; no
operational lift on the subject's side.

**Evidence**

- tests: EGSQ
- specs: EVENT.BASE, STREAM.BASE
- derives from: gdpr.Art.20
- primitives: event, stream, data-types, CMC

## Swiss nLPD Art.31: Grounds for justification

Coverage: facilitated · effort saved: low · mode: storage · draft

Requirement: A breach of personality rights (Art. 30) is unlawful unless
justified by the consent of the data subject, by an overriding
private or public interest, or by law. Para. 2 lists cases where
the controller may have an overriding interest: processing in
direct connection with a contract with the subject, commercial
competition (no disclosure to third parties), creditworthiness
checks under conditions, editorial media use, processing not
related to specific persons (research, planning, statistics) under
anonymisation conditions, and data on a public figure's public
activities.

**What Pryv does for you**

Same approach as GDPR Art. 6 / Art. 9:
legal-ground determination is your programmatic decision; Pryv
preserves the cited ground per access in
`access.clientData.lawful_basis` so the justification travels
with the technical authorization and lives in the audit trail.
The Swiss-specific grounds (consent, law, overriding interest and
the Art. 31 para. 2 list) drive the vocabulary your implementer
uses for the `lawful_basis` values.

**Detail**

For sensitive personal data, consent must be explicit
(Art. 6 para. 7), and disclosing sensitive data to third parties
is in itself a breach of personality rights (Art. 30 para. 2
lit. c) that needs one of these grounds. Determination of which
ground applies is your editorial / legal judgement.

**Evidence**

- derives from: gdpr.Art.6, gdpr.Art.9
- primitives: access, clientData, audit

## Swiss nLPD Art.32: Legal rights

Coverage: implemented · effort saved: high · draft

Requirement: The data subject may request the correction of incorrect personal
data (unless a statutory provision prohibits it or the data is
archived in the public interest). Under the Civil Code actions to
protect the personality, the applicant may in particular ask that a
processing or a disclosure to third parties be prohibited, or that
the data be deleted or destroyed; data whose accuracy cannot be
established may be marked as disputed; the correction, deletion or
judgment may be communicated to third parties or published.

**What Pryv does for you**

Rectification and erasure: same mapping as GDPR Art. 16 + 17.
`events.update` for rectification (with version preservation);
`system.users.delete` for erasure (with the same engine-dependent
backup semantics noted under GDPR Art. 17).

**Detail**

Account auto-deletion, since open-pryv.io 2.0.0-rc.66
(`8521c8d5`, see gdpr.Art.17). The person can schedule the
erasure of their own account, at a date or after a period
without use, where your `user-account.delete` lets them delete
it directly (`[ACST10]`, arming needs the password, `[ACST3]`),
with reminder mails before it (`[ACRM1]`); the erasure is the
same as `system.users.delete`, guards included (`[ADSW8]`).

**Evidence**

- tests: PTU1, USAD, ACST3, ACST10, ACRM1, ADSW8
- docs: customer-resources/account-auto-deletion.md
- config keys: storages.userAccountStorage.engine, user-account.delete
- derives from: gdpr.Art.16, gdpr.Art.17
- primitives: event, stream, backup-restore, account-auto-deletion

## Swiss nLPD Art.16: Principles (cross-border disclosure of personal data)

Coverage: configurable · effort saved: high · draft

Requirement: Personal data may be disclosed abroad if the Federal Council has
decided that the receiving State or international body guarantees
an adequate level of protection. Failing such a decision, only if
adequate protection is guaranteed by a treaty, data protection
clauses notified to the FDPIC, specific guarantees of a federal
body, standard data protection clauses approved, issued or
recognised by the FDPIC, or binding corporate rules approved by
the FDPIC or an authority of an adequate State.

**What Pryv does for you**

The `data-residency` primitive is the technical control here:
bind each subject's data to a hosting whose jurisdiction matches
your transfer regime. For CH data, route subjects to a CH
hosting and Art. 16 is moot (no disclosure abroad). For
legitimate transfers (e.g., CH → EU under the Federal Council's
adequacy decision, or elsewhere with Art. 16 para. 2 guarantees),
the per-user `hosting` field exposes which
jurisdiction the data sits in, recoverable for audit.

**Detail**

Cross-account / CMC disclosures across hostings inherit the
same control: the counterparty access's `apiEndpoint` reveals
which hosting (= jurisdiction) the receiving deployment lives
in; document the legal basis (adequacy decision, BCRs, etc.) on
the originating access's `clientData.transfer_basis` (shape in
`context/transfer-basis-convention.md`). The
parallel EU regime is GDPR Chapter V (Art. 44-50).

**Registration placement (open-pryv.io 2.0.0-rc.90).** A registration naming a CH `hosting` is created on
an available core of that hosting or refused (`400
invalid-parameters-format`, `data.reason` `hosting-unknown` or
`hosting-unavailable`), never created on a core of another hosting
`[MCHR1]`, `[MC05E]`; earlier releases created it on the core that
received the request. A registration without a hosting goes to any
available core `[MC05F]`: send the hosting whenever the subject's
data must stay in Switzerland. From open-pryv.io 2.0.0-rc.108,
on a platform without `dns.domain`, a
registration for the hosting of a core that joined moments ago,
whose address the receiving core does not know yet, answers `503
cross-core-registration-failed` and is retried by the client;
before, for up to 30 s after the join, it could be created on the
receiving core, under its hosting `[DLRF1]` (see `gdpr.Art.3`).

**Residency guarantee level**: core-level, enforced by
architecture (see `context/core-affinity-architecture.md`).
Cores share no event / stream / audit data; the data plane is
core-affine + the client ↔ core path is direct over TLS with
no Pryv-shipped intermediary. A CH-assigned subject's data
lives exclusively on the CH core. The CMC-counterparty
pattern is the one runtime case where a cross-jurisdiction
read can happen (a foreign counterparty's client connects to
the CH `apiEndpoint`), and that's the moment the implementer
records the Art.16 legal basis on the access.

**Evidence**

- tests: BUNDLEENC, ACMEINT, MCHR1, MC05E, MC05F, DLRF1
- config keys: auth.hostings
- derives from: gdpr.Art.44, gdpr.Art.46
- primitives: data-residency, CMC
- context notes: transfer-basis-convention, core-affinity-architecture

## Swiss nLPD Art.17: Exceptions (cross-border disclosure of personal data)

Coverage: facilitated · effort saved: low · mode: storage · draft

Requirement: In derogation from Art. 16, disclosure abroad is allowed in
defined cases: explicit consent of the subject, direct connection
with the conclusion or performance of a contract, an overriding
public interest or legal claims before a court or competent
foreign authority, protection of life or physical integrity,
data made generally accessible by the subject, or data from a
public statutory register. The FDPIC must be informed on request
of some of these disclosures.

**What Pryv does for you**

Exception-based transfers
require recording the legal basis. Pryv pattern: the access
authorising the disclosure carries the exception type in
`clientData.transfer_exception` (e.g., `"art_17_consent"`,
`"art_17_contract"`); the audit row at disclosure time anchors
the exception to the specific event(s) transferred.

**Evidence**

- derives from: gdpr.Art.49
- primitives: access, clientData, data-residency

## Swiss nLPD Art.2: Personal and material scope of application

Coverage: facilitated · effort saved: low · mode: awareness · draft

Requirement: revFADP applies to the processing of personal data of natural
persons by private persons and federal bodies. It does not apply
to processing by a natural person exclusively for personal use, by
the Federal Assembly and parliamentary committees in their
deliberations, or by institutional beneficiaries enjoying immunity
under the Host State Act. Court proceedings are governed by the
applicable procedural law (the Act does apply to first-instance
administrative proceedings); public registers for private legal
transactions follow their own federal law.

**What Pryv does for you**

Your Pryv deployment is
fully in scope as automated processing of personal data. The
"exclusively for personal use" exception (Art. 2 para. 2 lit. a)
doesn't reach a hosted Pryv deployment where you act as operator
/ controller for others.

**Evidence**

- derives from: gdpr.Art.2
- primitives: access, event, audit

## Swiss nLPD Art.3: Territorial scope of application

Coverage: facilitated · effort saved: low · mode: infrastructure · draft

Requirement: revFADP applies to facts that have an effect in Switzerland,
even if initiated abroad.

**What Pryv does for you**

Whether revFADP applies
depends on whether processing affects CH data subjects, not on
where infrastructure lives. Pryv's data-residency primitive lets
you bind subjects to CH hostings explicitly when CH jurisdiction
is the chosen regime, see Art. 16 for the cross-border transfer
side.

**Evidence**

- derives from: gdpr.Art.3
- primitives: data-residency

## Swiss nLPD Art.30: Breaches of personality rights

Coverage: facilitated · effort saved: low · mode: primitive · draft

Requirement: Anyone processing personal data must not unlawfully breach the
data subjects' personality rights. A breach arises in particular
when data is processed contrary to the principles of Art. 6 and
Art. 8, contrary to the subject's express wishes, or when sensitive
personal data is disclosed to third parties. In general no breach
arises when the subject made the data generally accessible without
prohibiting processing.

**What Pryv does for you**

This is the private-law core of the Swiss regime: a breach is
unlawful unless justified under Art. 31. Pryv helps you keep
out of the listed breach cases: stream-scoped `permissions`
decide which third party can read which data (so sensitive
streams are disclosed only through an access you minted), and
revoking or narrowing an access is how you honour a subject's
express wish to stop a disclosure. Whether a given processing
breaches personality rights is your legal judgement.

**Evidence**

- derives from: swiss-nlpd.Art.6, swiss-nlpd.Art.8
- primitives: access, permissions, stream, clientData

## Swiss nLPD Art.4: Federal Data Protection and Information Commissioner

Coverage: out-of-scope · draft

Requirement: The Federal Data Protection and Information Commissioner (FDPIC)
supervises the application of the federal data protection
regulations; the Federal Assembly, the Federal Council, the
federal courts and some criminal-justice activities are exempt.
Its investigation powers and binding administrative measures are
set out in Art. 49-51.

**What Pryv does for you**

The FDPIC is a regulator; no software role. When an FDPIC
investigation involves a Pryv deployment, the audit log +
access-version chain are the evidence layer the controller
provides, but interaction with the FDPIC is the controller's
legal / regulatory process.

## Swiss nLPD Art.23: Consultation of the FDPIC

Coverage: out-of-scope · draft

Requirement: If the data protection impact assessment shows that the planned
processing would still pose a high risk despite the planned
measures, the controller must seek the FDPIC's opinion beforehand.
The FDPIC states any objection within two months (extendable by
one) and proposes suitable measures. A private controller may
dispense with the consultation if it consulted its data protection
officer (Art. 10, under the conditions of its para. 3).

**What Pryv does for you**

The consultation is your procedural step as controller, taken on
the back of your Art. 22 assessment; no software role. The
technical evidence the FDPIC or your data protection officer
will ask for is what `Art.22` already describes (as for GDPR
Art. 36).

**Evidence**

- derives from: swiss-nlpd.Art.22, gdpr.Art.36

## Swiss nLPD Art.26: Limitations on the right to information

Coverage: facilitated · effort saved: low · mode: storage · draft

Requirement: Right to information under Art. 25 may be restricted, refused or
deferred where a formal law so provides, where overriding interests
of a third party require it, or where the request is obviously
unjustified; also for the controller's own overriding interests
under conditions. The controller must state why.

**What Pryv does for you**

When a controller invokes
Art. 26 to restrict / refuse / defer a DSAR, the rationale is
recorded as a `dsar/restricted` event on a designated stream
with `clientData.art26_basis` capturing the paragraph and letter
relied on (para. 1 lit. a-c, or para. 2 lit. a). Audit log anchors
the decision in time. Whether a given
restriction is justified is the controller's legal judgement.

**Evidence**

- derives from: swiss-nlpd.Art.25, gdpr.Art.15
- primitives: access, clientData, audit

## Swiss nLPD Art.67: Conclusion of international treaties

Coverage: out-of-scope · draft

Requirement: The Federal Council may conclude international treaties on
international cooperation between data protection authorities and
on the mutual acknowledgement of an adequate level of protection
for the disclosure of personal data abroad.

**What Pryv does for you**

Treaty-level activity. No software role; no implementer
obligation arises from this Article alone.

## Swiss nLPD Art.9: Processing by processors

Coverage: facilitated · effort saved: low · mode: storage · draft

Requirement: Processing may be assigned to a processor by contract or by law
only if the processor processes the data only as the controller
itself would be permitted to, and no statutory or contractual
confidentiality duty prohibits the assignment. The controller must
satisfy itself that the processor can guarantee data security; the
processor may assign processing to a third party only with the
controller's prior approval, and may claim the same grounds for
justification as the controller.

**What Pryv does for you**

Same pattern as GDPR Art. 28:
when the Pryv operator is a processor distinct from the
controller, the processing agreement + sub-processor list are the
operator's contractual artefacts. Pryv's audit log supports
demonstrating that processing stays within what the controller
may do; the observability-provider
primitive is the sole built-in subprocessor candidate (default
disabled).

**Evidence**

- derives from: gdpr.Art.28
- primitives: access, clientData, audit, encryption-at-rest-secrets

## Swiss nLPD Art.12: Record of processing activities

Coverage: implemented · effort saved: high · draft

Requirement: Each controller + processor shall maintain a record of
processing activities (exceptions for SMEs whose processing
poses a negligible risk). Register content parallels GDPR Art. 30.

**What Pryv does for you**

Same primitive-set mapping as GDPR Art. 30: access + clientData
+ audit + CMC + data-residency form the technical register
substrate. Swiss-specific note: under Art. 24 of the Data
Protection Ordinance (DPO, SR 235.11), undertakings and other
private organisations with fewer than 250 employees on 1 January,
and natural persons, are exempt from the record unless they
process sensitive personal data on a large scale or carry out
high-risk profiling. A deployment processing health data at scale
therefore stays under the record duty whatever its headcount. The
register substrate is available regardless; whether it's required
is operator-side legal judgement.

**Evidence**

- tests: UZEV, TJ8S, AA01
- docs: customer-resources/audit-setup.md, guides/audit-logs.md
- derives from: gdpr.Art.30
- primitives: access, clientData, audit, CMC, data-residency

## Swiss nLPD Art.20: Exceptions from the duty to provide information and restrictions

Coverage: out-of-scope · draft

Requirement: The information duty under Art. 19 ceases where the data subject
already has the information, the processing is required by law,
the controller is a private person bound by a statutory duty of
confidentiality, or the media exception of Art. 27 applies; for
indirect collection also where informing is impossible or
disproportionate. The controller may restrict, delay or dispense
with the information for overriding third-party interests, when it
would defeat the purpose, or for its own overriding interests
under conditions.

**What Pryv does for you**

Exception-applicability is the controller's legal judgement; no
software role. Where the exception applies, the controller's
reasoning is documentable in `account.clientData.art20_basis`
for auditor questions.

**Evidence**

- derives from: swiss-nlpd.Art.19

## Swiss nLPD Art.11: Code of conduct

Coverage: out-of-scope · draft

Requirement: Professional, industry and trade associations, and federal bodies,
may submit codes of conduct to the FDPIC; the FDPIC states and
publishes its opinion on the code.

**What Pryv does for you**

Sector-level instrument; see GDPR Art. 40 for parallel framing.
Adherence is recorded as one of the Art. 8 "appropriate
measures" indicators on the deployment.

**Evidence**

- derives from: gdpr.Art.40

## Swiss nLPD Art.14: Representative

Coverage: out-of-scope · draft

Requirement: A private controller with registered office or domicile abroad
that processes personal data of persons in Switzerland shall
appoint a representative in Switzerland when the processing is
connected with offering goods or services to, or monitoring the
behaviour of, persons in Switzerland, and is large-scale, regular
and high-risk. The representative is the contact point for data
subjects and the FDPIC; its name and address are published.

**What Pryv does for you**

Representative designation is a contractual / regulatory
registration step for non-Swiss controllers; no software role.

## Swiss nLPD Art.15: Duties of the representative

Coverage: facilitated · effort saved: low · mode: evidence · draft

Requirement: The representative keeps a record of the controller's processing
activities with the content of Art. 12 para. 2, provides it to the
FDPIC on request, and informs data subjects on request how to
exercise their rights.

**What Pryv does for you**

Applies only when you are a foreign controller that had to
appoint a representative (Art. 14). The record the representative
keeps has the content of Art. 12 para. 2, so the same register
substrate (access + clientData + audit + data-residency) feeds
it. Appointing the representative and handing the record over
stay with you.

**Evidence**

- derives from: swiss-nlpd.Art.12
- primitives: access, clientData, audit, data-residency

## Swiss nLPD Art.29: Restrictions on the right to data portability

Coverage: facilitated · effort saved: low · mode: storage · draft

Requirement: The controller may refuse, restrict or delay the delivery or
transfer of personal data for the reasons of Art. 26 paras. 1 and
2, and must give its reasons.

**What Pryv does for you**

Same pattern as Art. 26: when you refuse, restrict or delay a
portability request, record the reason as an event on a
designated stream (e.g. `dsar/restricted` with the Art. 26
letter relied on in `clientData`); the audit log anchors the
decision in time. Whether the restriction is justified is your
legal judgement.

**Evidence**

- derives from: swiss-nlpd.Art.26, swiss-nlpd.Art.28
- primitives: access, clientData, audit

---

This matrix describes the software's contribution to compliance. It is not legal advice and not a certification: implementer organisations remain responsible for their own GDPR, HIPAA, ISO, MDR or HDS posture. Rows marked draft are authored but not yet reviewed.
Legend and other scopes: https://pryv.github.io/compliance-matrix/llms.txt
