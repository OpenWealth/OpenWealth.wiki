## Introduction

In this use-case we demonstrate how a the OpenWealth Customer API should be used in order to perform an address change of an existing customer and related person (natural or legal).

An address change is commonly subject to the triggering of a compliance process on the side of the custodian and the confirmation of the change is performed only after internal validation.

This leads to a triggering of an address change request in contrast to updating the address in synchronous manner (PUT operation). As a consequence a task with the requested change is created and the status of the task will be adapted asynchronously - the API consumer must fetch the status in order to receive updates on the task status.

****Asynchronous version:****

```mermaid
sequenceDiagram
    actor EAM
    actor Custodian 
    EAM->>EAM: Change of customer address
    rect rgb(191, 223, 255)
    EAM->>Custodian: Create 'Address change' Case<br>attaching the updated properties
    activate Custodian
    Custodian->>EAM: Case response ACK including CaseID
    deactivate Custodian
    end
    rect rgb(191, 223, 255)
    Custodian->>EAM: Fetch Case status and output objects:<br>Updated Address
    end
```

****Synchronous version:****

```mermaid
sequenceDiagram
    actor EAM
    actor Custodian 
    EAM->>EAM: Change of customer address
    rect rgb(191, 223, 255)
    EAM->>Custodian: Update affected address resources using PUT/PATCH operation
    activate Custodian
    Custodian->>EAM: Success response including changed address resource
    deactivate Custodian 
    end
```

## Performing the address change
### Background

The address change has been performed in the EAMs system. The EAM must identify the customer and address in the target system and send a change request on the resource in scope

### Required information

- Customer in scope
- Changed address

### Formal process

- Get customers from custodian API (if not already available)
- Create task with referenced resource and changed payload
- Fetch task including status

**Create task**
```http
POST https://api.custodian.com/tasks HTTP/1.1
Content-Type: application/json
{
  "type": "addressChange",
  "existingResource": "/customer/123",
  "operation": "PUT"
  "payload": {...}
}
```
**Fetch task**
```http
GET https://api.custodian.com/tasks/task-id HTTP/1.1
```