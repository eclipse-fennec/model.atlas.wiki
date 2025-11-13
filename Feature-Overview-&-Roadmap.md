# Feature Overview & Roadmap

This document outlines the functionalities of the Fennec architecture, dividing them into already implemented and planned features, partly based on the analysis of the requirements document for DIN SPEC 91377.

## Current Features (Already implemented or partially implemented)

This section summarizes the functionalities that your architecture, especially concerning the Fennec Model Atlas, already covers.

### 1. Core Functions

According to the requirements document, these components and functions are already implemented in various prototypes and are currently migrated to the model atlas and compliant with DIN SPEC 91377:

- **Central Model Management (MDM):** You operate a central **Fennec Model Atlas** that provides metamodels via REST and GraphQL interfaces.
- **Metamodeling & Schemas:** You use **Ecore** and can generate **JSON Schema** and **XSD** from it, fulfilling the requirement for machine-readable schemas.
- **Metadata Catalog (Interoperability):** Your connection to **Fraunhofer Piveau** registers data models as **DCAT-AP (DE)** compliant entries.
- **Hierarchical Registry Structure**: Registries can be cascaded.
- **Registry Isolation**: Configurable registries can be created that can operate in isolation, apart from the default schemas.
- **Documentation**: Creation of documentation in the form of diagrams, CSV.
- **Storage**: Pluggable storage for models (ecore). Currently possible: MongoDB, File, Git.
- **Release**: No direct way to add models to the registry (e.g., via REST). Explicit release, e.g., via Git merge. Rudimentary release workflow: Draft -> Approve -> Release.
- **Modular Structure**: The Model Atlas can run as a standalone "product" but also embedded in a Java application.
- **Data Formats:** The platform can process **XML- and JSON-based formats**.
- **Basic Security:** All external communication connections can be configured for **TLS**.
- **Connector**: Configurable Java connector for connecting external applications to the Model Atlas.
- **Dynamic Registration**: Models can be introduced into the system, updated, and removed at any time.
- **Auto-Registration**: In artifacts (OSGi Bundles), models with and without generated code can be automatically detected and registered.
- **Java Code Generation**: Code generation for Eclipse IDE, Maven, Gradle.
- **Configurable Release of Models**: Models can be made available to other systems externally via REST and GraphQL in a configurable manner.

### 2. Partially Implemented Functions

These functions exist conceptually or are in development but are not yet fully implemented in accordance with DIN SPEC 91377:

- **Automation of the Metadata Lifecycle:** There is a demonstrator that can do this. It supports, among other things, versioning and various timestamps. The metadata is indexed and made quickly available for, e.g., UI frontends.
- **Formalization of Governance:** Establishment of a formalized, automated release workflow that can integrate additional tools/extensions [and] defines roles/responsibilities. Currently Draft - Approve - Release with post-release callbacks.
- **Auditability & Traceability:** There is a prototypical audit trail that can log functional (non-technical) changes.
- **Data Transformation & Analysis:** Functions for transformation (e.g., QVT/OCL) and analysis (filtering, aggregation) are planned or implicitly available, but not yet implemented as a fully integrated, model-driven service.
- **Event Mechanism for Model Lifecycle**: There is a mechanism to get information about when specific models or configurators were actually applied and executed. This is to be converted to an adaptable event mechanism to inform recipients about model registration, modification, or de-registration.
- **Model Import from SQL Schema**: Prototypical implementation of an SQL database importer (SQL 2 Ecore).
- **Model Imports from OpenAPI**: Prototypical creation of an OpenAPI model and generation of Ecore from the schema information + operations.

## Planned Functions (Open Points & Recommendations)

This section lists all requirements and recommendations from your document that were marked as "open" or recommended as explicit next steps.

- **Regular Checks**: Executing actions not only during the pure model lifecycle but also externally via cron-based jobs.
- **Configurable, Arbitrary Meta-Model Registries**: Arbitrarily configurable registry instances for metadata models (ORM mapping, data protection mapping, ...). These should be available via REST so that other system components can retrieve these meta-models at any time.
- **Indexing**: Ecore models will be fully indexed in Lucene and can be searched. This can be used for recommendations at modeling time.
- **OSGi Remote Service Support**: Support for providing all services as OSGi Remote Services for low-latency consumption in other languages (Python, TypeScript).
- **Direct Integration into ecore.js**: Implementation of Model Atlas support in the ecore.js library (not Eclipse Fennec).
- **Direct Integration into pycore**: Implementation of Model Atlas support in the pycore library (not Eclipse Fennec).
- **MCP Server Support**: Providing multiple endpoints for AI agents to make data semantics available.
- **Adaptive, modular UI**: that provides interfaces for the various metadata registries,
- **Data Flow Orchestration (BPMN):** Integration of a **workflow engine** (e.g., Camunda) that actively uses BPMN models from the Fennec Model Atlas for control (currently only documentary).
- **Model-Driven Transformation Engine:** Ensuring that the planned validation and mapping service is fully controlled by **transformation models** (e.g., QVT/OCL) from the MDM.