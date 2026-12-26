# Updating code.json

[code.json](../../code.json) describes this resource index. The project name, repository, owner, and descriptions are set in [cookiecutter.json](cookiecutter.json).

## Regenerate the metadata

Use Python 3 and [Cookiecutter](https://github.com/cookiecutter/cookiecutter) in a temporary copy of the repository with its Git history. The bundled hook overwrites the root `code.json` and removes `.github/codejson` in the copy where it runs.

From the temporary copy's `.github` directory, run the following command.

```sh
cookiecutter . --directory=codejson
```

Review the generated file and copy only `code.json` back to your working tree. Keep the template for future updates.

## Review the generated fields

- Use the repository's actual GitHub owner for links and `repositoryHost`. The [CMS schema](https://github.com/DSACMS/gov-codejson/blob/main/schemas/cms/schema-2.1.0.json) lists CMS organization accounts and does not currently include `github.com/ftrotter-gov`.
- The generator estimates `laborHours` with [scc](https://github.com/boyter/scc). For this index, exclude the CMS template files under `.github/`, the generated `code.json`, documentation, license, and linter configuration. That leaves no application source files, so the software estimate is zero. It does not measure time spent writing or reviewing documentation.
- Use verified counts for `reuseFrequency`. Omit the clone count when GitHub traffic data is unavailable.
