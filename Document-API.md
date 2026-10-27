The Documents API is part of the OpenWealth APIs and standardises how documents are exchanged between an external party (typically a WealthTech such as a CRM, PMS or onboarding platform) and a custody bank. It covers the full document lifecycle within a business process: registering a document, uploading its content, submitting it to the bank, and retrieving documents and their status later on.

Typical use cases are:

- **Supporting evidence for lifecycle operations** — KYC forms, identification documents, signed mandate agreements or source‑of‑wealth evidence that accompany an onboarding, a mandate opening or a data change.
- **Forms and instructions** — signed forms that trigger a process on the bank's side, e.g. a payment instruction or a declaration of beneficial ownership.
- **Document retrieval** — downloading documents attached to a case, for example account statements or forms provided by the bank.

Unlike the [Customer](customer-api), [Custody](custody-api) and [Trading](trading-api) APIs, the Documents API is **not a standalone business API**. It is a *plugin*: a small, self‑contained set of endpoints designed to be integrated into existing business APIs, so that every API handling cases exposes documents in the same way.

> **Status:** `1.0.0-draft`. The specification is located in [`src/documents`](https://github.com/OpenWealth/OpenWealth/tree/main/src/documents).

## Main resources

The API is organised around two RESTful resources:

| Resource | Purpose |
|----------|---------|
| `case` | A lifecycle process (e.g. an onboarding, a review or the processing of a form) that acts as the container for all related documents. |
| `document` | A file attached to a case. A document consists of **metadata** (type, format, name, dates, …) and **binary content**, which are managed separately. |

Documents always live under a case — `/cases/{caseId}/documents/{documentId}` — so that every document is anchored to the business process it belongs to.

## Why documents are attached to cases

Documents rarely stand on their own. A passport copy is needed *because* a customer is being onboarded; a signed form is sent *because* the bank should act on it. For compliance reasons the bank must also be able to validate, approve and record the documents before they become effective.

The Documents API therefore follows the same case‑centric pattern as the [Customer API](customer-api#why-a-casecentric-workflow):

1. The external party opens a **case** in a classic RESTful fashion (`POST /cases`).
2. The case carries the intent of the process in its `type` (e.g. `mandateOpening`, `SPVForm`) and any type‑specific information in its `content` field.
3. Documents are attached to the case while it is being prepared.
4. The case is **submitted** as an explicit action, handing it over to the bank's workflow.
5. The bank progresses the case and reports back via the case `status`, `statusReasonList` and `outputList`. If something is missing, the bank returns the case with `actionRequired`, so the consumer can add documents and submit again.

This keeps the consumer in a familiar RESTful model while allowing the bank to enforce its workflow behind the scenes.

## Document upload workflow

Uploading documents follows a fixed sequence:

```mermaid
sequenceDiagram
    participant C as Consumer
    participant B as Bank

    C->>B: POST /cases
    B-->>C: 201 Created (caseId)

    loop for each document
        C->>B: POST /cases/{caseId}/documents (metadata)
        B-->>C: 201 Created (documentId)
        C->>B: PUT /cases/{caseId}/documents/{documentId}/content (binary)
        B-->>C: 204 No Content
    end

    C->>B: POST /cases/{caseId}/actions/submit
    B-->>C: 202 Accepted
```

1. **Create a case** — `POST /cases`
   Create the case that acts as the container for all related documents. Use the `content` property for type‑specific, context‑relevant information — its structure is flexible and depends on the case type (e.g. mandate opening details, client identifiers or workflow‑specific fields).

2. **Attach document metadata** — `POST /cases/{caseId}/documents`
   For each document, register a metadata record on the case. The response returns the `documentId` used in the following steps. One or more documents can be attached to the same case.

3. **Upload the binary content** — `PUT /cases/{caseId}/documents/{documentId}/content`
   For each document, upload the raw file as `application/octet-stream`. Chunked uploads are not supported.

4. **Submit the case** — `POST /cases/{caseId}/actions/submit`
   Once all documents are uploaded, trigger the `submit` action to hand the case over to the bank; the case moves from `draft` to `submitted`. The same endpoint supports `cancel` to withdraw the case. Actions are processed asynchronously and answered with `202 Accepted`.

### Why metadata and content are separated

Splitting metadata from content keeps both parts simple:

- The metadata is plain JSON and can be validated, listed and updated (`PUT`) without transferring the file again.
- The content is transferred as a raw binary stream, without Base64 encoding or multipart envelopes, which keeps payloads small and implementations straightforward.
- Listing the documents of a case (`GET /cases/{caseId}/documents`) returns metadata only; the content is downloaded on demand (`GET …/content`).

## Example: submitting a signed form

The repository contains a complete example in [`components/examples/SPVformT`](https://github.com/OpenWealth/OpenWealth/tree/main/src/documents/components/examples/SPVformT), in which a payment instruction form is submitted together with structured data.

**1. Create the case** — the structured data of the form goes into `content`:

```json
{
  "type": "SPVForm",
  "title": "Payment instruction for Client Stark",
  "content": {
    "client": {
      "number": "0035260",
      "name": "Stark",
      "iban": "CH93 0076 2011 6238 5295 7"
    },
    "beneficiary": { "lastname": "Doe", "firstname": "John", "countryCode": "LI" },
    "fiduciary": { "name": "FIRST ADVISORY TRUST REG." }
  }
}
```

**2. Attach the document metadata:**

```json
{
  "type": "CONT",
  "format": "DPDF",
  "fileName": "SPVFormT.pdf"
}
```

**3. Upload** the signed PDF to `PUT /cases/{caseId}/documents/{documentId}/content`, and **4. submit** the case with `POST /cases/{caseId}/actions/submit`.

## The case

A case describes *what* process is running and *where* it stands.

| Property | Description |
|----------|-------------|
| `type` | The type of lifecycle process (e.g. `mandateOpening`). **Required.** |
| `title` | A short descriptive title. **Required.** |
| `description` | Additional context for the case. |
| `dueDate` | Target completion date. |
| `content` | Type‑specific payload. Its structure depends on the case `type`. |
| `status` | Current status in the lifecycle (read‑only, see below). |
| `statusReasonList` | Reasons explaining the current status (read‑only). |
| `outputList` | Resources created or modified by processing the case (read‑only). |
| `createdDateTime`, `updatedDateTime`, `completedDateTime` | Timestamps maintained by the bank (read‑only). |

### Case lifecycle

The case lifecycle is the same as in the [Customer API](customer-api#case-lifecycle). The `status` is read‑only. It changes only through the bank's workflow or through the `submit` and `cancel` actions (`POST /cases/{caseId}/actions/{action}`).

```mermaid
stateDiagram-v2
    direction LR

    [*] --> draft : POST /cases
    draft --> submitted : submit

    submitted --> inProgress : bank
    submitted --> actionRequired : bank
    submitted --> cancelled : cancel

    actionRequired --> submitted : submit
    actionRequired --> cancelled : cancel

    inProgress --> actionRequired : bank
    inProgress --> pendingApproval : bank
    inProgress --> rejected : bank
    inProgress --> cancelled : cancel (bank accepts)

    pendingApproval --> inProgress : bank
    pendingApproval --> approved : bank
    pendingApproval --> rejected : bank
    pendingApproval --> cancelled : cancel (bank accepts)

    approved --> completed : bank

    rejected --> [*]
    completed --> [*]
    cancelled --> [*]
```

| Status | Meaning |
|--------|---------|
| `draft` | Created by the consumer and not yet submitted. |
| `submitted` | Submitted by the consumer and waiting to be picked up by the bank. |
| `actionRequired` | Returned by the bank because further information or documents are needed (see `statusReasonList` and `outputList`). |
| `inProgress` | Being processed by the bank. |
| `pendingApproval` | Processed by the bank and waiting for internal approval. |
| `approved` | Approved by the bank; the resulting resources are being set up. |
| `rejected` | Final. Declined by the bank (see `statusReasonList`). |
| `completed` | Final. Processing finished; created or modified resources are listed in `outputList`. |
| `cancelled` | Final. Withdrawn by the consumer. |

The status determines which operations are allowed:

| Status | Update case (`PUT`) | Add / change documents | `submit` | `cancel` |
|--------|---------------------|------------------------|----------|----------|
| `draft` | ✅ | ✅ | ✅ | – |
| `submitted` | – | – | – | ✅ |
| `actionRequired` | ✅ | ✅ | ✅ | ✅ |
| `inProgress` | – | – | – | request |
| `pendingApproval` | – | – | – | request |
| `approved`, `rejected`, `completed`, `cancelled` | – | – | – | – |

A `cancel` in `inProgress` or `pendingApproval` is a request the bank may decline; the status then stays unchanged and the reason is given in `statusReasonList`. Operations that are not allowed in the current status are answered with `409 Conflict`. In particular, documents can no longer be added or changed once the case is submitted, unless the bank returns it with `actionRequired`.

### Communicating results back to the consumer

Two read‑only arrays make a case self‑describing:

- **`statusReasonList`** — set by the bank to explain the current status, for example which value or document is missing when the case is in `actionRequired`, or why it was rejected. Each entry has a `type` (`missingValue`, `invalidValue`, `notAllowedValue`, `missingDocument`, `other`), a human‑readable `description` and optionally an `objectPath` — a [JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901) to the affected property:

  ```json
  {
    "type": "missingDocument",
    "description": "Signed W-8BEN form is missing."
  }
  ```

- **`outputList`** — populated by the bank as the case progresses. Each entry references a resource that was created or modified (`type`, `id`, `uri`), so the consumer can fetch it directly without knowing the URL conventions in advance:

  ```json
  {
    "type": "customer",
    "id": "3f1c6a3e-9b7e-4f8b-a7c9-1d2e4a8c6b5f",
    "uri": "/customers/3f1c6a3e-9b7e-4f8b-a7c9-1d2e4a8c6b5f"
  }
  ```

## The document

The document metadata follows ISO 20022 conventions so that document types and formats are interpreted the same way by every party.

| Property | Description |
|----------|-------------|
| `type` | Document type as an ISO 20022 external code (max. 4 characters, e.g. `CONT` for contract). **Required.** |
| `format` | File format as an ISO 20022 external code (max. 4 characters, e.g. `DPDF` for PDF). |
| `name` | Human‑readable name, e.g. "Account Statement ABC September 2023". |
| `fileName` | Technical file name, e.g. `acct_stmt_ABC_23-09.pdf`. |
| `identification` | Identification of the document or the template it is based on. |
| `issueDate`, `expiryDate` | Validity of the document, e.g. for identification documents. |
| `languageCode` | Language of the document, e.g. `en`. |
| `relatedResource` | The resource the document relates to, such as a case, customer or mandate (read‑only). |
| `id`, `createdDateTime`, `updatedDateTime` | Maintained by the bank (read‑only). |

The external code lists for `type` and `format` can be downloaded from [iso20022.org](https://www.iso20022.org/catalogue-messages/additional-content-messages/external-code-sets).

## Endpoints

### Cases

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/cases` | `getCases` | List the cases accessible to the querying user (paginated). |
| `POST` | `/cases` | `createCase` | Create a new case. |
| `GET` | `/cases/{caseId}` | `getCaseById` | Retrieve a case. |
| `PUT` | `/cases/{caseId}` | `updateCaseById` | Update a case. |
| `POST` | `/cases/{caseId}/actions/{action}` | `actionOnCase` | Trigger `submit` or `cancel`. Returns `202 Accepted`. |

### Documents

| Method | Path | Operation | Description |
|--------|------|-----------|-------------|
| `GET` | `/cases/{caseId}/documents` | `getDocuments` | List the documents of a case with their metadata (paginated). |
| `POST` | `/cases/{caseId}/documents` | `addDocument` | Register the metadata of a new document. |
| `GET` | `/cases/{caseId}/documents/{documentId}` | `getDocument` | Retrieve the metadata of a document. |
| `PUT` | `/cases/{caseId}/documents/{documentId}` | `updateDocument` | Replace the metadata of a document. Returns the updated document. |
| `PUT` | `/cases/{caseId}/documents/{documentId}/content` | `uploadDocumentContent` | Upload the binary content, replacing any existing content. Returns `204 No Content`. |
| `GET` | `/cases/{caseId}/documents/{documentId}/content` | `getDocumentContent` | Download the binary content as `application/octet-stream`. |

### Common conventions

- **Updates use `PUT`** — cases and document metadata are updated with full replacement semantics: the complete object must be sent, and properties that are omitted are removed. Read‑only properties (`id`, timestamps, `status`, …) are ignored. The API deliberately has no `PATCH` operations, so that every update is idempotent and safe to retry.
- **Correlation‑Id** — every request may carry a `Correlation-Id` header, which is echoed in the response for tracing across services.
- **Pagination** — the list endpoints (`GET /cases`, `GET /cases/{caseId}/documents`) use cursor‑based pagination via the `cursor` and `limit` query parameters. When more results are available, the cursor for the next page is returned in the `Next-Cursor` response header.
- **Errors** — error responses use the shared OpenWealth error model from `src/generics` (`400`, `401`, `403`, `404`, `405`, `409`, `500`, `501`, `503`). `409 Conflict` signals an operation that is not allowed in the current case status.

## Integrating the plugin into a business API

Because the Documents API is a plugin, a business API such as the Customer API reuses its paths and schemas instead of defining its own document handling. The [Customer API](customer-api#documents-and-case-submission), for example, manages the documents of a case via `/cases/{caseId}/documents`, so a consumer uses exactly the same calls to attach a passport to a customer onboarding as it would for any other case type.

For API designers this means:

- Reference the `paths/` and `components/` of `src/documents` rather than copying them.
- Define the case `type` values and the structure of `content` that are relevant for the business API.
- Keep structured business data in the business API's schemas, and use documents for everything that is not commonly mappable across all systems (see [Structured data contract limitations](customer-api#structured-data-contract-limitations)).

## Summary

- The Documents API is a **plugin** that gives every OpenWealth business API one consistent way of handling documents.
- Documents are always attached to a **case**, which anchors them to a business process and to the bank's workflow.
- Uploading follows four steps: **create case → add metadata → upload content → submit**.
- The case follows the same **lifecycle as in the Customer API**; documents can only be added or changed in `draft` and `actionRequired`.
- **Metadata and content are separated**: metadata is JSON, content is a raw binary stream. Both are updated with `PUT`.
- Document `type` and `format` use **ISO 20022 external codes**.
- The case reports back through `status`, `statusReasonList` and `outputList`, so the consumer always knows what the bank expects or has produced.
