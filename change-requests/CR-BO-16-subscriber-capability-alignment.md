# CR-BO-16: Align Subscriber with Subscription and Service Management Capability

| Field | Value |
|---|---|
| **CR** | CR-BO-16 |
| **Title** | Align Subscriber with Subscription and Service Management Capability |
| **Status** | Merged |
| **Layer** | L2 (Business Operating Model) |
| **Owner** | Emmanuel A. Otchere |
| **Author** | Emmanuel A. Otchere |
| **Date** | 2026-12-21 |
| **Depends on** | CR-BO-13 (version integrity and cross-reference gates), CR-BO-15 (Subscriber admission) |
| **Related evidence** | CR-DEA-BC-62 (Subscription and Service Management capability admission); Party-Relationship Information Model tranche 1 corroboration |

## 1. Purpose

Resolve the evidenced cross-catalogue capability-alignment gap for the canonical Business Object **Subscriber**.

The canonical, active **Subscription and Service Management** capability explicitly declares `business_object: Subscriber`, defines its scope as management of the subscriber and service-instance lifecycle, and records the subscriber/service-instance cluster as the demand signal for its admission. The Subscriber record therefore now represents this direct relationship in its capability bindings.

This CR implements the addition of the canonical capability reference. It does not create a capability or Business Object, nor change the capability definition.

## 2. Evidence

### 2.1 Subscriber Business Object

Canonical record: `objects:object-subscriber-muj94k`.

The record defines Subscriber as the party holding an active service subscription and distinguishes the service-bound user from the commercial Customer who may be the payer. It states that subscription, activation, usage and retention processes act on Subscriber, and that service instances and usage records attach to it.

### 2.2 Subscription and Service Management capability

Canonical record: `capabilities:capability-subscription-and-service-management-p3n8rt`.

The capability:
- is `lifecycle_status: active`;
- declares `business_object: Subscriber`;
- defines its ability as managing the subscriber and service-instance lifecycle from order through activation, change, suspension and retirement;
- identifies Subscriber and Service Instance as its core stewardship scope; and
- records a completed provenance ladder through canonical admission under CR-DEA-BC-62.

### 2.3 Complementarity with Customer Management

Customer Management governs establishing, developing and ending relationships with parties the enterprise serves. Subscription and Service Management governs the subscriber and service-instance lifecycle and its operational entitlements.

Both bindings are retained because these are complementary responsibilities, not replacements or synonyms.

### 2.4 Evidence boundary

No `processes_involved` references were added or modified. The existing process references remain unchanged; their maturity was insufficient to justify process-binding expansion in this CR.

## 3. Implemented change

The Subscriber record at `entities/v1-alpha/subscriber-muj94k/objects-object-subscriber-muj94k.yaml` now contains both capability references:

```yaml
capabilities_consumed:
  - capabilities:capability-customer-management-f3n8wb
  - capabilities:capability-subscription-and-service-management-p3n8rt
```

The paired Subscriber README documents the distinct, complementary responsibilities and explicitly avoids implying that Subscription and Service Management owns Subscriber party identity. The aspects deep-dive, party identity, lifecycle semantics and ECF placement remain unchanged.

## 4. Version and integrity

Per [Versioning Policy](../docs/versioning.md), the capability-reference change is accompanied by a patch version increment:
- Subscriber record version: `1.0.0 → 1.0.1`;
- content-addressed ID suffix unchanged;
- `provenance.change_history` records CR-BO-16;
- `reconciliation/version-manifest.yaml` regenerated; and
- `CATALOG.yaml` regenerated without changing the catalog release version.

## 5. Acceptance criteria

- [x] AC-01 Customer Management binding retained.
- [x] AC-02 Canonical Subscription and Service Management binding added.
- [x] AC-03 Subscriber record version incremented to 1.0.1.
- [x] AC-04 Subscriber README documents both capability relationships.
- [x] AC-05 Documentation does not assign Subscriber party-identity ownership to Subscription and Service Management.
- [ ] AC-06 Version manifest regenerated and VER-001..003 checked.
- [ ] AC-07 Both capability references resolve at sibling catalog HEAD (XREF-001..002).
- [ ] AC-08 Repository validation and conformance gates checked.
- [x] AC-09 No process references, Information Model attributes, Business Object relationships or capability definitions changed.

## 6. Out of scope and preserved boundaries

- No Business Process promotion or change.
- No new typed relationships to Subscription, Service Instance, Usage Record or Billing Account.
- No change to either capability definition.
- No change to Subscriber party identity, identifier, business state, lifecycle or ECF placement.
- No Information Model or Information Model artefact changes.
- No generic Party identity model or shared party-identifier decision.

## 7. Decision record

**Approved for implementation by the repository owner on 2026-12-21.** This CR records the approved change and its implementation. Its merged status is effective with the merge of the implementing pull request.
