# JustIQ Installer Studio

**A simpler way to build professional Windows installers.**

JustIQ Installer Studio is a desktop installer-authoring project intended to help independent developers and small teams package Windows applications without having to learn every detail of Windows Installer or manually maintain complex installer scripts.

> **Project status:** Public concept and roadmap. Application source code and downloadable builds have not yet been published in this repository. Features below describe intended capabilities, not a verified release.

## The idea

Developers should be able to turn an existing application folder into a professional installation package through a guided workflow, while retaining access to advanced packaging options when needed. The project aims to use established Windows packaging toolchains rather than invent a proprietary installer format.

## Planned capabilities

| Area | Intended functionality |
| --- | --- |
| Project setup | Import an application folder, set product name, publisher, version, icon and architecture |
| Package authoring | Configure installation directories, file mappings, shortcuts and Windows resources |
| MSI and EXE | Generate MSI packages and optional EXE bootstrappers using compatible WiX tooling |
| Installer experience | Configure wizard appearance, branding, prerequisites and installation scope |
| Updates | Maintain stable upgrade identities and support versioned releases and controlled updates |
| Build management | Preflight validation, background builds, progress reporting and actionable logs |
| Signing and verification | Integrate user-managed signing certificates and verify artifact integrity |
| Testing | Validate clean installation, upgrade, repair and uninstall on Windows |
| Automation | Expose repeatable build workflows through a shared engine and command-line interface |

## Intended workflow

1. Create a project or import a built Windows application.
2. Configure product metadata and installation resources.
3. Select the package type and review toolchain requirements.
4. Run preflight checks, then build the package.
5. Inspect build logs and test the resulting installer in an isolated Windows environment.
6. Sign and distribute verified packages when ready.

## Project principles

- A guided experience for beginners, with advanced controls for experienced developers.
- Real installer artifacts, transparent logs and reproducible tests.
- Local-first project management and explicit approval for tool installation, signing and publishing.
- No hidden elevation or automatic exposure of credentials, signing keys or customer data.
- Respect upstream tool licences, maintain attribution and document external dependencies.

## Roadmap and participation

See [ROADMAP.md](ROADMAP.md) for proposed milestones. Feedback, use cases and packaging requirements are welcome through [GitHub Issues](https://github.com/dw123-dev/JustIQ-Installer-Studio/issues).

The intention is to establish a genuine open-source project. Source distribution and licensing will be finalized after the code and dependency rights have been reviewed. No software licence is granted by this concept document.

## Maintainer

[dw123-dev](https://github.com/dw123-dev) · JustIQ Installer Studio
