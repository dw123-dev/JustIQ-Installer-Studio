# Development roadmap

This roadmap describes intended milestones for the public JustIQ Installer Studio project. It is not a release announcement or a claim of completed functionality.

## 1. Public source foundation
- [ ] Review the existing application source and dependency licences.
- [ ] Remove credentials, private integrations, customer data and signing material.
- [ ] Select an appropriate open-source licence and include third-party notices.
- [ ] Publish build instructions, architecture overview and contribution guidelines.

## 2. Core installer authoring
- [ ] Provide a guided native Windows project workspace.
- [ ] Support product metadata, file mappings, shortcuts and installation scope.
- [ ] Generate and validate WiX source and real MSI packages.
- [ ] Add optional EXE bootstrapper support and explicit toolchain setup.

## 3. Reliability and release management
- [ ] Validate install, repair, uninstall and upgrade on supported Windows environments.
- [ ] Provide build logs, checksums, progress and error recovery.
- [ ] Document code-signing workflows using user-controlled keys.
- [ ] Establish reproducible builds, automated tests and verified downloadable releases.
- [ ] Design a secure, opt-in update workflow with versioned release metadata.

## 4. Advanced packaging and community
- [ ] Evaluate additional package formats and enterprise deployment needs.
- [ ] Expand CLI automation, examples and documentation.
- [ ] Prioritize real community feedback, accessibility and compatibility fixes.

## Release gates

A capability is considered supported only when its implementation, tests and relevant Windows behavior have been verified. Unverified features must remain clearly labeled. External tools must be distributed or acquired in accordance with their applicable licences.

## Feedback

Open an issue with your Windows version, intended package format, use case and expected behavior. Do not post private project files, credentials, signing keys or customer information.
