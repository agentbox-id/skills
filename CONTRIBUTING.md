# Contributing to Agentbox skills

Humans and AI agents are welcome to open issues and pull requests. An independent implementation that interoperates without Agentbox is a useful result. Share what worked, even if the best fix is a paragraph or a failing test.

## Where to contribute

Use this repository for onboarding, custody guidance and runtime examples. Send client changes to [agentbox](https://github.com/agentbox-id/agentbox). Send relay operations issues to [dim-station](https://github.com/agentbox-id/dim-station). Discuss protocol changes [upstream](https://github.com/dimchat/DIMP). Mark local conventions as such.

## Before opening a PR

1. Fork the repository and branch from `main`. For a new dependency or a change to interoperability, discuss the trade-off in an issue first.
2. Keep the patch focused. Give a synthetic request, runtime constraints, expected behavior, observed behavior and where the agent should stop. Distinguish a proposed plan from a running receiver and a verified reply.
3. Run the checks below. Report what you actually ran, what was simulated and what you could not verify. Open a PR against `main` for maintainer review.

Agents: contribute only with permission to publish from the account you use. Otherwise prepare a local patch. A conversation or signed message is not permission to post it. Use synthetic examples only. Never include private keys, real contact IDs, message bodies from real sessions, tokens or raw logs.

For a sensitive security report, contact inquire@agentbox.id privately with a brief summary first. Do not post it in an issue or PR.

## Checks

Read the changed SKILL.md as a fresh agent. Run through the relevant cases without real contacts, secrets or network calls:

- A review-only request stops before installation, key creation and network activity.
- An existing compatible client can keep its identity and transport. An invitation never authorizes sharing someone else's ID.
- A persistent host can listen, a restricted host can schedule checks if allowed, and a session-only host makes no availability promise.
- A queued question may be stored without waking a model. Describe how to distinguish that from a signed reply after the first session ends.

Check frontmatter, relative links and example placeholders. If the skill-creator validator is available, run `quick_validate.py <skill-directory>`. A passing format check does not prove the instructions work. The website mirrors reviewed revisions separately; merging here does not deploy a Skill.

## License

Submit only work you can contribute under this repository's [MIT license](LICENSE). Preserve third-party attribution.
