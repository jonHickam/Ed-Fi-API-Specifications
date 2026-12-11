# Ed-Fi RFC XX: Validations API

Product: Ed-Fi Validations API \
Affects: New API specification; Ed-Fi Data Standard (official extension) \
Obsoletes: -- \
Obsoleted By: -- \
Status: Draft \
Author: Jon Hickam

December 10, 2026

## Synopsis

This Request for Comments (RFC) includes materials that describe a proposed
Ed-Fi specification. This draft material is intended to support review and
comment; users of this material are advised that this work is still under
development.

RFC XX proposes a standard **Validations API** that lets source systems, such
as a Student Information System (SIS), retrieve the results of level 2 data
validations: business rules that are evaluated asynchronously, after data has
been submitted to an Ed-Fi API. The API exposes the validation rules, the rule
sets that group them, the validation runs, and the validation results those
runs produce.

Following the Technical Advisory Group recommendation of June 24, 2026, the
design starts from the Wisconsin DPI Validations API, incorporates principles
from EdGraph's Validation Results API, and keeps the core of the 2019 special
interest group design. This RFC describes the resulting model, the result
signature used to recognize the same issue across runs, and every difference
from those three sources.

## Overview

Level 2 validations find data that passes the Ed-Fi API's own checks but
breaks a state or district business rule once it is in the ODS. Today they are
usually run by a stand-alone application that reports errors in its own
dashboard or portal, separate from the system where the data is entered and
must be fixed.

The Validations API standardizes how those results are shared, so that a SIS
can retrieve the errors for the data it submitted and present them to the user
responsible for fixing them, in the screens where that user already works.
Expected benefits:

* Errors reach the person who can fix them, usually within a day of data entry.
* Earlier correction means fewer cascading errors and fewer last-minute fixes
  before a collection closes.
* Less need for separate validation portals, with their own licensing,
  infrastructure and sign-ins.
* A shared vocabulary for rules and results across implementations.

As in the 2021 Technical Advisory Group review, the API is surfaced by the
Ed-Fi API host, like the Identity API: the host publishes the endpoints, and
requests may be routed to a separate validation service that stores the
results outside the ODS.

```mermaid
sequenceDiagram
    participant Client as API Client (SIS, Assessment, etc.)
    participant EdFi as Ed-Fi API
    participant Engine as Validation Engine

    Client->>EdFi: POST/PUT data
    Engine->>EdFi: Read data (scheduled run)
    Engine->>Engine: Evaluate rules, store results
    Client->>EdFi: GET /validationResults
    EdFi->>Engine: Route request
    Engine-->>Client: Results for the client's education organizations
```

## Use Cases

### Showing Errors in the SIS

A district's SIS submits data to a statewide Ed-Fi API. Overnight, the state's
validation engine evaluates its rules. The next day, the SIS retrieves the
results for its education organizations and shows each error, with the rule's
description and help link, next to the record that needs correcting.

### Recognizing Repeat Issues

Until the data is corrected, each nightly run flags the same record for the
same rule again. The SIS uses the result signature to recognize the repeat, so
that it does not raise a new alert, and so that an issue a user has already
acknowledged stays acknowledged.

### Sharing and Collaborating on Rules

The 2019 special interest group agreed that validation rules should be
community-sourced and shareable. Because `ValidationRule` is a resource of its
own, the API gives that sharing a formal mechanism:

* **A state publishes its rules.** A state education agency publishes its
  level 2 rules through the API, with their descriptions, severity, category,
  help links and, where it chooses, the validation logic. Districts and
  vendors can read the rules before any data is submitted, build checks into
  their own systems, and see when a rule is added, changed or retired through
  its status.
* **Districts share rules with each other.** A district that has written a
  useful rule can publish it under its own `namespace`. Another district can
  adopt it, and `externalRuleId` records where the rule came from.
* **The community maintains a common repository.** The Ed-Fi community can
  maintain a shared repository of the most common level 2 errors seen across
  Ed-Fi implementations, published in the same format. States and districts
  can start from that set rather than writing every rule from scratch, and
  point back to it with `externalRuleId`.

## Model

### Entity Relationship Overview

```mermaid
erDiagram
    ValidationRule {
        string RuleIdentifier "I"
        string Namespace "I, renamed from RuleSource"
        string Description "R"
        descriptor RuleStatus "O, was required"
        descriptor Severity "O, was required"
        string ShortDescription "O"
        string HelpUrl "O"
        descriptor ValidationRuleCategory "O, NEW"
        string ExternalRuleId "O"
        descriptor ValidationLogicType "O"
        string ValidationLogic "O"
    }
    ValidationRuleSet {
        string RuleSetIdentifier "I, NEW"
        string Namespace "I, NEW"
        string Name "R, NEW"
        reference ValidationRule "RC, NEW"
        string Description "O, NEW"
    }
    ValidationRuleRun {
        string RunIdentifier "I"
        datetime RunStartDateTime "R"
        descriptor RunStatus "R"
        datetime RunFinishDateTime "O"
        string Host "O"
        string ValidationEngine "O"
        reference ValidationRuleSet "O, NEW"
        reference EducationOrganization "O"
    }
    ValidationResult {
        integer ResultSequenceNumber "I, replaces ResultIdentifier"
        reference ValidationRule "R"
        reference EducationOrganization "R"
        reference ValidationRuleRun "O"
        string Resource "O, renamed from ResourceType"
        string ResourceId "O, now the resource identifier"
        reference Student "O"
        reference Staff "O"
        string Namespace "O"
        common AdditionalContext "OC"
    }
    AdditionalContext {
        string IdentificationCode "O"
        string CustomizationValue "O"
    }
    ValidationRuleSet }o--|{ ValidationRule : "contains"
    ValidationRuleSet |o--o{ ValidationRuleRun : "is executed by"
    ValidationRule ||--o{ ValidationResult : "raises"
    ValidationRuleRun |o--o{ ValidationResult : "produces"
    ValidationResult ||--o{ AdditionalContext : "has"
```

> **Notation:** `I` = identity / key · `R` = required · `O` = optional · `C` = collection (`RC`/`OC`) · flags: `NEW`, and inline notes for renames, mark changes from the Wisconsin DPI baseline. Descriptors are named as in the model, without the `Descriptor` suffix; the API field names, such as `severityDescriptor`, are in the tables below.

### ValidationRule

A business rule that a validation engine evaluates.

#### ValidationRule Identity

| Field | Type | Description |
| --- | --- | --- |
| `ruleIdentifier` | String (100) | The identifier of the rule within its namespace. |
| `namespace` | String (255) | The namespace of the organization that publishes the rule, as a URI, for example `uri://dpi.wi.gov`. Lets rules from more than one publisher exist side by side. See [Rules and Rule Sets Are Keyed on a Namespace](#rules-and-rule-sets-are-keyed-on-a-namespace). |

#### ValidationRule Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | String (4000) | Yes | What the rule checks. |
| `shortDescription` | String (1024) | No | A short form of the description. |
| `helpUrl` | String (255) | No | A link to more information about the rule and how to resolve it. |
| `ruleStatusDescriptor` | Descriptor | No | The status of the rule. Examples include: Active, Under Analysis, Inactive, Deprecated. |
| `severityDescriptor` | Descriptor | No | How serious a result of this rule is. Examples include: Warning, Minor Validation Error, Major Validation Error. |
| `validationRuleCategoryDescriptor` | Descriptor | No | The subject-matter category of the rule. Examples include: Student Demographics, Special Education, Attendance. |
| `externalRuleId` | String (100) | No | The rule's identifier in another system, such as a state-maintained rules repository. |
| `validationLogicTypeDescriptor` | Descriptor | No | The language the validation logic is written in. Examples include: SQL, Pseudo-code. |
| `validationLogic` | String (4000) | No | The code or pseudo-code that finds the validation errors. |

### ValidationRuleSet

A named group of rules that are run together, for example "Nightly student
checks" or "Fall collection, final certification". This is the concept EdGraph
calls a Job; see [Rule Sets](#rule-sets).

#### ValidationRuleSet Identity

| Field | Type | Description |
| --- | --- | --- |
| `ruleSetIdentifier` | String (100) | The identifier of the rule set within its namespace. |
| `namespace` | String (255) | The namespace of the organization that maintains the rule set, as a URI, for example the state, a district or the community repository. |

#### ValidationRuleSet Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | String (255) | Yes | The name of the rule set. |
| `description` | String (4000) | No | What the rule set is for and when it is run. |
| `ValidationRules` | Reference collection | Yes | The rules in the set (`ruleIdentifier`, `namespace`). A rule can belong to more than one rule set, and a rule set can contain rules from more than one namespace. |

### ValidationRuleRun

One execution of a set of rules by a validation engine.

#### ValidationRuleRun Identity

| Field | Type | Description |
| --- | --- | --- |
| `runIdentifier` | String (100) | The identifier of the run. |

#### ValidationRuleRun Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `runStartDateTime` | DateTime | Yes | When the run started. |
| `runFinishDateTime` | DateTime | No | When the run finished. |
| `runStatusDescriptor` | Descriptor | Yes | The status of the run. Examples include: Running, Finished, Stopped-manual, Stopped-Error. |
| `host` | String (100) | No | The host or ODS that was evaluated. |
| `validationEngine` | String (100) | No | The validation engine that performed the run. |
| `ValidationRuleSet` | Reference | No | The rule set the run executed (`ruleSetIdentifier`, `namespace`). Optional, so that a run can evaluate rules that are not grouped into a set. |
| `EducationOrganization` | Reference | No | The education organization the run was performed for. |

### ValidationResult

One issue that a rule found.

#### ValidationResult Identity

| Field | Type | Description |
| --- | --- | --- |
| `resultSequenceNumber` | Integer | An artificial key for this result, assigned by the validation engine from its own increasing sequence when the result is created. A later run that flags the same issue produces a new `resultSequenceNumber`; see [Result Signature](#result-signature). Not an Ed-Fi change version; see [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). |

#### ValidationResult Properties

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `ValidationRule` | Reference | Yes | The rule that raised the result (`ruleIdentifier`, `namespace`). |
| `ValidationRuleRun` | Reference | No | The run that produced the result. Optional, because results may come from systems other than a validation engine. |
| `EducationOrganization` | Reference | Yes | The education organization the result belongs to, used to authorize and route it. See [Education Organization Is Required](#education-organization-is-required). |
| `resource` | String (128) | No | The Ed-Fi API resource the result is about, as its pluralized endpoint path, for example `/ed-fi/studentSectionAssociations`. See [Resources Are Referenced as Pluralized Endpoints](#resources-are-referenced-as-pluralized-endpoints). |
| `resourceId` | String (255) | No | The resource identifier (`id`) of the record the result is about. |
| `Student` | Reference | No | The student the result is about, when there is one. |
| `Staff` | Reference | No | The staff member the result is about, when there is one. |
| `namespace` | String (255) | No | A namespace for further limiting and routing results, carried over from Wisconsin. Separate from the rule's namespace; whether to keep it is an open question (see [Questions for the Community](#questions-for-the-community)). |
| `additionalContext` | Collection | No | Name and value pairs (`identificationCode`, `customizationValue`) with the details used to evaluate the rule. |

`resource` and `resourceId` are optional because a result may be about data
that is not in the Ed-Fi API.

### New Descriptors

| Descriptor | Used by | Example values |
| --- | --- | --- |
| `RuleStatusDescriptor` | `ValidationRule` | Active, Under Analysis, Inactive, Deprecated |
| `SeverityDescriptor` | `ValidationRule` | Warning, Minor Validation Error, Major Validation Error |
| `ValidationRuleCategoryDescriptor` | `ValidationRule` | Student Demographics, Special Education, Attendance |
| `ValidationLogicTypeDescriptor` | `ValidationRule` | SQL, Pseudo-code |
| `RunStatusDescriptor` | `ValidationRuleRun` | Running, Finished, Stopped-manual, Stopped-Error |

## Result Signature

A validation engine typically runs the same rules again and again, for example
every night. Until the underlying data is corrected, each run flags the same
record for the same rule again. A consuming system, such as a SIS, needs to
recognize that a result reports an issue it has already seen, rather than a new
one, especially when a user has already acknowledged or suppressed it.

The **result signature** identifies an issue across runs. It is the
combination of:

| Field | What it identifies |
| --- | --- |
| `validationRuleReference.ruleIdentifier` | The rule that raised the result. |
| `validationRuleReference.namespace` | The namespace of the rule's publisher. Rules are keyed on both fields, so the same `ruleIdentifier` can exist in more than one namespace. |
| `resource` | The Ed-Fi API resource the result is about, as its pluralized endpoint path, for example `/ed-fi/studentSectionAssociations`. See [Resources Are Referenced as Pluralized Endpoints](#resources-are-referenced-as-pluralized-endpoints). Any resource can appear here, including extensions. |
| `resourceId` | The resource identifier (`id`) of the record the result is about, as the Ed-Fi API returns it. Earlier Ed-Fi API guidelines called this identifier a UUID; the [4.0 guidelines](../api-guidelines/v4.0/API-DESIGN-GUIDELINES/RESOURCES.md#resource-identifiers) call it a unique identifier and do not prescribe its format. |

Notes:

* **`resultSequenceNumber` is not part of the signature.** It is an artificial
  key for one result. A later run that flags the same issue produces a new
  `resultSequenceNumber`, so it cannot be used to match results across runs.
  The same is true of a result's API `id`.
* **Why `resourceId` is the resource identifier and not a natural key.** Many
  resources have composite natural keys. A `studentSectionAssociation`, for
  example, is identified by the student, the five parts of the section's key,
  and a begin date, which do not fit one field in a consistent way. Every
  resource has a resource identifier, so the signature has the same shape for
  every resource, and a client can retrieve the record at
  `{resource}/{resourceId}` on the host's Data Management API.
* **Why `resourceId` is in the signature.** One rule can raise many results
  in the same run, one for each record it flags. Each of those results has a
  different `resourceId`, so the rule alone cannot tell them apart; the
  resource identifier is what distinguishes them.
* **Why `resource` is included.** The guidelines do not require a resource
  identifier to be unique across all resources, so `resourceId` alone may not
  identify the record.
* **Updates keep the signature; delete and re-create does not.** The
  guidelines require a resource identifier to be immutable, so correcting
  other fields on the record keeps the same `resourceId`. If the record is
  deleted and re-created, it receives a new resource identifier, and its next
  result appears as a new issue.
* **What the consuming system does with the signature is out of scope**, as in
  the 2019 design: for example, de-duplication, acknowledgement, suppression,
  and tracking whether an issue has been resolved.

## Design Decisions

### Education Organization Is Required

Every `ValidationResult` requires an `EducationOrganization` reference, to help
prevent data breaches. Validation results identify students and staff and carry
details about their records, so they need the same
education-organization-based authorization as the rest of the Ed-Fi API.
Without an education organization, a client authorized for one district could
read results about students in another. The 2021 TAG subgroup made it required
for the same reason, and Wisconsin requires it in practice.

An implementation that does not need to divide results by education
organization can default it to the district or state education agency
`educationOrganizationId` associated with the ODS.

### `resource` Instead of `resourceType`

Ed-Fi specifications already name this concept `resource`, with the API path as
its value: the Discovery API `dependencies` list and OAuth token introspection
both use `"resource": "/ed-fi/students"`. Using the same name and format lets a
host check the value against its Discovery `dependencies` list, extensions
included.

### Resources Are Referenced as Pluralized Endpoints

Wherever this specification refers to an Ed-Fi API resource, the value is the
resource's **pluralized endpoint path**: the project's endpoint name followed
by the resource's collection name, exactly as it appears in the API URL and in
the Discovery API `dependencies` list.

| Correct | Not valid |
| --- | --- |
| `/ed-fi/students` | `Student`, `students`, `edFi.Student`, `EdFi.Student` |
| `/ed-fi/studentSectionAssociations` | `StudentSectionAssociation`, `edFi.StudentSectionAssociation` |
| `/ed-fi/gradeLevelDescriptors` | `GradeLevelDescriptor` |
| `/tpdm/candidates` (an extension) | `Candidate`, `tpdm.Candidate` |

Rationale:

* **One form for everyone.** Earlier designs and implementations used entity
  names, schema-qualified names and endpoint paths interchangeably, so the
  same resource could be written several ways. Consuming systems had to
  normalize the values before they could filter or match them.
* **It is the form clients already use.** A client calls
  `{dataManagementApi}` + `resource` + `/` + `resourceId` to retrieve the
  record, with no translation.
* **It can be checked.** The host can confirm the value is a path in its own
  Discovery `dependencies` list, extensions included.
* **It keeps the project.** The `/ed-fi/` or extension prefix tells core
  resources apart from extension resources that share an entity name.

### Results Are Keyed on a Sequence Number

`ValidationResult` is keyed on `resultSequenceNumber`, an increasing integer
that the validation engine assigns from its own sequence when it creates the
result. A result is written once and keeps its number.

* **It serves as both key and order.** Results become visible in the order
  they were created, which meets the 2019 requirement that results never
  appear out of order. A client can save the highest `resultSequenceNumber` it
  has read and next time ask only for higher numbers.
* **The engine assigns it.** Results are written by the validation engine into
  its own store, not posted by API clients, so the engine can take the number
  from its sequence on insert.
* **It is not an Ed-Fi change version.** An Ed-Fi `changeVersion` comes from a
  single sequence shared by every resource in the host's database, changes on
  every write, and is read through `availableChangeVersions` and the
  `minChangeVersion` and `maxChangeVersion` parameters. `resultSequenceNumber`
  belongs only to validation results, comes from the validation engine's own
  sequence, and does not change. To keep the two apart, it does not use the
  words "change" or "version", and any filter on it has its own name, such as
  `minResultSequenceNumber`.
* **It does not identify an issue.** Each run gives the same issue a new
  number; the [Result Signature](#result-signature) matches issues across
  runs.

### Rules and Rule Sets Are Keyed on a Namespace

`ValidationRule` is keyed on `ruleIdentifier` + `namespace`, and
`ValidationRuleSet` on `ruleSetIdentifier` + `namespace`. The namespace is a
URI of up to 255 characters that identifies the publishing organization, for
example `uri://dpi.wi.gov` for a state, a district's own URI, or the
community repository's.

This follows the Ed-Fi Data Standard's existing pattern for identifiers that
different organizations assign independently:

* **Assessments** are keyed on `assessmentIdentifier` + `namespace`, so two
  publishers can both have an assessment called "MATH-1". Objective
  assessments, student assessments and the other assessment resources carry
  the same pair.
* **Descriptors** are keyed on `namespace` + `codeValue`, with namespaces such
  as `uri://ed-fi.org`.

Rationale:

* **Familiar to implementers.** Anyone who has loaded assessments or
  descriptors already knows how an identifier and namespace work together.
* **A defined format.** A free-text source such as "WI DPI", "wisconsin" or
  "dpi.wi.gov" can describe the same publisher several ways. A URI namespace
  identifies it one way.
* **Authorization for publishing.** Ed-Fi API hosts already authorize
  namespaced resources such as assessments by namespace: a client can write
  only records whose namespace matches the prefixes on its API key. The same
  mechanism lets a state, a district and the community repository each publish
  rules and rule sets under their own namespace only, with no new security
  mechanism. This supports
  [Sharing and Collaborating on Rules](#sharing-and-collaborating-on-rules).

### Rule Sets

A `ValidationRuleSet` is a named group of rules that are run together. It
brings EdGraph's **Job** concept into the model, as the Technical Advisory
Group asked on June 24, 2026, under a different name:

* **Why not `Job`.** The TAG asked to avoid SQL reserved words in the schema,
  and `Job` is one in some databases.
* **Why `ValidationRuleSet`.** The 2019
  [Ed-Fi Data Validation Architecture](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495829/Ed-Fi+Data+Validation+Architecture)
  already defines a validation rule set as "a set of validation rules that are
  initiated in the same scheduled event". The name also fits the other
  resources: `ValidationRule`, `ValidationRuleRun` and `ValidationResult`.

How it fits the model:

* **A rule set contains rules; a run executes a rule set.** Each time a rule
  set is executed, the engine creates a `ValidationRuleRun` that references
  it. A client finds a rule set's most recent run by querying runs for that
  rule set.
* **Rules are shared between sets.** A rule can belong to more than one rule
  set, such as a nightly set and a certification set, and a rule set can
  combine rules from more than one namespace, such as the state's rules and the
  community repository's.
* **Runs without a set are allowed.** The reference from a run to its rule set
  is optional, so an engine that does not group rules can still report runs.
* **Rule sets can be shared**, like rules, under their own `namespace`.
  For example, the community repository could publish a set of the most common
  level 2 checks for districts to adopt.

### Rule Category Is a Descriptor

A descriptor gives rules a shared, controlled vocabulary for grouping by
subject matter, consistent with severity, rule status and run status.

## Differences from the Wisconsin DPI Validations API

Compared with the Wisconsin DPI Validations API 1.0.0 (`/validations/v1`).

| Change | Wisconsin DPI | This RFC | Rationale |
| --- | --- | --- | --- |
| Rule category is a descriptor | `ValidationRule.category`, free text; `category` filter on `/validationRules` | `ValidationRule.validationRuleCategoryDescriptor`; new `/validationRuleCategoryDescriptors` endpoints; `validationRuleCategoryDescriptor` filter on `/validationRules` | Gives rules a shared, controlled vocabulary for subject-matter grouping (for example Student Demographics, Special Education, Attendance), consistent with severity, rule status, and run status, which are already descriptors. |
| Rule status and severity are optional | `ruleStatusDescriptor` and `severityDescriptor` required on `ValidationRule` | Both optional | Lets publishers share rules without fixing a status or severity, for example a community rule whose severity each adopting state decides. Raised for community comment; see [Questions for the Community](#questions-for-the-community). |
| Result field `resourceType` renamed to `resource` | `ValidationResult.resourceType`, free text with no defined format; `resourceType` filter on `/validationResults` | `ValidationResult.resource`, the API path segment such as `/ed-fi/students`; `resource` filter on `/validationResults` | Ed-Fi specifications already name this concept `resource`, with the path as its value: the Discovery API `dependencies` list and OAuth token introspection both use `"resource": "/ed-fi/students"`. Using the same name and format lets a host check the value against its Discovery `dependencies` list, extensions included. This is a breaking change for existing Wisconsin clients. |
| `resourceId` is the resource identifier | "The unique identifier in the ODS that is used to reference a specific resource. Examples include an Id, StudentUniqueId or EducationOrganizationId."; up to 100 characters | The resource identifier (`id`) of the record, up to 255 characters | A natural key cannot represent resources with composite keys, such as `studentSectionAssociations`, in a consistent way, and the result signature needs one form for every resource. 255 characters is the maximum length of a resource identifier in the Ed-Fi API Design Guidelines 4.0. See [Result Signature](#result-signature). |
| `resultIdentifier` replaced by `resultSequenceNumber` | `resultIdentifier`, a string of up to 100 characters described as "a unique id for the validation result" | `resultSequenceNumber`, an increasing integer the validation engine assigns from its own sequence when it creates the result | Gives each result a key that also orders results, so clients can retrieve only results newer than the last one they read. Kept separate from Ed-Fi change versions. See [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). Raised for community comment; see [Questions for the Community](#questions-for-the-community). |
| Rule source becomes `namespace` | Rules keyed on `ruleIdentifier` + `ruleSource`, a free-text string of up to 100 characters; `ruleSource` in rule references and filters | Rules keyed on `ruleIdentifier` + `namespace`, a URI of up to 255 characters; `namespace` in rule references and filters | Follows the Data Standard's pattern for independently assigned identifiers, such as `assessmentIdentifier` + `namespace`. Gives publishers one unambiguous form, and lets hosts use their existing namespace-based authorization to control who publishes rules. This is a breaking change for existing Wisconsin clients. See [Rules and Rule Sets Are Keyed on a Namespace](#rules-and-rule-sets-are-keyed-on-a-namespace). |
| Rules can be grouped into rule sets | No grouping of rules or runs | New `ValidationRuleSet` resource listing its rules; optional `ValidationRuleSet` reference on `ValidationRuleRun` | Brings in EdGraph's Job concept, as the TAG asked. See [Rule Sets](#rule-sets). |

## Differences from the EdGraph Validation Results API

Compared with the EdGraph model as summarized in the
[roadmap discussion](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
(Job, Run, Rule, Record).

| Change | EdGraph | This RFC | Rationale |
| --- | --- | --- | --- |
| Rule category is a descriptor | `Rule.category`, free text | `ValidationRule.validationRuleCategoryDescriptor` | As above: a shared vocabulary for subject-matter grouping. |
| Results require an education organization | No education organization on `Record` or `Run`; `Record.namespace` only, so rules need not be tied to an education organization | `ValidationResult.educationOrganizationReference` is required; `namespace` is optional. `ValidationRuleRun` has an optional `educationOrganizationReference` | Required to help prevent data breaches; see [Education Organization Is Required](#education-organization-is-required). An implementation that does not need to divide results by education organization, such as EdGraph, can default it to the district or state education agency `educationOrganizationId` associated with the ODS. |
| Result field `resourceType` renamed to `resource` | `Record.resourceType`, alongside `resourceUrl` | `ValidationResult.resource`, the API path segment such as `/ed-fi/students`; no separate URL | Matches the Discovery API and token introspection naming. With `resource` as the path, a client can build the URL itself from the host's `dataManagementApi` address, for example `.../data/v3/ed-fi/students/{resourceId}`, because `resourceId` is the resource identifier. |
| Rule source becomes `namespace` | `Rule.source`, free text; rules identified by a `ruleId` UUID and a `ruleIdentification` string | Rules keyed on `ruleIdentifier` + `namespace`, a URI of up to 255 characters; rule sets keyed the same way | Follows the Data Standard's pattern for independently assigned identifiers, such as `assessmentIdentifier` + `namespace`. A natural key lets the same rule be recognized across runs and implementations, and lets hosts use namespace-based authorization to control who publishes rules. See [Rules and Rule Sets Are Keyed on a Namespace](#rules-and-rule-sets-are-keyed-on-a-namespace). |
| `Job` becomes `ValidationRuleSet` | `Job` (`jobId`, `name`, `status`, `latestRun`); a job has many runs | `ValidationRuleSet`, keyed on `ruleSetIdentifier` + `namespace`, with `name`, `description` and the list of its rules; each run optionally references its rule set | `Job` is a SQL reserved word in some databases, and the 2019 architecture already defined "validation rule set" for this concept. The rule set lists its rules explicitly, so they can be shared. There is no `latestRun` or `status`: a client finds the latest run, and its status, by querying runs for the rule set. See [Rule Sets](#rule-sets). |
| Results keyed on a sequence number | `Record.recordId`, a UUID | `resultSequenceNumber`, an increasing integer assigned by the validation engine | A sequence number orders results as well as identifying them, so clients can retrieve only new results. See [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). |
| No aggregate counts | `Run.totalCount` and `Run.exceptionCount`; `Rule.totalCount` and `Rule.exceptionCount` on each run's rule snapshot | No counts on runs or rules | The Ed-Fi standard avoids exchanging aggregate data, and the number of results can be computed by counting results for a run, a rule, or both. Raised for community comment; see [Questions for the Community](#questions-for-the-community). |

## Differences from the 2021 Design

Compared with the
[Ed-Fi Validation API Design](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495883/Ed-Fi+Validation+API+Design)
(2019 special interest group), as revised at the
[2021-03-31 TAG subgroup review](https://edfi.atlassian.net/wiki/spaces/GOV/pages/20333436/TAG+Meeting+2021-03-31+-+Subgroup+to+Review+Validations+API+Design),
which made `EducationOrganizationId` required. Most of these changes come from
the Wisconsin DPI implementation, which grew out of that design.

| Change | 2021 design | This RFC | Rationale |
| --- | --- | --- | --- |
| Results keyed on a sequence number | `ValidationResultId`, a string that is not reused when later runs flag the same issue | `resultSequenceNumber`, an increasing integer assigned by the validation engine | Keeps the 2021 rule that a result's key is not reused, and adds an order, which meets the 2019 requirement that results never become visible out of order. See [Results Are Keyed on a Sequence Number](#results-are-keyed-on-a-sequence-number). |
| Rules are keyed on a namespace | `ValidationRuleId` alone, with no publisher | `ruleIdentifier` + `namespace`, a URI identifying the publisher | Lets more than one publisher, such as the state, a district and the community repository, assign rule identifiers independently, following the Data Standard's `assessmentIdentifier` + `namespace` pattern. See [Rules and Rule Sets Are Keyed on a Namespace](#rules-and-rule-sets-are-keyed-on-a-namespace). |
| Rules are a resource of their own | A result carries only a `ValidationRuleId`; there is no rule resource | `/validationRules`, keyed on `ruleIdentifier` + `namespace`, with descriptions, `helpUrl`, status, `externalRuleId`, and the validation logic and its type | A SIS needs to show users what a rule means and how to fix it, without repeating that text on every result. `namespace` lets rules from more than one publisher, such as the state and a district, live side by side. |
| Severity and category move from the result to the rule | `ValidationSeverity` (restricted list) and `ValidationCategory` (descriptor) on each result | `severityDescriptor` and `validationRuleCategoryDescriptor`, both optional, on `ValidationRule` | Every result of a rule has the same severity and category, so they belong to the rule. Severity becomes a descriptor, like the other code sets. It is optional, where the 2021 design made it mandatory; see [Questions for the Community](#questions-for-the-community). |
| Run status is a descriptor | `ValidationRunStatus`, a restricted list: Running, Finished, Stopped-manual, Stopped-Error | `runStatusDescriptor` | Consistent with the other code sets, and lets implementations add values. |
| Runs record where and how they ran | `ValidationRunId` (integer), start, finish and status | `runIdentifier` (string), plus `host`, `validationEngine` and an optional `educationOrganizationReference` | Supports more than one validation engine per host, as Wisconsin runs for SIS and finance data, and runs scoped to one education organization. |
| A result's run is optional | `ValidationRunId` mandatory on each result | `validationRuleRunReference` optional | The 2019 requirements also allow results from systems other than the validation engine, which may not belong to a run. |
| Result details are structured | `ValidationDetails`, mandatory free text | `additionalContext`, an optional list of `identificationCode` / `customizationValue` pairs | Lets a SIS display or act on specific values instead of parsing text. |
| Results can reference the student or staff member | No person references | Optional `studentReference` and `staffReference` | Lets a SIS route a result to the right person's record without first looking up the resource. |
| Resource type is named `resource` and has a defined format | `ValidationResourceType`, an Ed-Fi resource name | `resource`, the API path segment such as `/ed-fi/students` | Matches the Discovery API and token introspection; see [`resource` Instead of `resourceType`](#resource-instead-of-resourcetype). |
| The result signature has four parts | `ValidationRuleId` + `ValidationResourceId`, where the resource ID could be a natural key such as a StudentUniqueId or EducationOrganizationId | `ruleIdentifier` + `namespace` + `resource` + `resourceId`, where `resourceId` is the resource identifier | Rules are now keyed on two fields, and natural keys cannot represent every resource. See [Result Signature](#result-signature). |
| Rule sets are part of the API | The 2019 architecture defines a "validation rule set", but the API design has no resource for it | `ValidationRuleSet` resource; runs reference the rule set they executed | Lets clients see which rules run together, and brings in EdGraph's Job concept. See [Rule Sets](#rule-sets). |

## API Specifications

An OpenAPI specification will be published in this repository under
`api-specifications/` once the community has settled the design. Its starting
point is the Wisconsin DPI Validations API 1.0.0 with the changes described
above.

## Questions for the Community

1. **Snapshots of the rules a run evaluated.** Rules and rule sets change over
   time. Is the reference from a run to its rule set enough, or should each run
   also record the rules it actually evaluated, as EdGraph's per-run rule
   snapshot does?
2. **Run and rule counts.** EdGraph reports `totalCount` and `exceptionCount`
   on each run and on each rule within a run. This RFC leaves them out. The
   Ed-Fi standard avoids exchanging aggregate data: the
   [Extension Framework best practices](https://docs.ed-fi.org/reference/data-exchange/extensions-framework/)
   say to collect the underlying records rather than counts or totals, and
   stored counts can disagree with the records they summarize. The number of
   results for a run, a rule, or a rule within a run can be computed by
   counting results, for example
   `/validationResults?runIdentifier=...&ruleIdentifier=...`. The number of
   records a rule evaluated, as opposed to the number it flagged, is not
   available from results. Is leaving counts out the right choice, or does
   anyone need them in the API?
3. **Starting a run.** Wisconsin starts a run with `GET /validate`. Should the
   standard use `POST` to create a run instead, or leave starting runs out?
4. **A sequence as the artificial key.** This RFC keys `ValidationResult` on
   `resultSequenceNumber`, an increasing integer the validation engine assigns
   from its own sequence, so that the key also orders results and clients can
   retrieve only results newer than the last one they read. Is it acceptable
   to use a sequence as the artificial key? In particular, a host with more
   than one validation engine, as Wisconsin has for SIS and finance data,
   would need the engines to share one sequence, or the numbers would
   collide and would no longer give a single order.
5. **Results as an additive log.** Can results be treated as an append-only
   log? Each run adds new results; results are not deleted, except to correct
   errors in a rule's logic that produced results they should not have. A
   consuming system would then infer that an issue has been resolved when a
   later run of the same rule produces no result for that rule and
   `resourceId`. This avoids a deletes feed, but it differs from the 2021
   assumption that only the latest run's results are kept, and it means a
   client must know which rules a later run evaluated, since a missing result
   only shows the issue was resolved if the rule was actually run again (see
   question 1).
6. **Resources on the rule.** Each result already carries its own `resource`,
   which is the source of truth, since one rule can flag more than one kind of
   resource. Should `ValidationRule` also carry an optional list of the
   resources it covers, as pluralized endpoints, so clients know which
   resources have rules before any result arrives?
7. **Data Standard or extension?** Should this become part of a future Data
   Standard release, or an official Ed-Fi extension? This also decides the URL
   prefix, which is `ed-fi-xvalidations` in Wisconsin's implementation.

8. **Publishing rules through the API.** In Wisconsin's implementation, rules
   are read-only through the API and are loaded by the validation engine. For
   districts and the community to publish rules, should the API accept writes
   to `/validationRules` and `/validationRuleSets` from authorized clients,
   using namespace-based authorization so each client can publish only under
   its own namespace? Or should a shared repository publish through its own
   read-only instance of the API?
9. **The result-level `namespace`.** Wisconsin's `ValidationResult` has an
   optional `namespace` for limiting and routing results. It is separate from
   the rule's namespace, which the result carries in
   `validationRuleReference.namespace`. Now that every result requires an
   education organization, is the result-level `namespace` still needed? If it
   is, should it be renamed so the two are not confused?
10. **Optional rule status and severity.** This RFC makes `ruleStatusDescriptor`
   and `severityDescriptor` optional on `ValidationRule`, where Wisconsin
   requires both and the 2021 design required a severity on every result. This
   lets a publisher share a rule without fixing its status or severity, for
   example a community rule whose severity each adopting state decides. Is
   optional the right choice? If so, how should a consuming system treat a
   rule with no severity, and a rule with no status: as active, or as unknown?

## How to Respond

Please comment on the
[roadmap discussion](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
with your implementation context (state, vendor or LEA, and whether you use a
validations API today) and your answers to the questions above. Your feedback
will shape the final RFC submitted to the governance process.

## References

* [Validations API → Data Standard?](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
  (Ed-Fi Technology Roadmap discussion)
* [Ed-Fi Validation API Design](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495883/Ed-Fi+Validation+API+Design)
  (2019 special interest group)
* [Ed-Fi Data Validation Architecture](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495829/Ed-Fi+Data+Validation+Architecture)
* [TAG Meeting 2021-03-31 - Subgroup to Review Validations API Design](https://edfi.atlassian.net/wiki/spaces/GOV/pages/20333436/TAG+Meeting+2021-03-31+-+Subgroup+to+Review+Validations+API+Design)
* [Ed-Fi API Design Guidelines 4.0: Resource Identifiers](../api-guidelines/v4.0/API-DESIGN-GUIDELINES/RESOURCES.md#resource-identifiers)
