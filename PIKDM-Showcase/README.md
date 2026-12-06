# PIKDM 2.0

**Engineering document control and CAD workflow automation for SOLIDWORKS.**

PIKDM 2.0 is a Windows desktop product data management (PDM) project designed for mechanical engineering teams that need controlled document revisions, coordinated reviews and reliable CAD file management without a dedicated database server.

> Development status: 2.0 is undergoing audit and acceptance testing. This is a public project overview, not a software distribution or a claim of production readiness.

![Illustrative PIKDM workspace, with fictional data](workspace.svg)

*Illustrative reconstruction of the documented workspace using fictional data; not a screenshot of the running application.*

## Why it exists

Shared folders alone do not provide engineering teams with reliable revision history, ownership of in-progress changes, or a controlled approval process. PIKDM brings these activities into a single desktop workflow, with specific attention to legacy CAD environments and engineering drawing conventions.

## Core capabilities

- **Document control:** check-out/check-in, exclusive editing, version history and non-destructive rollback.
- **CAD integration:** read SOLIDWORKS properties and assembly dependencies; manage drawing and assembly relationships; write selected document properties back to CAD files.
- **Engineering review:** role-based review and approval, recorded change reasons and protected approved documents.
- **Project organization:** document cards, project classification, bills of materials and search.
- **2.0 development:** redesigned light/dark desktop workspace, separation of working revisions from released packages, PDF attachments and engineering work-estimation workflows.

## Architecture

```mermaid
flowchart LR
    A[Windows desktop interface] --> B[Document management core]
    B --> C[Shared file vault]
    B <--> D[SOLIDWORKS integration]
    C --> E[Document versions and metadata]
```

The existing core uses C# and .NET Framework 4.8, file-based metadata and a shared network vault. The new desktop shell uses Electron. CAD integration uses COM. The project is designed to accommodate SOLIDWORKS 2011 and 2026; version-specific compatibility and the final 2.0 release remain subject to acceptance testing.

## Engineering workflow

1. Register a document or assembly in its project.
2. Check out a working copy and edit it in SOLIDWORKS.
3. Check in a new version while retaining previous versions.
4. Submit the document for review and approval.
5. Initiate a controlled revision when an approved document needs to change.

## Quality and verification

The project documentation describes more than 1,100 legacy-core checks and additional scenarios for concurrent access, rollback, permissions, CAD integration and UI behavior. The development log also records tests in a real SOLIDWORKS 2026 session. These are documented development checks, not an independently verified certification of the complete 2.0 release.

## Project material

- [Project overview (PDF)](PIKDM-2.0-overview.pdf)
- [Developer GitHub profile](https://github.com/kucherenkucheren-droid)

## Availability

This showcase contains only a high-level description and illustrative assets. The application source code, engineering files, internal configurations and customer data are not included.
