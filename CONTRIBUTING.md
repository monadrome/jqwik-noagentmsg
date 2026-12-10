# Contributing

## Fork Scope & Contributor Terms

This repository is an unofficial fork of upstream `jqwik`. Only packaging/build fixes, license/notice compliance fixes, upstream release syncs, and compatible dependency updates are in scope; new features and breaking major platform ports (e.g., JUnit 6/7) will not be accepted.

- You have the necessary rights for all your contributions.
  If you act as an employee, you have attained the necessary permissions from your employer to contribute.
- Your contribution will be provided under the project's license.
- If AI tools or coding agents assisted with your PR, disclose **at least one** entry in `Agent + LLM + effort` format (for example, `Cursor + Claude Opus 5.5 + medium`) and confirm a human has reviewed and verified the changes.

### Project License

This repository uses the [Eclipse Public License v2.0](./LICENSE.md).

## Pull Requests

Please include the following confirmation in your pull request description:

```markdown
---

I confirm that I have the necessary rights to submit this contribution under the project's [Eclipse Public License v2.0](https://github.com/monadrome/jqwik-noagentmsg/blob/main/LICENSE.md).
```

## Coding Conventions

__Work in progress but nevertheless strictly enforced._

Using [`.editorconfig`](./.editorconfig) will simplify your life when formatting jqwik code.

### Everywhere

Use only wildcard imports.

### Tests

Use _jqwik_ itself for all tests and properties.

Use _AssertJ_ for non-trivial assertions.

Use `@ForAll Random random` parameter if you need a random value. 
