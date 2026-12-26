# How to contribute

Help someone find the right NPD resource by fixing a link, clarifying what a tool does, or adding a useful reference.

## Getting started

Check the [full resource index](resources.md) for an existing entry. You can suggest a change in an issue or edit the file directly on GitHub.

### Writing issues

[Open an issue](https://github.com/ftrotter-gov/npd_resources/issues/new) with the resource name, its URL, and the task it helps with. For a broken link, include the section where you found it and a replacement URL if you have one.

For example, “The payer file tutorial moved. Please update the link under Tutorials so I can find the validation command.”

### Workflow and branching

1. Fork the repository and create a branch from `main`.
2. Add a row to the [repository table](resources.md#repository-index) or update the relevant section of [resources.md](resources.md).
3. Preview the change and open the link.
4. Submit a pull request to `ftrotter-gov/npd_resources` on `main`. Explain how the change helps someone working with the directory.

### Building the project

Preview the index in a Markdown editor without compiling code or building dependencies.

### Coding style and linters

Use a descriptive link and a short explanation of what the reader can do. Link to the publisher's page. Identify proposals, name the version of a standard, and explain who maintains an independent project.

[Repolinter](repolinter.json) checks the repository's documentation and policy sections. With Repolinter installed, run `repolinter --dryRun .` at the repository root.

### Testing conventions

Check that the link works for a reader who is signed out, or explain any access requirements. For a new specification, verify the version on the linked page. If you describe a feature as available in the live directory, check it against the [NPD developer documentation](https://directory.cms.gov/developers).

## Documentation

The [README](README.md) highlights common starting points. Keep the full list in [resources.md](resources.md) and link directly to each tool’s documentation so readers see updates from its maintainers. To correct this repository's metadata, use the [code.json update request](https://github.com/ftrotter-gov/npd_resources/issues/new?template=code_json_request.md).

## Policies

Review the [Open Source Policy](README.md#open-source-policy), [Security and Responsible Disclosure Policy](SECURITY.md), and [public domain dedication](README.md#public-domain) before contributing.
