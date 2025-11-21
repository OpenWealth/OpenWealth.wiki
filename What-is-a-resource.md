_A **resource** is any piece of information that your API makes available — something that can be uniquely identified, represented, and manipulated using standard HTTP methods._

Think of it as a *thing* in your domain — like an **task**, **report**, **patient**, or **document** — that has its own **identity (id)** and **URL (URI)**.

## Key Aspects of a Resource

| Aspect | Description | Example |
| ----- | ----- | ----- |
| **Identity** | Every resource has a stable identifier (usually an id or a URI). | `/transactions/trx-104f9b7a` |
| **Representation** | A resource is accessed or exchanged as a structured data representation (like JSON). | `{ "id": "trx-104f9b7a", "name": "Buy Apple Transaction" }` |
| **Addressability** | Each resource has its own unique URL. | `GET /transactions/trx-104f9b7a` |
| **Manipulation through representations** | Clients modify resources by sending updated representations. | `PUT /transactions/trx-104f9b7a` |
| **Links and relationships** | Resources can link to other related resources, forming a connected graph. | `"links": { "/accounts/acc-123/transactions" }` |
| **Statelessness** | Each request contains all info needed to act on a resource (server doesn’t remember state). | Every request includes auth \+ data. |
| **Uniform interface** | Use standard HTTP verbs to interact: GET, POST, PUT, DELETE, etc. | `DELETE /transactions/trx-104f9b7a` removes the resource |
| **Discoverability (HATEOAS)** | Clients can navigate to related resources using provided links. | `"self": "/transactions/trx-104f9b7a"` |

A **resource** is the core building block of a RESTful API.  
It represents a domain object — like an account or transaction — that can be uniquely identified by a URI, represented in a standard format (like JSON), and manipulated using HTTP methods.  
Resources are connected through links, forming an interconnected web of accessible data.

## The **ID Property**

In a RESTful API, the id property represents the **stable, unique identity** of a resource, distinct from its URL and independent of its current representation.  
It must be **immutable**, **unique within scope**, and **consistently serializable**.  
Events and relationships should refer to resources by id (and optionally href) rather than embedding data.

| Aspect | Description | Good Practice |
| ----- | ----- | ----- |
| **Identity vs Representation** | The id identifies the *resource itself*, not a specific representation of it. | The id should remain stable even if representations (formats, fields) change. |
| **Uniqueness and Scope** | Each resource has a unique identifier **within its resource type**. | Use globally unique IDs *only if required* (e.g., UUIDs, URNs). Otherwise, ensure local uniqueness (e.g., `/transactions/{id}`). |
| **Location Independence** | The id is conceptually distinct from the resource’s URL. The URL is a *locator*, not the identity itself. | Prefer returning both: id (logical identifier) and self link (canonical URI). |
| **Stability and Immutability** | IDs should be *stable over time* — they shouldn’t change even if other attributes of the resource change. | Treat id as immutable; changing it means creating a new resource. |
| **Opaque vs Meaningful** | An id can be opaque (like a UUID) or meaningful (like an order number). | Favor *opaque* IDs — don’t encode business logic (e.g., avoid `/transactions/2024-BALGRIST-TASK/123`). |
| **Client Interaction** | The id is the key handle clients use to retrieve, update, or delete a resource. | Include id in all read/write responses and use it in path-based endpoints. |
| **Security and Guessability** | Exposed IDs can reveal information or enable scraping. | Avoid sequential numeric IDs for sensitive domains — prefer random or hashed identifiers. |
| **Serialization and Type** | Decide how IDs appear in representations. | Use consistent formats — e.g., always strings in JSON (`"id": "trx-104f9b7a`"), not integers. |
| **Linking and Relationships** | The id ties together linked resources — events, references, subresources. | Use id consistently in links: `{"link": "/transactions/{id}"}`. If embedding, use "id" \+ "href". |
| Versioning and Lifecycles** | IDs may persist across system versions, but not across resource lifecycles. | If versioning resources (e.g., `/v2/transactions`), keep the same id semantics across versions. |

### Example resource representation:

```json
{ 
  "id": "acc-104f9b7a",
  "type": "task",
  "name": "External Service Request Task",
  "links": {
    "self": "/transactions/trx-104f9b7a",
    "clinical-reports": "/clinical-reports?taskId=trx-104f9b7a"
  }
}
```

* id: **stable**, **opaque**, **string**  
* links.self: canonical URL (location)  
* Resource can move or be replicated — but its id remains constant

## Design Guidelines

1. **Always include** id **in responses** (not just in URLs).  
   → Clients shouldn’t have to parse URLs to find resource identifiers.  
2. **Never reuse an** id once a resource is deleted.  
   → Avoid confusion or cache issues.  
3. **Treat** id **as non-editable** by clients.  
   → Clients POST to create new resources, but cannot PUT with their own IDs unless you explicitly design for that.  
4. **Expose only stable IDs in events or webhooks.**  
   → Event messages should refer to id \+ href, not embed full objects.

## Example: Event-driven RESTful systems

If your system emits events (like account.updated or transaction.created):

Event payload example:

```json
{
  "type": "transaction.updated",
  "timestamp": "2025-11-10T10:00:00Z",
  "data": {
    "id": "trx-104f9b7a",
    "href": "/transactions/trx-104f9b7a"
  }
}
```

The event refers to the **resource identity**, not the full state.  
Clients use that id (and href) to retrieve the latest resource representation when ready.

