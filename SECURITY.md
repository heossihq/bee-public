# Security Policy

## Supported versions

Only the latest release of each published Bee package is supported: the TypeScript SDK `@heossihq/bee` on npm, the Python SDK and MCP runtime `bee-sdk` on PyPI, the MCP server `io.github.heossihq/bee-public` in the Official MCP Registry, the Bee Code CLI `@heossihq/beecode` on npm, and the editor extension `Heossi.beecode` on the Visual Studio Marketplace and Open VSX. [PACKAGES.md](./PACKAGES.md) lists the current latest release of each. Every fix, including every security fix, ships in a new release and is not backported to earlier releases. Earlier releases stay published but are unsupported: upgrade to the latest release to receive fixes.

| Version | Supported |
| --- | --- |
| Latest release | Yes |
| Any earlier release | No, upgrade to the latest release |

Past releases are never unpublished, deleted or hidden because a newer release exists, so pinned installs keep working, builds stay reproducible and each release's published evidence stays verifiable. Registries and directories show the newest release as latest.

A release is deprecated only for a known vulnerability or an unusable defect, with a pointer to the fixed release, using the registry's own mechanism: `npm deprecate` on npm, or the `deprecated` status in the Official MCP Registry. Deprecated releases stay installable. Release tags are never deleted or moved.

## Reporting a vulnerability

Report suspected vulnerabilities privately to `bee-security@heossi.com`. Do not include secrets, customer data, or exploit details in a public issue.

Include the affected package or endpoint, observed and expected behavior, reproduction steps, impact, and a safe way to contact you. HEOSSI will acknowledge receipt, triage the report, coordinate remediation, and agree disclosure timing with the reporter.

Good-faith research that avoids privacy violations, service disruption, data destruction, social engineering, and unauthorized persistence is welcome. This policy does not authorize testing against other customers or exceeding your own account permissions.

For ordinary product support, use [bee.heossi.com/contact](https://bee.heossi.com/contact).
