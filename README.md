# AI coding standards

A reusable set of Markdown instructions for writing code that reads like English. The main function tells you what happens. Each helper shows how one step works.

## Use in another project

1. Copy [AGENTS.md](AGENTS.md) and the [language-specific](language-specific/) directory to the project root. If the project already has an instruction file, merge the relevant instructions and keep its existing rules.
2. Keep the general standards in `AGENTS.md` and the language guides you need. Remove links to omitted guides. For a CLI that uses another instruction file, put the general standards and guide index there and adjust relative paths as needed.
3. Try a small task and review the resulting diff against the checklist in [AGENTS.md](AGENTS.md#review-the-change).

For example, ask your coding tool to “Apply the Python guide to the export script. Make the workflow readable from the top-level function, preserve the CLI and output, and run the existing tests.”

## Extend the standards

Add one file per new situation under `language-specific/` and link it from [AGENTS.md](AGENTS.md). Explain when the rule applies, show a concrete example and call out language-specific limitations. Keep project commands and local exceptions in the consuming project's instructions.
