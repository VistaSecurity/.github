<div align="center">

<a href="https://www.vistasecurity.io">
  <img src="https://raw.githubusercontent.com/VistaSecurity/.github/main/profile/assets/banner.svg" alt="Vista Security: know where your cryptography lives" width="100%">
</a>

<br>

[![Platform release](https://img.shields.io/github/v/release/VistaSecurity/VistaPlatform-Distribution?label=Vista%20Platform&color=3772fe)](https://github.com/VistaSecurity/VistaPlatform-Distribution/releases/latest)
[![Agents release](https://img.shields.io/github/v/release/VistaSecurity/VistaPlatform-Agents?label=agents&color=3772fe)](https://github.com/VistaSecurity/VistaPlatform-Agents/releases/latest)
[![Agents licence](https://img.shields.io/badge/agents-Apache--2.0-8dd9d1)](https://github.com/VistaSecurity/VistaPlatform-Agents/blob/main/LICENSE)
[![Signed with Sigstore](https://img.shields.io/badge/releases-signed%20with%20Sigstore-8dd9d1)](https://github.com/VistaSecurity/VistaPlatform-Distribution/blob/main/VERIFY.md)

[Website](https://www.vistasecurity.io) ◆ [Documentation](https://docs.vistasecurity.io) ◆ [Install](https://www.vistasecurity.io/try/) ◆ [Release status](https://www.vistasecurity.io/release-status/)

</div>

**Vista Platform** is a self-hosted asset inventory, map and DCIM that knows
which cryptography every asset actually uses: certificates, keys, protocols and
algorithms, which of them a quantum computer will break, and a CycloneDX
Cryptographic Bill of Materials to hand to an auditor. Your inventory never
leaves your infrastructure.

## Start here

### Scan a network in five minutes

Two open-source command-line agents record the TLS and SSH versions, cipher
suites, key-exchange groups and certificates in use, from a capture file, from
addresses you name, or from a device's own configuration. No account, no
server, nothing uploaded.

[Get the agents →](https://github.com/VistaSecurity/VistaPlatform-Agents#quick-start)

### Run the whole platform

Vista Platform Core is free of charge: signed container images and a signed
Helm chart, on one host with Docker Compose or on your own Kubernetes cluster.

[Install Vista Platform Core →](https://github.com/VistaSecurity/VistaPlatform-Distribution/blob/main/INSTALL.md)

## Repositories

| Repository | What you'll find |
|---|---|
| **[VistaPlatform-Agents](https://github.com/VistaSecurity/VistaPlatform-Agents)** | The passive sensor and the device interrogation agent, open source under Apache-2.0. Use them standalone or as the collectors of Vista Platform. Linux, macOS and Windows. |
| **[VistaPlatform-Distribution](https://github.com/VistaSecurity/VistaPlatform-Distribution)** | Everything you need to run Vista Platform: install guides, each release's files, how to verify them, the issue tracker and the security-advisory intake. |

Vista Platform itself is proprietary, free of charge for Core, under the
[Vista Platform License](https://github.com/VistaSecurity/VistaPlatform-Distribution/blob/main/LICENSE.md).
Its source is not published; it ships as signed images and a signed chart.

## Verify what you run

Every image, chart, binary and release file carries a Sigstore signature tied
to the workflow that built it. Check before you install:
[the platform](https://github.com/VistaSecurity/VistaPlatform-Distribution/blob/main/VERIFY.md),
[the agents](https://github.com/VistaSecurity/VistaPlatform-Agents/blob/main/docs/verify-release.md).

## Get in touch

- A bug or a request: the issues of the repository it concerns.
- A vulnerability: the private advisory form described in each repository's `SECURITY.md`. Do not open a public issue.
- Anything else: [info@vistasecurity.io](mailto:info@vistasecurity.io)

<sub>Copyright 2026 Lakeshore Labs LLC (d/b/a Vista Security).</sub>
