## Purpose

The Customer API is part of the OpenWealth APIs and standardises the exchange of customer information between a custody bank and an external party (typically a WealthTech such as a CRM or PMS). It is the contract used to drive the customer lifecycle end‑to‑end:

- **Customer onboarding** — creating a new customer relationship along with the associated persons.
- **Mandate / account opening** — opening a new investment mandate under an existing customer.
- **Reviews** — periodic KYC reviews and refreshes of customer data.
- **Modification of data** — targeted updates to existing customers, persons, mandates, powers of attorney, or correspondence settings.

The current version of the API focuses on natural persons; the structure supports the management of companies, complex structures but use cases have not been worked out in detail.

## Main resources

The API is organised around six main RESTful resources:

| Resource | Purpose |
|---|---|
| `customer` | The overall customer relationship held with the bank. |
| `person` | A natural (or legal) person involved in one or more customer relationships. |
| `mandate` | A mandate (e.g. discretionary, advisory, execution‑only) held under a customer. |
| `powerOfAttorney` | A power of attorney granted on a mandate to another person. |
| `correspondence` | Correspondence configuration (salutation, address, communication channels) for a mandate. |
| `document` | Documents associated with a customer, mandate or case. Endpoints for this resource will be added in a later step. |

Each resource has its own URL space (e.g. `/customers/{customerId}`, `/customers/{customerId}/mandates/{mandateId}`) and its own JSON schema under `components/schemas/`.

## Structured data contract limitations

The schemas in this API define a **structured data contract** between the sending and the receiving party. It is important to be explicit about what such a contract can and cannot cover. The API can only express in structured form what *every* participant in the ecosystem is able to produce and consume in structured form — i.e. data that is **mutually available and mappable** end‑to‑end. Anything that is not commonly mappable across all systems does not belong in the structured schema; it belongs in a linked artefact (document, questionnaire) attached to the case.

The contract is therefore deliberately the **intersection** of what producers and consumers can reliably exchange, not the union. Pushing the contract beyond this line creates fields that some systems cannot populate and others cannot interpret, which silently degrades data quality across the network.

### Guiding principles

The following principles define the boundary of the structured data contract:

1. **Mutual mappability** — an attribute is only included in the schema if every relevant party in the ecosystem can both produce it and interpret it without ambiguity. If a producer cannot supply it or a consumer cannot use it, it does not belong in the structured contract.
2. **Stable semantics over coverage** — fewer attributes with precise, agreed meaning are preferred over more attributes with fuzzy or system‑specific interpretation.
3. **Curated enumerations** — enumerated values represent agreed taxonomies, not a dump of every value seen in the wild. New values are added only when they have a shared meaning across the ecosystem; everything else uses the explicit `other` value, optionally accompanied by a free‑text override field (e.g. `typeOverride`, `additionalInformation`).
4. **Optionality reflects ecosystem reality** — an attribute is marked as required only if every consumer can rely on every producer to deliver it. Bank‑specific or jurisdiction‑specific requirements are *not* hardcoded as required at the contract level.
5. **No proprietary extensions in the core schemas** — bank‑specific, product‑specific or jurisdiction‑specific fields are not added to the shared schema. They are exchanged outside the structured payload, through linked artefacts referenced from the case.
6. **Extension via linked artefacts, not free‑form fields** — anything that falls outside the shared structured contract is captured as a document or a questionnaire attached to the case, rather than as free‑form data smuggled into the structured payload.
7. **Bank‑specific requirements are surfaced explicitly** — when the receiving party needs information that is not in the shared schema, it asks for it explicitly (see *Questionnaires as case outputs* below) rather than rejecting the case for missing data the consumer had no way of providing.

These principles deliberately keep the structured contract narrow. The trade‑off is that some information the bank needs cannot be carried in the structured payload — and that gap is closed through questionnaires.

### Questionnaires as case outputs

The case `outputList` is the natural place to surface a request for additional, bank‑specific information that is outside the structured contract. The same mechanism that exposes created or modified resources after a case progresses can be reused to expose a **questionnaire** the consumer must complete.

The pattern is:

1. The consumer opens a case (e.g. `addCustomer`, `addMandate`) and submits whatever it can express through the structured schema.
2. The bank evaluates the case and determines that additional, bank‑specific information is required (e.g. a tax declaration for a specific jurisdiction, a suitability questionnaire, a source‑of‑wealth deep‑dive).
3. The bank populates the case `outputList` with one or more entries pointing to a **questionnaire resource** — for example as an interactive online form or as a fillable PDF hosted by the bank.

   ```json
   {
     "outputList": [
       {
         "resourceType": "questionnaire",
         "resourceId": "q-suitability-2025-001",
         "resourceUri": "/questionnaires/q-suitability-2025-001"
       },
       {
         "resourceType": "document",
         "resourceId": "form-w8ben-blank",
         "resourceUri": "/documents/form-w8ben-blank.pdf"
       }
     ]
   }
   ```

4. The consumer fetches the referenced resources from `resourceUri`. Depending on the type:
   - an **online form** can be rendered directly in the consumer's UI (the bank exposes it as a URL the consumer can embed or redirect to) or completed by the end customer through a link;
   - a **PDF form** can be downloaded, filled in by the end customer, signed and re‑uploaded.
5. The completed questionnaire is returned to the bank as a document attached to the same case (via `documentList`), or — depending on the workflow — as a follow‑up case referencing the original one.
6. The bank picks up the completed questionnaire, continues processing the case and, once satisfied, transitions it to `approved` / `completed`.

This pattern preserves the boundary of the structured contract: data that *can* be exchanged structurally goes through the schema, data that *cannot* be exchanged structurally is exchanged as a referenced form whose lifecycle is anchored on the case. The consumer always knows, by inspecting the case, exactly what is still expected of them.

## Why a case‑centric workflow

For compliance reasons the lifecycle operations above cannot be modelled as plain synchronous CRUD calls on the underlying resources. Onboarding a customer, opening a mandate, or modifying KYC data typically requires the bank to perform validation, approval, and recording steps before the operation can be considered effective. The API therefore introduces an additional resource — the **`case`** — that acts as the workflow container for every such operation.

The pattern is:

1. The external party opens a **case** in a classic RESTful fashion (`POST /cases`).
2. The case carries the **intent** of the operation (`type`, e.g. `addCustomer`, `addMandate`, `modifyObject`, `removeObject`) and the **payload** of the operation in its `content` field.
3. The case is the meeting point between the two parties: the consumer drafts and submits it, the bank progresses it through its workflow (`draft` → `open` → `inProgress` → `pendingApproval` → `approved` / `rejected` → `completed` / `cancelled`).

This case‑centric approach keeps the API consumer in a familiar RESTful model while still allowing the bank to enforce its compliance workflow behind the scenes.

## Documents and case submission

Because every lifecycle operation flows through a case, the case is also the natural place to attach supporting evidence. While a case is in `draft` state the consumer can:

- Upload one or more **documents** to the case (KYC forms, identification, signed mandate, source‑of‑wealth evidence, etc.) via the `documentList`.
- Adjust the `content` payload until it is ready.
- **Submit** the case as an explicit action — moving it from `draft` into the bank's workflow.

Documents that are attached to the case become first‑class resources of their own once the case is completed, and remain linked to the resulting customer / mandate / person.

## Communicating outputs back to the consumer

A case produces results — typically one or more new or modified resources on the bank's side (a new customer, a new mandate, an updated person, an indexed document). The `Case` schema exposes two arrays for this:

- **`outputList`** — populated by the bank as the case progresses. Each entry references a resource that was created or modified by processing the case (`resourceType`, `resourceId`, `resourceUri`), so the consumer can fetch it directly without having to know the URL conventions in advance.
- **`documentList`** — the documents associated with the case, both those uploaded by the consumer and those generated by the bank.

Both fields make the case self‑describing: a consumer that retrieves a completed case knows exactly which resources were affected and where to fetch them.

## Embedding vs. referencing

Many of the API's relationships (e.g. customer ↔ person, mandate ↔ powerOfAttorney person, case ↔ content) can be expressed in two equivalent ways. The schemas are deliberately modelled to support both:

- **By object id** — pass only the identifier (e.g. `personId`, `customerId`) when the referenced resource already exists at the bank. This is the lightweight form used in look‑ups and updates.
- **By embedded object** — pass the full nested object (e.g. `person`, `customer`) when the referenced resource does not yet exist and should be created as part of the same case, or when the consumer wants to ship a complete snapshot.

For example, `PersonToCustomerRelation` exposes both a `personId` field and a `person` object; `PowerOfAttorney` exposes both `personId` and `person`. Producers and consumers can choose whichever form best fits the use case.

## Summary

- The API is **case‑driven**: every lifecycle operation is opened as a case, progressed through a defined workflow, and completed with a structured set of outputs.
- The main resources — **customer, person, mandate, powerOfAttorney, correspondence, document** — describe *what* is being managed; the **case** describes *how* and *when* changes are made.
- Documents can be attached to the case before submission, allowing the consumer to ship the operation and its supporting evidence together.
- The `outputList` and `documentList` give the consumer a complete picture of what the bank produced from a case.
- The schemas accept references either as embedded objects or as object ids, giving callers flexibility between full payloads and lightweight references.
