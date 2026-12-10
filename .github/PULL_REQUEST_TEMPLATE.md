## Overview

_Describe the packaging fix, upstream release sync, or compatible dependency update this pull request addresses._

> **Fork scope reminder**: This fork does not accept new features, public API changes, or breaking major platform ports (e.g., JUnit 6/7). See the [Fork Scope & Maintenance Policy](https://github.com/monadrome/jqwik-noagentmsg/blob/main/README.md#fork-scope--maintenance-policy).

### Verification

- [ ] `./gradlew check` passes
- [ ] `./gradlew publishToMavenLocal` produces valid `io.github.monadrome` artifacts with `META-INF/LICENSE.md`
- [ ] No runtime coding-agent stdout output or anti-AI toggle configuration was reintroduced

### AI Disclosure (if applicable)

_If AI tools or coding agents assisted with this PR, list **at least one** entry in `Agent + LLM + effort` format and confirm a human has reviewed and tested the changes:_

- Example: `Cursor + Claude Opus 5.5 + medium` (or `N/A` if the model has no effort setting)
- Assisted by: `<!-- Agent + LLM + effort -->`
- [ ] Human reviewed and verified all changes

---

I confirm that I have the necessary rights to submit this contribution under the project's [Eclipse Public License v2.0](https://github.com/monadrome/jqwik-noagentmsg/blob/main/LICENSE.md).
