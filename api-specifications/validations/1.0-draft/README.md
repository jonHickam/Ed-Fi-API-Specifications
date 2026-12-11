# Ed-Fi Validations API 1.0 (Draft)

> [!NOTE]
> This is a draft for community comment. It is in PROPOSED status.

The Ed-Fi Validations API lets source systems, such as a Student Information
System, retrieve the results of level 2 data validations: business rules
that are evaluated asynchronously after data has been submitted to an Ed-Fi
API. It exposes the validation rules, the validation runs, and the validation
results those runs produce.

* [OpenAPI specification](validations-api-1.0.yaml)

## Background

* [Validations API → Data Standard?](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
  (Ed-Fi Technology Roadmap discussion)
* [Ed-Fi Validation API Design](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495883/Ed-Fi+Validation+API+Design)
  (2019 special interest group)
* [Ed-Fi Data Validation Architecture](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495829/Ed-Fi+Data+Validation+Architecture)
* [TAG Meeting 2021-03-31 - Subgroup to Review Validations API Design](https://edfi.atlassian.net/wiki/spaces/GOV/pages/20333436/TAG+Meeting+2021-03-31+-+Subgroup+to+Review+Validations+API+Design)

## Baseline

At its 2026-06-24 meeting, the Technical Advisory Group recommended starting
from the Wisconsin DPI model and incorporating the principles behind EdGraph's
work without breaking its core functionality. This draft therefore begins as
the Wisconsin DPI Validations API 1.0.0, with the server addresses and
Wisconsin-specific wording removed.

## Result signature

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
| `validationRuleReference.ruleSource` | Who authored the rule, for example the state or a district. Rules are keyed on both fields, so the same `ruleIdentifier` can exist in more than one source. |
| `resource` | The Ed-Fi API resource the result is about, as its API path segment, for example `/ed-fi/studentSectionAssociations`. Any resource can appear here, including extensions. |
| `resourceId` | The resource identifier (`id`) of the record the result is about, as the Ed-Fi API returns it. Earlier Ed-Fi API guidelines called this identifier a UUID; the [4.0 guidelines](../../../api-guidelines/v4.0/API-DESIGN-GUIDELINES/RESOURCES.md#resource-identifiers) call it a unique identifier and do not prescribe its format. |

Notes:

* **`resultIdentifier` is not part of the signature.** It is an artificial key
  for one result. A later run that flags the same issue produces a new
  `resultIdentifier`, so it cannot be used to match results across runs. The
  same is true of a result's API `id`.
* **Why `resourceId` is the resource identifier and not a natural key.** Many
  resources have composite natural keys. A `studentSectionAssociation`, for
  example, is identified by the student, the five parts of the section's key,
  and a begin date, which do not fit one field in a consistent way. Every
  resource has a resource identifier, so the signature has the same shape for
  every resource, and a client can retrieve the record at
  `{resource}/{resourceId}` on the host's Data Management API.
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
* **Open question:** whether a rule may raise more than one result for the
  same record in one run. If it may, those results share a signature, and
  either the specification needs to rule this out or the signature needs
  another element.

## Differences from the Wisconsin DPI Validations API

Compared with the Wisconsin DPI Validations API 1.0.0 (`/validations/v1`).

| Change | Wisconsin DPI | This draft | Rationale |
| --- | --- | --- | --- |
| Rule category is a descriptor | `ValidationRule.category`, free text; `category` filter on `/validationRules` | `ValidationRule.validationRuleCategoryDescriptor`; new `/validationRuleCategoryDescriptors` endpoints; `validationRuleCategoryDescriptor` filter on `/validationRules` | Gives rules a shared, controlled vocabulary for subject-matter grouping (for example Student Demographics, Special Education, Attendance), consistent with severity, rule status, and run status, which are already descriptors. |
| Result field `resourceType` renamed to `resource` | `ValidationResult.resourceType`, free text with no defined format; `resourceType` filter on `/validationResults` | `ValidationResult.resource`, the API path segment such as `/ed-fi/students`; `resource` filter on `/validationResults` | Ed-Fi specifications already name this concept `resource`, with the path as its value: the Discovery API `dependencies` list and OAuth token introspection both use `"resource": "/ed-fi/students"`. Using the same name and format lets a host check the value against its Discovery `dependencies` list, extensions included. This is a breaking change for existing Wisconsin clients. |
| `resourceId` is the resource identifier | "The unique identifier in the ODS that is used to reference a specific resource. Examples include an Id, StudentUniqueId or EducationOrganizationId."; up to 100 characters | The resource identifier (`id`) of the record, up to 255 characters | A natural key cannot represent resources with composite keys, such as `studentSectionAssociations`, in a consistent way, and the result signature needs one form for every resource. 255 characters is the maximum length of a resource identifier in the Ed-Fi API Design Guidelines 4.0. See [Result signature](#result-signature). |
| `resultIdentifier` described as an artificial key | "This is a unique id for the validation result." | Says that a later run produces a new `resultIdentifier` for the same issue, and that it must not be used to match results across runs | Prevents clients from de-duplicating on it. See [Result signature](#result-signature). |

## Differences from the EdGraph Validation Results API

Compared with the EdGraph model as summarized in the
[roadmap discussion](https://github.com/Ed-Fi-Alliance-OSS/Ed-Fi-Technology-Roadmap/discussions/54)
(Job, Run, Rule, Record).

| Change | EdGraph | This draft | Rationale |
| --- | --- | --- | --- |
| Rule category is a descriptor | `Rule.category`, free text | `ValidationRule.validationRuleCategoryDescriptor` | As above: a shared vocabulary for subject-matter grouping. |
| Results require an education organization | No education organization on `Record` or `Run`; `Record.namespace` only, so rules need not be tied to an education organization | `ValidationResult.educationOrganizationReference` is required; `namespace` is optional. `ValidationRuleRun` has an optional `educationOrganizationReference` | Required to help prevent data breaches. Validation results identify students and staff and carry details about their records, so they need the same education-organization-based authorization as the rest of the Ed-Fi API. Without an education organization, a client authorized for one district could read results about students in another. The 2021 TAG subgroup made it required for the same reason, and Wisconsin requires it in practice. An implementation that does not need to divide results by education organization, such as EdGraph, can default it to the district or state education agency `educationOrganizationId` associated with the ODS. |
| Result field `resourceType` renamed to `resource` | `Record.resourceType`, alongside `resourceUrl` | `ValidationResult.resource`, the API path segment such as `/ed-fi/students`; no separate URL | Matches the Discovery API and token introspection naming. With `resource` as the path, a client can build the URL itself from the host's `dataManagementApi` address, for example `.../data/v3/ed-fi/students/{resourceId}`, because `resourceId` is the resource identifier. |

## Differences from the 2021 design

Compared with the
[Ed-Fi Validation API Design](https://edfi.atlassian.net/wiki/spaces/ESIG/pages/25495883/Ed-Fi+Validation+API+Design)
(2019 special interest group), as revised at the
[2021-03-31 TAG subgroup review](https://edfi.atlassian.net/wiki/spaces/GOV/pages/20333436/TAG+Meeting+2021-03-31+-+Subgroup+to+Review+Validations+API+Design),
which made `EducationOrganizationId` required. Most of these changes come from
the Wisconsin DPI implementation, which grew out of that design.

| Change | 2021 design | This draft | Rationale |
| --- | --- | --- | --- |
| Rules are a resource of their own | A result carries only a `ValidationRuleId`; there is no rule resource | `/validationRules`, keyed on `ruleIdentifier` + `ruleSource`, with descriptions, `helpUrl`, status, `externalRuleId`, and the validation logic and its type | A SIS needs to show users what a rule means and how to fix it, without repeating that text on every result. `ruleSource` lets rules from more than one author, such as the state and a district, live side by side. |
| Severity and category move from the result to the rule | `ValidationSeverity` (restricted list) and `ValidationCategory` (descriptor) on each result | `severityDescriptor` (required) and `validationRuleCategoryDescriptor` on `ValidationRule` | Every result of a rule has the same severity and category, so they belong to the rule. Severity becomes a descriptor, like the other code sets. |
| Run status is a descriptor | `ValidationRunStatus`, a restricted list: Running, Finished, Stopped-manual, Stopped-Error | `runStatusDescriptor` | Consistent with the other code sets, and lets implementations add values. |
| Runs record where and how they ran | `ValidationRunId` (integer), start, finish and status | `runIdentifier` (string), plus `host`, `validationEngine` and an optional `educationOrganizationReference` | Supports more than one validation engine per host, as Wisconsin runs for SIS and finance data, and runs scoped to one education organization. |
| A result's run is optional | `ValidationRunId` mandatory on each result | `validationRuleRunReference` optional | The 2019 requirements also allow results from systems other than the validation engine, which may not belong to a run. |
| Result details are structured | `ValidationDetails`, mandatory free text | `additionalContext`, an optional list of `identificationCode` / `customizationValue` pairs | Lets a SIS display or act on specific values instead of parsing text. |
| Results can reference the student or staff member | No person references | Optional `studentReference` and `staffReference` | Lets a SIS route a result to the right person's record without first looking up the resource. |
| Resource type is named `resource` and has a defined format | `ValidationResourceType`, an Ed-Fi resource name | `resource`, the API path segment such as `/ed-fi/students` | Matches the Discovery API and token introspection; see the Wisconsin section above. |
| The result signature has four parts | `ValidationRuleId` + `ValidationResourceId`, where the resource ID could be a natural key such as a StudentUniqueId or EducationOrganizationId | `ruleIdentifier` + `ruleSource` + `resource` + `resourceId`, where `resourceId` is the resource identifier | Rules are now keyed on two fields, and natural keys cannot represent every resource. See [Result signature](#result-signature). |
| Clients can start a run | Not covered | `GET /validate` triggers a validation run | Carried over from Wisconsin. |
