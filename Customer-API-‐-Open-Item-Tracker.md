# Backlog

The backlog items primarily focus on unresolved architectural and design questions that require further alignment within the community. Key themes include data model consistency (e.g. identifiers, person relations), API behavior standardization (PUT vs. PATCH, pagination, concurrency control), and gaps or inconsistencies in attribute definitions (e.g. missing maxLength, incorrect data types). Several topics are already identified as candidates for Version 3, indicating a shift from immediate implementation to more strategic redesign and harmonization efforts.

| Item | Topic | Description | Raised on | Submitter | Status | Comment/Solution | Re-Evaluation for Customer API v3 |
|------|------|------------|-----------|-----------|--------|------------------|-----------------------------------|
| 4 | Unique identifiers | The question came up how identifiers should be handled in the case of different banks. For example currently there is no single unique identifier per person which is valid for all the banks. Will there be a possibility to create an unique OpenWealth identifier or how will the keys per object be managed? | 28.04.2021 | Assetmax (Abdufarrukh Abdumalikov) | Backlog | Has to be discussed -> Input/feedback required by community. | |
| 21 | Search for customers | The topic of "finding customers/prospects" is pretty big for us. Imagine you are a bank consultant or FI, and a person sits in front of you who wants to become a customer. And the most you know is that they are probably already a customer at Bank X. Now it would be important that you can search the customer first via GET /customers with various search parameters. Based on the results you can then find the existing master data of the person in front of you and immediately start a regular customer process instead of an "anonymous" onboarding process. | 25.08.2022 | United Signals (Heiko Seebach) | Backlog | 09.09.22: As discussed in the circle a proposal regarding search parameters will be worked out. 20.10.22: Taken up in backlog. Due to the raised concerns regarding data production on the part of the banks we have not implemented the point yet. Point needs to be thoroughly assessed and possible consequences discussed in more detail. | |
| 22 | Mailing Instructions | OBJECT: Address - mailingAddress & mailingInstructions We have in UBS a quite complex and sophisticated way to maintain and store Mailing Instructions. Level of detail is very high and it can get very complex. Proposal OW: Separate it from the address object to reduce complexity in the API and to have a clear differentiation. The approaches of the different banks are quite different and the possibilities numerous, so the added value of a high-level specification is questionable. Take it up in the backlog and only specify it if there is an actual use case for it which can be tackled with such an API. | 12.12.2022 | UBS | Backlog | 01.12.2022: Topic is quite complex. Will be taken up by the banks and the point will be taken up in the next circle. Probably ok to descope it. 15.12.2022: It was agreed to remove mailing instructions and to descope it. Attributes regarding mailing instructions removed from specification. Point taken up in backlog. | |
| 28 | Person relations | Take into considerations to separate Person relations (both customer & person relations) from the current endpoint (customers/id/persons/personId) | 20.02.2023 | Synpulse | Backlog | 23.02.2023 - OWA: Taken up in Backlog for V3. | |
| 29 | PUT and PATCH | We need a coherent strategy for using the request methods PUT and PATCH (identification of adjusted entities). The update of static data is a challenge for banks. | 23.02.2023 | Synpulse | Backlog |  | |
| 31 | Documents | Documents are strictly on customer, no relation on person. This shall be checked again with version 3. | 08.03.2023 | Synpulse | Backlog | 23.03.2023 - OWA: OK for community if we keep documents solely on the customer at the moment. | |
| 32 | Concurrent Updates | In the case of write methods, especially PUT, there is no provision for preventing concurrent updates. If the same object can be modified simultaneously from two different sources (e.g., via PUT), every GET request for this object should provide a kind of reference to the current state of the object in the response. This reference must be sent in the subsequent update, for example, in the "If-Match" header, so that the server can compare this ID with the state of the object. If the object on the server has been changed in the meantime (an update from another source has occurred), the server can respond to the PUT request with "412 Precondition Failed." | 26.05.2023 | Finnova - Elena Bechtold | Backlog |  | |
| 33 | Pagination | Without a session (and we are here in a stateless context), it is relatively complex to implement a RESTfull pagination in any case. Considering that new data can be created in the backend between requests, the pagination information can change from request to request, which may make it more challenging for client applications to handle. Personally, I would prefer to avoid all types of pagination in this business context (bank customers). These are not like Spotify songs or tweets that can be skipped if they fall "through the cracks". | 01.06.2023 | Finnova - Elena Bechtold | Backlog | → We agree that we should limit pagination to the occasions where it is really needed and adds value. | |
| 34 | allOf/oneOf | The usage of the allOf in the schema personDetails could potentially lead to issues in the code generation. | 14.06.2023 | Synpulse | Backlog | A proposal to restructure the schemas involved has been created to address/avoid these potential issues. | |
| 35 | mandatory fields personDetails | Currently for each role (Person to Customer relations) an address, contact detail and a KYC has to be provided. However, for some roles (e.g. Authorized Signatory) this makes no sense. | 30.08.2023 | Synpulse | Backlog |  | |
| 36 | Employment | Allow for several employments in the API specification (Bug). | 30.08.2023 | Synpulse | Backlog |  | |
| 37 | Document Endpoints | Align with Document API Working Group and consider their input for implementation. | 04.12.2023 | Synpulse | Backlog |  | |
| 38 | purposeOfRelationship | Kyc: purposeOfRelationship* string: length ? → Max. length of string is missing | 01.05.2024 | Finnova - Mark Eccleston | Backlog | → add maxLength | |
| 39 | majorShareholder | shareOfOwnership integer - absolute value ? → share of ownership is usually in % and not an absolute value. | 01.05.2024 | Finnova - Mark Eccleston | Backlog | → Change object shareholdingInPercent | |
| 40 | otherReasons | kyc.facta.otherReasons Boolean But described as a free text field for further details on FATCA status | 01.05.2024 | Finnova - Mark Eccleston | Backlog | → Change type from boolean to string | |
| 41 | isin | kyc .... isin ISIN of company string: length ? | 01.05.2024 | Finnova - Mark Eccleston | Backlog | → add maxLength | |
| 42 | addressName | In the address endpoint, addressName is described as a string without a specific length | 30.05.2024 | Finnova - Mark Eccleston | Backlog | → add maxLength | |
| 43 | legalFrom | Conversely there’s not an enum being used for the legalForm which describes a LegalPerson. | 30.05.2024 | Finnova - Mark Eccleston | Backlog | → Use an enum (AG, GmbH etc.) | |
| 44 | KYC | See input of Pictet regarding gaps in the KYC | 18.06.2024 | Pictet | Backlog | → discuss and close gaps in V3 | |

# Closed Items (Version 2)

The closed items mainly represent foundational design decisions that have already been implemented in the current API version. These include core data model definitions (person vs. customer, relations, KYC structure), object assignments (addresses, documents), and general API behavior (endpoints, deletion strategy, response handling). A clear pattern is that many topics were resolved by introducing flexible mappings to accommodate different bank data models, while some more complex or non-essential topics were intentionally scoped out for future versions.

| Item | Topic | Description | Raised on | Submitter | Status | Comment/Solution | Re-Evaluation for Customer API v3 |
|------|------|------------|-----------|-----------|--------|------------------|-----------------------------------|
| 1 | Mandatory fields | There should be an agreement within the community regarding mandatory fields. A set of mandatory fields should be defined to ensure a consistent data flow. | 28.04.2021 | ndgit (Abel Japon) | Closed | A set of mandatory fields was defined which is currently under review by the members. | |
| 2 | KYC | KYCs can also be on persons and not solely on customers. | 28.04.2021 | Alphasys & Etops | Closed | Was taken into account in the specification. | |
| 3 | Addresses | For each person there has to be an address. | 28.04.2021 | SGKB & Assetmax | Closed | Was taken into account in the specification. | |
| 5 | Electronical addresses | We attach the domicile and the electronic addresses to the person. | 30.04.2021 | SGKB | Closed | Was taken into account in the specification. | |
| 6 | Documents | ID proofs are always attached to the person. | 30.04.2021 | SGKB | Closed | Was taken into account in the specification. | |
| 7 | Mailing instructions | How should mailing instructions be handled? | 19.05.2021 | Synpulse | Closed | Included as part of address object. | |
| 8 | Focal point | Should person or customer be top level? | 19.05.2021 | aixigo & Alphasys | Closed | Both defined as top-level. | |
| 9 | Person2Person relations | Person relations not defined. | 19.05.2021 | aixigo & Synpulse | Closed | Implemented via person2personRelation. | |
| 10 | Addresses | Flexible referencing of addresses. | 19.05.2021 | aixigo | Closed | See item 3. | |
| 11 | KYC | US person / tax domicile | 24.06.2021 | ndgit | Closed | Implemented. | |
| 12 | Powers of Attorney | Representation of PoA | 24.06.2021 | ndgit | Closed | Implemented. | |
| 13 | KYC Risk Profiling | Risk profile | 24.06.2021 | ndgit | Closed | Out of scope V2. | |
| 14 | Custom Attributes | Handling of custom attributes | 24.06.2021 | United Signals | Closed | Managed via enums + optional fields. | |
| 15 | Domicile | Handling restricted domiciles | 09.07.2021 | LGT | Closed | Pre-check endpoint implemented. | |
| 16 | Endpoint suggestion | Retrieve linked data | 11.11.2021 | ndgit | Closed | Implemented via relations. | |
| 17 | Status of orders | Tracking order status | 09.12.2021 | Circle | Closed | Covered in API spec. | |
| 18 | Endpoints | Endpoint design questions | 18.08.2022 | Synpulse | Closed | Implemented. | |
| 19 | Deletion | Deletion of objects | 18.08.2022 | Synpulse | Closed | Not implemented intentionally. | |
| 20 | Data formats | Document formats | 18.08.2022 | Synpulse | Closed | No restriction defined. | |
| 23 | Tax domicile vs TIN | Handling of both lists | 15.12.2022 | United Signals | Closed | Both retained. | |
| 24 | fileVersion | Document versioning | 26.01.2023 | UBS | Closed | Not included in V2. | |
| 25 | KYC | KYC identification | 20.02.2023 | Synpulse | Closed | Adjusted endpoints. | |
| 26 | Polymorphism | Entity referencing | 20.02.2023 | Synpulse | Closed | Restricted approach implemented. | |
| 27 | object-details | Schema simplification | 20.02.2023 | Synpulse | Closed | Unified approach implemented. | |
| 30 | Documents | ENUM definition | 23.02.2023 | Synpulse | Closed | Closed after no feedback. | |


<h1>Customer API – Open Item Tracker</h1>

<h2>Backlog</h2>

<div style="overflow-x: auto;">
<table border="1" cellspacing="0" cellpadding="6">
<tr>
<th>Item</th>
<th>Topic</th>
<th>Description</th>
<th>Raised on</th>
<th>Submitter</th>
<th>Status</th>
<th>Comment/Solution</th>
<th>Re-Evaluation for Customer API v3</th>
</tr>

<tr>
<td>4</td>
<td>Unique identifiers</td>
<td>The question came up how identifiers should be handled in the case of different banks. For example currently there is no single unique identifier per person which is valid for all the banks. Will there be a possibility to create an unique OpenWealth identifier or how will the keys per object be managed?</td>
<td>28.04.2021</td>
<td>Assetmax (Abdufarrukh Abdumalikov)</td>
<td>Backlog</td>
<td>Has to be discussed -> Input/feedback required by community.</td>
<td></td>
</tr>

<tr>
<td>21</td>
<td>Search for customers</td>
<td>The topic of "finding customers/prospects" is pretty big for us. Imagine you are a bank consultant or FI, and a person sits in front of you who wants to become a customer. And the most you know is that they are probably already a customer at Bank X. Now it would be important that you can search the customer first via GET /customers with various search parameters. Based on the results you can then find the existing master data of the person in front of you and immediately start a regular customer process instead of an "anonymous" onboarding process.</td>
<td>25.08.2022</td>
<td>United Signals (Heiko Seebach)</td>
<td>Backlog</td>
<td>09.09.22: Proposal regarding search parameters will be worked out. 20.10.22: Taken up in backlog due to concerns regarding data production.</td>
<td></td>
</tr>

<tr>
<td>29</td>
<td>PUT and PATCH</td>
<td>We need a coherent strategy for using the request methods PUT and PATCH (identification of adjusted entities). The update of static data is a challenge for banks.</td>
<td>23.02.2023</td>
<td>Synpulse</td>
<td>Backlog</td>
<td></td>
<td></td>
</tr>

<tr>
<td>32</td>
<td>Concurrent Updates</td>
<td>In the case of write methods, especially PUT, there is no provision for preventing concurrent updates. Mechanisms like If-Match headers could be used to avoid overwriting concurrent changes.</td>
<td>26.05.2023</td>
<td>Finnova - Elena Bechtold</td>
<td>Backlog</td>
<td></td>
<td></td>
</tr>

<tr>
<td>33</td>
<td>Pagination</td>
<td>Pagination in a stateless REST context may lead to inconsistencies if data changes between requests. This is critical in banking use cases.</td>
<td>01.06.2023</td>
<td>Finnova - Elena Bechtold</td>
<td>Backlog</td>
<td>Limit pagination to meaningful cases.</td>
<td></td>
</tr>

<tr>
<td>44</td>
<td>KYC</td>
<td>See input of Pictet regarding gaps in the KYC.</td>
<td>18.06.2024</td>
<td>Pictet</td>
<td>Backlog</td>
<td>Discuss and close gaps in V3.</td>
<td></td>
</tr>

</table>
</div>

<br>

<h2>Closed Items</h2>

<div style="overflow-x: auto;">
<table border="1" cellspacing="0" cellpadding="6">
<tr>
<th>Item</th>
<th>Topic</th>
<th>Description</th>
<th>Raised on</th>
<th>Submitter</th>
<th>Status</th>
<th>Comment/Solution</th>
<th>Re-Evaluation for Customer API v3</th>
</tr>

<tr>
<td>1</td>
<td>Mandatory fields</td>
<td>There should be an agreement within the community regarding mandatory fields to ensure consistent data flow.</td>
<td>28.04.2021</td>
<td>ndgit (Abel Japon)</td>
<td>Closed</td>
<td>Mandatory fields defined and reviewed.</td>
<td></td>
</tr>

<tr>
<td>2</td>
<td>KYC</td>
<td>KYCs can also be on persons and not solely on customers.</td>
<td>28.04.2021</td>
<td>Alphasys & Etops</td>
<td>Closed</td>
<td>Implemented in specification.</td>
<td></td>
</tr>

<tr>
<td>8</td>
<td>Focal point</td>
<td>Should person or customer be on the top level?</td>
<td>19.05.2021</td>
<td>aixigo & Alphasys</td>
<td>Closed</td>
<td>Both defined as top-level.</td>
<td></td>
</tr>

<tr>
<td>15</td>
<td>Domicile</td>
<td>Handling of restricted domiciles during onboarding.</td>
<td>09.07.2021</td>
<td>LGT</td>
<td>Closed</td>
<td>Pre-check endpoint implemented.</td>
<td></td>
</tr>

<tr>
<td>26</td>
<td>Polymorphism</td>
<td>Handling of entities referencing different objects.</td>
<td>20.02.2023</td>
<td>Synpulse</td>
<td>Closed</td>
<td>Restricted reference approach implemented.</td>
<td></td>
</tr>

</table>
</div>