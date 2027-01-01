# Membership-Driven Authorization Architecture for Microsoft Power Pages

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18603959.svg)](https://doi.org/10.5281/zenodo.18603959)

**Author:** Sam Timothy ([ORCID 0009-0007-2851-9401](https://orcid.org/0009-0007-2851-9401)), Sysfleet Consulting LLC (d/b/a Sysfleet Tech Solutions)  
**Version:** 1.1 (January 2027). First published February 11, 2026 as v1.0.1.  
**DOI (all versions):** [10.5281/zenodo.18603959](https://doi.org/10.5281/zenodo.18603959) · **v1.1:** [10.5281/zenodo.25859400](https://doi.org/10.5281/zenodo.25859400) · **v1.0.1:** [10.5281/zenodo.18603960](https://doi.org/10.5281/zenodo.18603960)

## Overview

This paper presents a **membership-driven authorization architecture** for Microsoft Power Pages applications that transitions portals from a default **“Login Equals Access”** model to an **Explicit Authorization** model.

The design introduces an intermediary **Membership Layer** that cleanly decouples identity (Dataverse Contact) from authorization and application access logic. By externalizing access decisions into a dedicated authorization entity, the architecture enables **application-scoped permissions**, **multi-organization access**, and **end-to-end auditability**, without modifying the core Dataverse Contact schema.

The approach addresses systemic access-control limitations commonly encountered in Power Pages implementations within **government, healthcare, and other regulated environments**, where compliance, least-privilege enforcement, and traceability are mandatory.
<div align="center">
  <img
    src="https://github.com/user-attachments/assets/4b3e747d-15df-4e6a-933d-45f2f0dcf518"
    alt="Runtime Authorization Decision Path"
    width="400"
  />
</div>





## 1. Governance Gaps in Native Power Pages Authorization

While Microsoft Power Pages provides robust authentication and Web Role–based enforcement, many enterprise and public-sector implementations exhibit governance gaps when deployed at scale.

### Gap Analysis and Resolution Mapping

| Power Pages Governance Gap | Architectural Control | Governance & Compliance Benefit |
|----------------------------|----------------------|---------------------------------|
| **Authentication implies access**: Authenticated users can reach application pages by default | **Authorization Intercept (Gatekeeper Pattern)** using Liquid and FetchXML | Prevents application access without explicit administrative authorization |
| **No approval boundary prior to access** | **Access Request table** with approval workflow | Enforces least-privilege onboarding aligned with regulatory expectations |
| **Single-organization assumption** in role assignment | **Membership normalization** (multiple memberships per Contact) | Supports providers, laboratories, partners, and vendors without identity duplication |
| **Globally scoped Web Roles** affecting multiple portals | **Application-scoped authorization** using Application identifiers | Prevents privilege bleed across Power Pages sites |
| **Limited auditability** of access decisions | **Audit metadata** (approver, timestamp, justification) | Produces a regulator-ready audit trail |
| **Contact table overloading** with authorization fields | **Authorization decoupling** via Membership entity | Preserves Dataverse identity integrity and avoids schema bloat |
| **Manual role drift** over time | **Membership lifecycle states** (Active, Revoked, Denied) | Enables controlled off-boarding and immediate revocation |



## 2. Dataverse Authorization Data Model

To preserve audit integrity and lifecycle clarity, **transactional access requests** are intentionally separated from **state-based authorization records**.

### 2.1 Access Request Table (Transactional)

Represents a formal application for access within a Power Pages portal.

**Core attributes:**
- Applicant (Contact)
- Requested Organization (Account)
- Target Application (Choice)
- Requested Role (View, Contribute, Admin)
- Status (Pending, Approved, Denied)
- Justification (retained as audit evidence)

This table establishes the **approval boundary** and provides a permanent record of authorization intent.



### 2.2 Membership Table (Authorization Source of Truth)

Represents approved and enforceable access.

**Core attributes:**
- Member (Contact)
- Organization (Account)
- Application (scopes access to a specific Power Pages site)
- Assigned Role
- Status (Active, Revoked, Denied)
- Source Request (lookup to Access Request)

The Membership table is the **single authoritative source** for authorization decisions.



## 3. Authorization Intercept (Gatekeeper Pattern)

In this architecture, the **Membership table functions as the authorization engine**, while **Power Pages Web Roles act strictly as enforcement mechanisms**.

Authorization is enforced at the **application entry point**, before any page content is rendered.

### 3.1 Gatekeeper Enforcement Logic (Power Pages Liquid)

The Gatekeeper runs on the server, in the page's Liquid, before anything is sent to the browser. Protected content is rendered only when an Active Membership exists for the signed-in Contact and the target application. Users without one never receive the content; they see a link to request access instead.

Place this logic in the web template of the application page.

```liquid
{% comment %}
========================================================
Authorization Intercept (Gatekeeper Pattern)
Runs server side. Protected content is rendered only for
users with an Active Membership for this application.
Replace the choice values below with the values defined
in your environment.
========================================================
{% endcomment %}

{% assign appKey = "ProgramPortal" %}
{% assign appChoiceValue = 100000001 %}
{% assign activeStatusValue = 100000000 %}
{% assign hasAccess = false %}

{% if user %}
  {% fetchxml membershipCheck %}
  <fetch top="1">
    <entity name="tbl_membership">
      <attribute name="tbl_membershipid" />
      <filter type="and">
        <condition attribute="tbl_member" operator="eq" value="{{ user.id }}" />
        <condition attribute="tbl_status" operator="eq" value="{{ activeStatusValue }}" />
        <condition attribute="tbl_application" operator="eq" value="{{ appChoiceValue }}" />
        <condition attribute="statecode" operator="eq" value="0" />
      </filter>
    </entity>
  </fetch>
  {% endfetchxml %}

  {% if membershipCheck.results.entities.size > 0 %}
    {% assign hasAccess = true %}
  {% endif %}
{% endif %}

{% if hasAccess %}
  {% include 'Program Portal Content' %}
{% else %}
  <p>You do not have access to this application yet.</p>
  <p><a href="/access-request/?app={{ appKey }}">Request access</a></p>
{% endif %}
```

Notes on the code:
- Choice (option set) columns are compared by their integer value, not by their label. `tbl_status` and `tbl_application` therefore use the numeric values configured in Dataverse.
- FetchXML in Liquid respects table permissions. Grant authenticated users a **Contact-scoped Read** table permission on `tbl_membership` so each user can read only their own Membership records.
- `Program Portal Content` is a separate web template that holds the protected page body, so it is never rendered for users without access.

### 3.2 Runtime Authorization Flow

**Authentication**  
The user authenticates via a trusted identity provider (e.g., Azure AD B2C or a government single sign-on service).

**Authorization Intercept**  
The Gatekeeper executes a FetchXML query to locate an **Active Membership** record matching:
- The current authenticated Contact  
- The target application identifier  

**Decision Handling**
- **Active Membership Found** → The page renders and application-scoped Web Roles enforce permissions  
- **No Active Membership Found** → The protected content is not rendered; the user sees a link to the Access Request page  

This flow guarantees that authentication alone never implies authorization.
<div align="center">
  <img
    src="https://github.com/user-attachments/assets/5d749c98-7f70-4f6a-8757-740bbccfa9c2"
    alt="Access Request"
    width="900"
  />
</div>




### 3.3 Security Notes

- **Do not rely on a client-side redirect for authorization.** A JavaScript redirect runs only after the page has been sent to the browser, so the content can still be read by viewing the page source or disabling scripts. Earlier versions of this paper used a redirect; version 1.1 renders protected content conditionally on the server instead.
- **The Gatekeeper controls what a page renders. Table permissions control data.** Every Dataverse table exposed through lists, forms or the Web API must have table permissions scoped to the application's Web Roles. The Gatekeeper does not replace them.
- **Revocation removes both layers.** Deactivating a Membership removes the Web Roles (Section 4), so page rendering and data access end together.

## 4. Administrative Governance and Automation

Access governance is centralized within a **Model-Driven Power Apps administrative application**, restricted to authorized administrators.

### Administrative Capabilities

- **Access Review Queue** for approval or denial of access requests  

- **Automated Provisioning**  
  Approval triggers Power Automate workflows that:
  - Create the Membership record  
  - Assign the appropriate application-scoped Web Roles  

- **Immediate Revocation (“Kill Switch”)**  
  Deactivating a Membership automatically removes associated Web Roles, terminating access instantly  

This governance model ensures consistent enforcement, minimizes manual error, and enables rapid access termination.



## 5. Significance for Power Pages at Scale

This architecture provides a **generalizable authorization framework** for Microsoft Power Pages deployments that must support:
- Multiple programs or portals  
- External organizations and partners  
- Regulatory audit requirements  
- Explicit approval and traceability mandates  

By formalizing authorization as a **membership-based, auditable decision**, the design resolves structural access-control weaknesses that cannot be addressed through native Web Roles alone.



## Conclusion

The Membership-Driven Authorization Architecture establishes a **scalable, compliant, and auditable** access-control model for Microsoft Power Pages. By decoupling identity from authorization, enforcing explicit approval boundaries, and introducing application-scoped governance, the framework enables organizations to expand digital services without unmanaged privilege proliferation.

This work contributes a **reusable architectural pattern** for secure Power Pages implementations in regulated digital ecosystems.

## Change Log

- **1.1 (January 1, 2027, [DOI 10.5281/zenodo.25859400](https://doi.org/10.5281/zenodo.25859400)):** Gatekeeper now renders protected content conditionally on the server instead of using a client-side redirect. Choice columns compared by integer value. Added a Contact-scoped table permission note and Section 3.3 Security Notes. Generic application name in the example.
- **1.0.1 (February 11, 2026):** First published version ([DOI 10.5281/zenodo.18603960](https://doi.org/10.5281/zenodo.18603960)).

## How to Cite

Timothy, S. D. J. (2026). *Membership-Driven Authorization Architecture for Microsoft Power Pages* (Version 1.1). Sysfleet Consulting LLC. https://doi.org/10.5281/zenodo.25859400

GitHub also shows a "Cite this repository" option from the `CITATION.cff` file.

## License

This paper and its examples are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE).

## Contact

Sam Timothy, Sysfleet Consulting LLC (Sysfleet Tech Solutions)  
samt@sysfleets.com · [www.sysfleets.com](https://www.sysfleets.com)  
For implementation support on Power Pages authorization in regulated environments, contact Sysfleet.
