The 3 APIs in the OpenWealth scope (customer, custody, trading) have independently undergone changes mainly driven by experiences and requirements driven by the market and the eco-system participants.

In general all 3 APIs have reached a satisfying maturity level in v3.
Even though major releases with breaking changes are expected in the future, the upgrade should require essentially less work compared to previous versions.

We follow semantic versioning (SemVer) principles for API versioning:
**semantic versioning (MAJOR.MINOR.PATCH)** by maintaining backward compatibility wherever possible, and clearly governing how fixes, minor enhancements, and major breaking changes are introduced and communicated.  

### 1. **Semantic Versioning (SemVer)**
- **MAJOR.MINOR.PATCH** format:
  - **MAJOR** → Breaking changes (e.g., removing endpoints, changing response structures).  
  - **MINOR** → Backward-compatible feature additions (new endpoints, optional fields).  
  - **PATCH** → Backward-compatible bug fixes or documentation corrections.  
- Communicates impact clearly to API consumers.

### 2. **Governance of Fix, Minor, Major Versions**
- **Patch (Fix)**  
  - No breaking changes.  
  - Safe updates (bug fixes, typo corrections, non-functional metadata changes).  
  - Should not require client code changes.  

- **Minor**  
  - Backward-compatible improvements.  
  - Examples: new endpoints, new optional parameters, expanded response fields.  
  - Clients can upgrade without breaking existing integrations.  

- **Major**  
  - Breaking changes.  
  - Examples: removing endpoints, renaming fields, changing authentication flows.  
  - Requires clear migration guides, deprecation timelines, and parallel support for old versions until sunset.  

### 3. **Versioning Documentation**
 
- Detailed change summary is available in the commit messages.
- Changelog & release notes are available in the release artifacts. 

