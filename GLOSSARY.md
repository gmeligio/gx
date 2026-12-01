# gx

Pins, locks, upgrades and audits the CI actions and components a repository's workflows depend on.

## Language

**Forge**:
A code-hosting platform, such as GitHub or GitLab, whose actions or components gx resolves.
_Avoid_: platform, host, provider

**Version**:
A bare semantic version such as `4`, `4.1` or `4.1.0`, independent of any forge.
_Avoid_: normalized version

**Version tag**:
The git tag that names a release of a **Version**, such as `v4.1.0` on GitHub or `4.1.0` on GitLab.
_Avoid_: lookup tag

**Tag convention**:
A **Forge**'s rule for turning a **Version** into its **Version tag**.
_Avoid_: normalization, v-prefix rule
