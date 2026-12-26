# National Provider Directory resources

Use this guide to find the CMS National Provider Directory (NPD) services, trace a record back to its source, or choose a tool for working with a download.

[Use the directory](#use-the-directory) · [Repository index](#repository-index) · [Payer identity and endpoints](#payer-identity-and-endpoints) · [Standards and testing](#standards-and-testing) · [Connectathon and program references](#connectathon-and-program-references)

## Use the directory

| Task | Where to start |
| --- | --- |
| Check one listing | Open the [CMS National Provider Directory](https://directory.cms.gov/) or [search for a provider or organization](https://directory.cms.gov/search) by name or National Provider Identifier (NPI). |
| Build a FHIR query | Follow the [developer documentation](https://directory.cms.gov/developers). Append the resource path to the API base `https://directory.cms.gov/fhir`. |
| Check what the live server supports | Read the [CapabilityStatement](https://directory.cms.gov/fhir/metadata) for supported resources and search parameters. The [OpenAPI description](https://directory.cms.gov/fhir/api-docs) lists request paths and responses. |
| Work with a release | Check the [download manifest](https://directory.cms.gov/downloads/manifest.json) for the release timestamp, file sizes, and compression, then get the [bulk files](https://directory.cms.gov/downloads). |

## Repository index

The table covers 19 repositories under `ftrotter-gov` and 10 public [DSACMS NPD repositories](https://github.com/DSACMS/?q=npd*&type=all&language=&sort=) reviewed on December 24, 2026.

Projects with **slurp** in their names collect source data. A **cache** stores downloaded or processed records. To investigate a lab listing, for example, look up the CLIA ID in the laboratory cache and use the matching collection script to see how the file was created.

| Work area | GitHub repository | What you’ll find |
| --- | --- | --- |
| Data releases | [ftrotter-gov/HTE_data_release_specifications](https://github.com/ftrotter-gov/HTE_data_release_specifications) | Defines optional formats for publishing provider affiliations, payer endpoints, and vendor data. The maintainers point to the [current CMS Enterprise specifications](https://github.com/CMS-Enterprise/HTE_data_release_specifications). |
| Network requirements | [ftrotter-gov/CMS_Aligned_Network_Specification](https://github.com/ftrotter-gov/CMS_Aligned_Network_Specification) | The [editor’s draft](https://github.com/ftrotter-gov/CMS_Aligned_Network_Specification/blob/main/can-spec.md) describes what a CMS-aligned network would publish in the NPD and how it would handle access, queries, and audit logs. |
| Payer identity | [ftrotter-gov/FederatedPayerIdentifier](https://github.com/ftrotter-gov/FederatedPayerIdentifier) | Prototype for deriving a Federated Payer Identifier (FPI) from an existing identifier chosen by a payer. Connects payer identity to plans and service URLs. |
| Endpoint types | [ftrotter-gov/npd_endpoint_types](https://github.com/ftrotter-gov/npd_endpoint_types) | Maintains the [JSON list of service types](https://github.com/ftrotter-gov/npd_endpoint_types/blob/main/endpoint_types.json). Use it to distinguish, for example, a directory search URL from a bulk download URL. |
| Payer endpoints | [ftrotter-gov/CMSPayerEndpointSeed](https://github.com/ftrotter-gov/CMSPayerEndpointSeed) | Holds payer index files and tools to generate them from sources such as Medicare Advantage data. Start here to inspect or correct the endpoints associated with a plan. |
| Connection feedback | [ftrotter-gov/NPD_EndpointFeedbackAPI](https://github.com/ftrotter-gov/NPD_EndpointFeedbackAPI) | A proposed API for reporting the outcome of an exchange after an endpoint lookup. The [client guide](https://github.com/ftrotter-gov/NPD_EndpointFeedbackAPI/blob/main/ClientImplementation.md) covers submitting a report and retrieving its receipt. |
| Payer directories | [DSACMS/npd_plan_scrape](https://github.com/DSACMS/npd_plan_scrape) | Prototype that discovers candidate payer APIs, lets a reviewer select working endpoints, and exports provider network data to CSV. |
| Payer directories | [ftrotter-gov/npd_slurp_payer](https://github.com/ftrotter-gov/npd_slurp_payer) | Downloads FHIR Plan-Net directories and machine-readable JSON files. Preserves the originals, splits records by entity, and records each entity’s source. |
| EHR endpoints | [DSACMS/npd_ehr_fhir_npi_slurp](https://github.com/DSACMS/npd_ehr_fhir_npi_slurp) | Uses [Lantern](https://healthit.gov/interoperability/investments/lantern-project/) listings to find electronic health record (EHR) vendors’ FHIR service lists. Downloads the bundles and extracts normalized records into CSV files. |
| EHR endpoints | [ftrotter-gov/npd_slurp_cehrt_clientfhir](https://github.com/ftrotter-gov/npd_slurp_cehrt_clientfhir) | Processes cached vendor bundles, checks NPIs, and produces PostgreSQL-ready CSV files and dashboard reports. |
| EHR data cache | [ftrotter-gov/npd_slurp_cehrt_clientfhir_cache](https://github.com/ftrotter-gov/npd_slurp_cehrt_clientfhir_cache) | Stores time-stamped JSON responses from EHR vendors. Inspect a source response here when a parsed endpoint looks wrong. |
| EHR data cache | [ftrotter-gov/npd_slurp_cehrt_brandfile_cache](https://github.com/ftrotter-gov/npd_slurp_cehrt_brandfile_cache) | Reserved for EHR brand file entries. The default branch contains setup files only. |
| Laboratories | [ftrotter-gov/npd_slurp_clia_lab](https://github.com/ftrotter-gov/npd_slurp_clia_lab) | Downloads the national list of active Clinical Laboratory Improvement Amendments (CLIA) labs from CMS and splits the CSV into one JSON file per lab. |
| Laboratory data cache | [ftrotter-gov/npd_slurp_clia_lab_cache](https://github.com/ftrotter-gov/npd_slurp_clia_lab_cache) | Stores the resulting laboratory records by state and CLIA ID. Use the file history to compare snapshots of one lab. |
| Exclusions | [ftrotter-gov/npd_slurp_exclusions](https://github.com/ftrotter-gov/npd_slurp_exclusions) | Downloads the HHS Office of Inspector General’s List of Excluded Individuals/Entities. Writes a JSON record per party and a manifest of the records in that snapshot. |
| Exclusions data cache | [ftrotter-gov/npd_slurp_exclusions_cache](https://github.com/ftrotter-gov/npd_slurp_exclusions_cache) | Intended to hold exclusion records. The default branch contains the repository template only. See the downloader above for the source and manifest format. |
| Provider specialties | [DSACMS/npd_nucc_slurp](https://github.com/DSACMS/npd_nucc_slurp) | Combines the [NUCC taxonomy](https://taxonomy.nucc.org/) website and CSV download to recover parent codes, group descriptions, and paths through the provider taxonomy. |
| Clinical credentials | [ftrotter-gov/FaCeT](https://github.com/ftrotter-gov/FaCeT) | A beta taxonomy built from the credentials clinicians entered in the National Plan and Provider Enumeration System (NPPES). Use it to interpret credentials that appear in provider records. |
| CSV import | [DSACMS/npd_csviper](https://github.com/DSACMS/npd_csviper) | Inspects CSV files, normalizes column names, and generates SQL and Python import scripts for PostgreSQL or MySQL. |
| Data transformation | [DSACMS/npd_plainerflow](https://github.com/DSACMS/npd_plainerflow) | Python library for loading tables, running SQL transformations, and checking results. Its example follows a pair of CSV files through a complete pipeline. |
| CMS warehouse queries | [DSACMS/npd_vrdc_python_projects](https://github.com/DSACMS/npd_vrdc_python_projects) | Contains scripts for deriving virtual tax identifiers and preparing a public use file. Running the warehouse queries requires access to CMS systems. See the [development branch](https://github.com/DSACMS/npd_vrdc_python_projects/tree/dev). |
| Privacy research | [DSACMS/npd_VEINHasher](https://github.com/DSACMS/npd_VEINHasher) | Explores hashing employer identification numbers for use as virtual tax identifiers. The authors caution against production use. |
| Privacy research | [DSACMS/npd_cicadence](https://github.com/DSACMS/npd_cicadence) | Experiments with choosing lookback periods that coincide less often with common reporting windows. The authors caution against production use. |
| Release analysis | [DSACMS/npd-data](https://github.com/DSACMS/npd-data) | The [notebook and schema](https://github.com/DSACMS/npd-data/tree/main/data-exploration) explore the April 9 release and show how to sample each resource type in pandas. |
| Local FHIR server | [ftrotter-gov/npd_hapi_loader](https://github.com/ftrotter-gov/npd_hapi_loader) | Prototype for starting HAPI FHIR in Docker and bulk importing newline-delimited JSON (NDJSON) files. Use it to try queries on a local copy. |
| Graph analysis | [ftrotter-gov/fhir_directory_neo4j](https://github.com/ftrotter-gov/fhir_directory_neo4j) | Experimental Neo4j importer for FHIR directories. Follow links between practitioners, organizations, locations, and endpoints. Import of CMS machine-readable payer JSON is still pending. |
| Data quality | [ftrotter-gov/npd_data_expectations](https://github.com/ftrotter-gov/npd_data_expectations) | Checks directory data in database tables. Examples include duplicate NPIs, missing practitioner names, and malformed endpoint URLs. |
| API testing | [DSACMS/npd-endpoint-api-validator](https://github.com/DSACMS/npd-endpoint-api-validator) | Empty at review time. No validator or test suite is available here yet. |
| Tutorials | [ftrotter-gov/cms_hte_connectathon_npd_repo_dec_2026](https://github.com/ftrotter-gov/cms_hte_connectathon_npd_repo_dec_2026) | The December 2026 CMS Health Technology Ecosystem (HTE) Connectathon agenda and [reference list](https://github.com/ftrotter-gov/cms_hte_connectathon_npd_repo_dec_2026/blob/main/references.md) cover NPD queries, payer discovery, testing, and feedback. |

## Payer identity and endpoints

To trace a plan to a service URL, start with the [payer index files](https://github.com/ftrotter-gov/CMSPayerEndpointSeed/tree/main/payer_index_files) in CMS Payer Endpoint Seed. Choose the plan category, then open the payer’s file.

| Question | Reference |
| --- | --- |
| Which payer does the plan belong to? | The [FPI specification](https://github.com/ftrotter-gov/FederatedPayerIdentifier/blob/main/FederatedPayerIdentifierSpecification.md) describes payer identity. The [reference data](https://github.com/ftrotter-gov/FederatedPayerIdentifier/tree/main/reference_data) lists the payer and plan identifier systems. |
| Where are its plans and URLs listed? | The [payer well-known file format](https://github.com/ftrotter-gov/FederatedPayerIdentifier/blob/main/WellKnownFileFormat.md) shows how one index links a payer to its plans and services. |
| What can I do at that URL? | Look up the service in [endpoint_types.json](https://github.com/ftrotter-gov/npd_endpoint_types/blob/main/endpoint_types.json). The [file linked from the Connectathon](https://github.com/ftrotter-gov/FederatedPayerIdentifier/blob/main/reference_data/endpoint_types.json) now contains a `$ref` to that file. |

## Standards and testing

| Question | Reference |
| --- | --- |
| How does HL7 model directory information? | The [National Directory of Healthcare Providers & Services (NDH) STU2 ballot](https://build.fhir.org/ig/HL7/fhir-us-ndh/en/index.html) describes profiles and search parameters. The version reviewed was `2.0.0-ballot` (continuous build). |
| How do I interpret a search result? | See [FHIR R4 search](https://hl7.org/fhir/R4/search.html) for query behavior and [FHIR R4 Endpoint](https://hl7.org/fhir/R4/endpoint.html) for the fields describing a service. |
| How do I check one resource? | Use the [HL7 FHIR Validator](https://validator.fhir.org/) with a synthetic example and the relevant profile. |
| How do I test interactions with a server? | The [AEGIS Touchstone project](https://touchstone.aegis.net/) provides the [Touchstone test platform](https://touchstone.aegis.net/touchstone/) used in the Connectathon tutorial. |

The Connectathon also lists a FAST reference server. Its support for the NDH STU2 submission is unconfirmed.

## Connectathon and program references

| Resource | What it covers |
| --- | --- |
| [December 2026 NPD track agenda](https://github.com/ftrotter-gov/cms_hte_connectathon_npd_repo_dec_2026/blob/main/README.md) | Sessions covered payer use cases, FHIR queries, endpoint feedback, and testing. The [registration link](https://scgcorp.zoom.us/meeting/register/GykYKfWlSS-Ex55gu2xdBg#/registration) was for this event. |
| [CMS Health Technology Ecosystem](https://www.cms.gov/initiatives/health-technology-ecosystem/overview) | The CMS program that brings together organizations working on health data exchange. |
| [Office of Health Technology and Products notice](https://www.federalregister.gov/d/2026-11743) | The Federal Register notice establishing the office and describing its role in modernizing the NPD. |

[Return to the project overview](README.md) · [Suggest a resource or correction](CONTRIBUTING.md)
