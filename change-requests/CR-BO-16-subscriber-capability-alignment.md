# CR-BO-16: Align Subscriber with Subscription and Service Management Capability

| Field | Value |
|---|---|
| **CR** | CR-BO-16 |
| **Title** | Align Subscriber with Subscription and Service Management Capability |
| **Status** | Proposed |
| **Layer** | L2 (Business Operating Model) |
| **Owner** | Emmanuel A. Otchere |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-21 |
| **Depends on** | CR-BO-13 (version integrity and cross-reference gates), CR-BO-15 (Subscriber admission) |
| **Related evidence** | CR-DEA-BC-62 (Subscription and Service Management capability admission); Party-Relationship Information Model tranche 1 corroboration |

## 1. Purpose

Resolve a cross-catalogue capability-alignment gap for the canonical Business Object **Subscriber**.

The Subscriber record currently lists Customer Management as its only entry in `capabilities_consumed`. The canonical, active **Subscription and Service Management** capability explicitly declares `business_object: Subscriber`, defines its scope as management of the subscriber and service-instance lifecycle, and records the subscriber/service-instance cluster as the demand signal for its admission.

The two records therefore express a direct, evidenced relationship that is not yet represented in the Subscriber record's capability bindings.

This CR proposes adding the canonical capability reference to Subscriber. It does not propose a new capability, a new Business Object, or a change to the capability definition.

## 2. Evidence

### 2.1 Subscriber Business Object

Canonical record: `objects:object-subscriber-muj94k`.

The record defines Subscriber as the party holding an active service subscription and distinguishes the service-bound user from the commercial Customer who may be the payer. It states that subscription, activation, usage and retention processes act on Subscriber, and that service instances and usage records attach to it.

Its current capability binding is:

- `capabilities:capability-customer-management-f3n8wb`

### 2.2 Subscription and Service Management capability

Canonical record: `capabilities:capability-subscription-and-service-management-p3n8rt`.

The capability:

- is `lifecycle_status: active`;
- declares `business_object: Subscriber`;
- defines its ability as managing the subscriber and service-instance lifecycle from order through activation, change, suspension and retirement;
- states that subscriber services and entitlements must remain accurate from acquisition through retirement;
- identifies Subscriber and Service Instance as its core stewardship scope;
- records evidence SRC-023, SRC-026 and SRC-027, including an eight-object canonical cluster with no owning capability at the time of the coverage-gap review;
- records a completed provenance ladder through canonical admission under CR-DEA-BC-62.

### 2.3 Why this is not a duplicate of Customer Management

Customer Management governs establishing, developing and ending relationships with parties the enterprise serves. Subscription and Service Management governs the subscriber and service-instance lifecycle and its operational entitlements.

The capability records themselves distinguish these scopes. Retaining Customer Management while adding Subscription and Service Management therefore expresses complementary capabilities, not a replacement or synonym.

### 2.4 Evidence boundary

This proposal does not add or modify `processes_involved`. The current process references on Subscriber resolve, but their records were found at candidate lifecycle/status during the Information Model corroboration review. Their maturity is insufficient for any process-binding expansion in this CR.

## 3. Proposed change

Add the following entry to `capabilities_consumed` on `entities/v1-alpha/subscriber-muj94k/objects-object-subscriber-muj94k.yaml`, preserving the existing Customer Management reference:

```yaml
capabilities_consumed:
  - capabilities:capability-customer-management-f3n8wb
  - capabilities:capability-subscription-and-service-management-p3n8rt
```

If approved, update the Subscriber README relationship list to show both capabilities. Update the aspects deep-dive only where necessary to explain the complementary capability responsibilities; do not alter its party identity, lifecycle or relationship semantics as part of this change.

## 4. Version and integrity requirements

Per [Versioning Policy](../docs/versioning.md), adding a capability binding is a reference change and requires a patch version bump in the same CR:

- Subscriber record version: `1.0.0 → 1.0.1`;
- content-addressed ID suffix remains unchanged;
- append a `provenance.change_history` entry for CR-BO-16;
- regenerate `reconciliation/version-manifest.yaml` using the repository generator;
- regenerate `CATALOG.yaml` and any affected generated documentation;
- do not change the catalog release version.

## 5. Acceptance criteria

- AC-01 The Subscriber record retains its existing Customer Management binding.
- AC-02 The canonical Subscription and Service Management capability is added as a second `capabilities_consumed` entry.
- AC-03 The Subscriber record version is bumped to `1.0.1`.
- AC-04 The Subscriber README accurately documents both capability relationships.
- AC-05 The Subscriber aspects document remains consistent with the record and does not imply that Subscription and Service Management owns the Subscriber's party identity.
- AC-06 The version manifest is regenerated; VER-001..003 pass.
- AC-07 The cross-reference gate resolves both capability IDs at sibling catalog HEAD (XREF-001..002).
- AC-08 Schema, ID-system, entity-system, authorship, CST, catalogue-index and all other repository gates pass.
- AC-09 No process references, Information Model attributes, Business Object relationships or capability definitions are changed.

## 6. Out of scope

- Promoting or changing any Business Process record.
- Adding Subscription, Service Instance, Usage Record or Billing Account as typed relationships on Subscriber.
- Changing Customer Management or Subscription and Service Management capability definitions.
- Changing Subscriber party identity, identifier, business state, lifecycle or ECF placement.
- Changing the Subscriber Information Model or any of the nine Information Model artefacts.
- Any generic Party identity model or shared party identifier decision.

## 7. Decision requested

Approve or reject the addition of Subscription and Service Management to Subscriber's `capabilities_consumed`, alongside the existing Customer Management capability.

On approval, implement the record, paired documentation, version and generated-index updates in this same CR. No canonical record change is made by this proposal alone.
