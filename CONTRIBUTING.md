# Contribution guidelines

Thank you for helping to improve this list. Please read these guidelines before opening a pull request.

## What belongs on the list

An entry must meet all of the following:

1. **Open source.** It has a public repository under an open source licence. Projects without a licence file are not listed.
2. **Relevant.** It runs language models locally or on your own servers and exposes, or routes to, an OpenAI-, Anthropic- or Ollama-compatible HTTP API, or it is a tool or reference for testing such servers. The description must say which of these APIs the project documents. Hosted services and closed source apps are not listed.
3. **Active.** It has had commits in roughly the last two years and the repository is not archived. Archived or unmaintained projects are removed.
4. **Usable.** It is a working project with documentation that explains how to install and use it, not a placeholder, a tutorial snippet or a marketing page.

## Entry format

```markdown
- [Name](https://link) - One factual sentence ending with a period.
```

- Use the project's own name and link to its canonical repository.
- Keep the description to one sentence. Say what it is and what it does in plain language.
- Use neutral, factual wording. Avoid superlatives, marketing terms and pricing or business language.
- Do not add badges, emoji or star counts.

## Ordering

Entries are ordered alphabetically by name within each section, ignoring case. Place your entry in the right position; do not append it to the end of a section.

## Pull requests

- **One entry per pull request.** This keeps review and discussion focused. Fixes to several existing entries (for example several broken links) may be grouped.
- Use a title of the form `Add <Name> to <Section>`.
- In the description, say why the project meets the criteria above, and link to evidence of recent activity (for example a recent commit or release).
- If you claim API compatibility in the description (for example Anthropic `/v1/messages`), link to the project's documentation for it in the pull request.

## Disclose affiliation

If you maintain, work for, or are otherwise affiliated with the project you are adding, say so in the pull request. Affiliated entries are welcome and are judged by the same criteria. The list maintainers mark their own projects with "(maintained by the list authors)" and projects from organisations they are affiliated with with "(maintained by the list authors' affiliates)".

## AI-assisted contributions

Pull requests written with the help of AI tools are fine. The human opening the pull request is responsible for it and must have opened every link and checked that each description is accurate.

## Link check

Every pull request runs an automated link check (`.github/workflows/links.yml`). It must pass before a pull request can be merged. The same check also runs weekly, and dead links found there are fixed or removed.

## License

By contributing, you agree that your contribution is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/).
