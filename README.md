# National Provider Directory Resources

An index of standards, tools, tutorials, and documentation for people who use or build on the National Provider Directory (NPD).

## About the Project

The Centers for Medicare & Medicaid Services (CMS) publishes the [National Provider Directory](https://directory.cms.gov/). Use this index to find a provider, query the directory, or check the data you download. It also tracks the code sets and standards the NPD plans to follow.

The NPD developer documentation describes what the live API supports. We label proposals and list independent projects separately.

## Documentation Index

[Browse the full resource index](resources.md) for the repository table, data sources, testing tools, and December 2026 NPD Connectathon references.

### NPD resources

| What do you need to do? | Where to start |
| --- | --- |
| Look up one provider or organization by name or NPI | [Search the directory](https://directory.cms.gov/search) |
| Query the directory from an application | [NPD FHIR API developer documentation](https://directory.cms.gov/developers) |
| Analyze the full dataset | [NPD bulk downloads](https://directory.cms.gov/downloads) |

### Project documentation

- [CMS Payer Endpoint Seed](https://github.com/ftrotter-gov/CMSPayerEndpointSeed) explains how payer files connect health plans to their endpoints.
- The [NPD Endpoint Feedback API proposal](https://github.com/ftrotter-gov/NPD_EndpointFeedbackAPI) describes how to report what happened when you tried to use a directory endpoint.

### Code sets and standards

- [NUCC Health Care Provider Taxonomy Code Set](https://taxonomy.nucc.org/) lists the codes for provider types and specialties.
- The [payer endpoint type list](https://github.com/ftrotter-gov/npd_endpoint_types/blob/main/endpoint_types.json) pairs each code with a description and a link to the relevant implementation guide.
- [Federated Payer Identifier specification](https://github.com/ftrotter-gov/FederatedPayerIdentifier/blob/main/FederatedPayerIdentifierSpecification.md) describes a proposed way to identify the same payer across systems.

### HL7 resources

- [National Directory of Healthcare Providers & Services (NDH), STU2 ballot](https://build.fhir.org/ig/HL7/fhir-us-ndh/en/index.html) covers directory profiles and search parameters. HL7 labels this continuous build `2.0.0-ballot`.
- [FHIR R4 search](https://hl7.org/fhir/R4/search.html) explains how to construct queries and interpret search results.
- [FHIR R4 Endpoint](https://hl7.org/fhir/R4/endpoint.html) defines the fields that describe how to connect to a service.

### Testing tools

- [NPD Data Expectations](https://github.com/ftrotter-gov/npd_data_expectations) checks directory data for problems such as duplicate NPIs or missing practitioner names.
- [HL7 FHIR Validator](https://validator.fhir.org/) checks a sample resource against a FHIR version and selected profiles.

### Tutorials

- [Run the CMS Payer Endpoint Seed tools](https://github.com/ftrotter-gov/CMSPayerEndpointSeed/blob/main/RunSeed.md) to regenerate payer files, validate them, and review the reports.
- [Generate a Federated Payer Identifier](https://github.com/ftrotter-gov/FederatedPayerIdentifier/blob/main/GeneratingFederatedPayerIdentifiers.md) from an existing payer identifier using the prototype's worked example.

### Related projects outside the CMS NPD program

- [Lantern](https://healthit.gov/interoperability/investments/lantern-project/) monitors the availability of public FHIR endpoints and tracks the capabilities they advertise.
- [Inferno on HealthIT.gov](https://inferno.healthit.gov/) offers FHIR conformance tests for a range of implementation guides.

## Maintaining the index

| Goal | What it means for the index |
| --- | --- |
| Project vision | A reader can trace a code in a directory record to its definition, find the specification, and choose a test. |
| Project mission | Give readers a direct link and explain which question each resource answers. |
| Agency mission | Support the [CMS Health Technology Ecosystem](https://www.cms.gov/initiatives/health-technology-ecosystem/overview) by helping developers connect healthcare systems. |
| Team mission | Keep links current and distinguish live services from proposals and independent projects. |

### Community

To suggest a resource or report a broken link, [open an issue](https://github.com/ftrotter-gov/npd_resources/issues/new) with the URL and a sentence about who would use it. See [COMMUNITY.md](COMMUNITY.md) for the core team and community guidelines.

### Repository structure

This README highlights common starting points. [resources.md](resources.md) contains the full index. [CONTRIBUTING.md](CONTRIBUTING.md) covers [local development](CONTRIBUTING.md#building-the-project), the [branching model](CONTRIBUTING.md#workflow-and-branching), and [coding style and linters](CONTRIBUTING.md#coding-style-and-linters). [code.json](code.json) contains the CMS project metadata.

### Glossary

- **FHIR** stands for Fast Healthcare Interoperability Resources, HL7's standard for exchanging healthcare data.
- **NPD** is the CMS directory. **NDH** is the HL7 implementation guide.
- **NPI** stands for National Provider Identifier. **FPI** stands for Federated Payer Identifier.

## Policies

### Open Source Policy

We follow the [CMS Open Source Policy](https://github.com/CMSgov/cms-open-source-policy). Send questions to [opensource@cms.hhs.gov](mailto:opensource@cms.hhs.gov).

### Security and Responsible Disclosure Policy

Report vulnerabilities privately through [Bugcrowd](https://bugcrowd.com/cms-vdp). See [SECURITY.md](SECURITY.md) for details.

### Software Bill of Materials (SBOM)

This index has no runtime dependencies. The [GitHub dependency graph](https://github.com/ftrotter-gov/npd_resources/network/dependencies) covers this repository. Each linked project manages its own dependencies.

## Public domain

This project is in the public domain within the United States, and copyright and related rights in the work worldwide are waived through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/) as indicated in [LICENSE](LICENSE).

All contributions to this project will be released under the CC0 dedication. By submitting a pull request or issue, you are agreeing to comply with this waiver of copyright interest. Linked resources retain their own licenses.
