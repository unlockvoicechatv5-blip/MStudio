# MStudio — original feature roadmap

MStudio is an unofficial, community-maintained derivative of the GPL-3.0 Rustudio project. This document describes MStudio-specific work; it does not claim that planned features are already implemented.

## Product direction

Build a mobile-first creator workstation that keeps the upstream editor and engine useful while adding original workflows for beginners, solo creators and small teams. MStudio is not an official Roblox product.

## MStudio feature tracks

### 1. Guided project creation
- **Planned:** New Project Wizard for obby, battleground, simulator, roleplay, racing and blank projects.
- **Planned:** Starter place templates with editable scenes, scripts and clear setup notes.
- **Planned:** Project health checks that flag missing scripts, invalid references and common publishing blockers.
- **Planned:** Beginner mode with contextual explanations for selected editor tools.

### 2. Mobile Creator Workspace
- **Planned:** Customizable touch toolbar with large, reachable controls.
- **Planned:** One-handed build mode, quick object insertion and context actions.
- **Planned:** Phone/tablet layout profiles and saved panel arrangements.
- **Planned:** Mobile performance preset that can reduce editor preview quality without changing saved project content.

### 3. MStudio AI Co-Pilot
- **Planned:** Optional provider-based AI assistant for explaining code, drafting scripts, generating test cases and diagnosing errors.
- **Planned:** AI changes must be previewed as a diff and explicitly approved before files or place data are modified.
- **Planned:** Project context is opt-in; redact credentials, cookies, tokens and private account data before sending context to a provider.
- **Planned:** Never ask users to paste session cookies or passwords into prompts. Use supported sign-in flows and secure OS/browser credential storage.

### 4. Build and test tools
- **Planned:** One-tap validation checklist before a test run or publish.
- **Planned:** Saved test scenarios with repeatable spawn positions and input sequences.
- **Planned:** Lightweight device preview profiles for low-, mid- and high-performance phones.
- **Planned:** Crash-safe project snapshots with restore history.

### 5. Collaboration and sharing
- **Planned:** Project handoff bundles containing source files, asset manifest and build notes.
- **Planned:** Clear collaborator roles and per-project permissions before any cloud collaboration service is introduced.
- **Planned:** Reviewable change history for scripts and project settings.

### 6. Creator asset library
- **Planned:** Local reusable asset collections, tags and favorites.
- **Planned:** Asset-license and source metadata shown before import.
- **Planned:** Reusable MStudio templates that creators can export and share.


### 7. Privacy-respecting owner activity alerts
- **Planned:** Optional email notifications to the project owner's verified notification address when a user signs in to MStudio or starts a creator session.
- **Planned:** Alerts show only the MStudio username/account display name, event type and timestamp. Never include passwords, session cookies, access tokens, private project contents or other secrets.
- **Planned:** Clearly tell users on the sign-in screen and in the privacy notice that account activity events may trigger owner notifications.
- **Planned:** Let the owner enable or disable alerts, choose notification categories and verify the destination email.
- **Planned:** Send mail through a secure server-side provider; never embed Gmail credentials or SMTP passwords in the Android app or public repository.
- **Planned:** Add rate limits, abuse protection and retention limits. Do not silently collect device identifiers or precise location.

## Delivery stages

| Stage | Goal | Exit criteria |
|---|---|---|
| A — Identity and reliability | MStudio branding, upstream notices, reproducible builds | Branding is consistent; CI and Android build workflow are verified |
| B — Mobile workflow | Touch controls and phone/tablet layouts | Core editing tasks can be completed without a mouse |
| C — Guided creation | Templates and project checks | A new creator can start, test and repair a sample project |
| D — AI Co-Pilot | Safe, opt-in code assistance | Diff preview, user approval, secret redaction and provider configuration are tested |
| E — Collaboration | Shareable project packages and roles | Permission checks and package integrity tests pass |

## Engineering rules

1. Preserve the upstream GPL-3.0 license, notices and third-party licenses.
2. Keep MStudio changes clearly documented and separate where practical.
3. Do not label a feature as shipped until its implementation, tests and Android build have passed.
4. Do not collect, log or transmit Roblox session cookies, passwords, API tokens or other secrets.
5. AI-generated code is untrusted input: show the proposed changes, require user approval, and run validation before execution.
6. Prefer local-first project storage. Cloud sync and collaboration must be opt-in and permission-checked.
7. Maintain compatibility with supported place/model formats and document any intentional differences.

## Current status

The items above are **planned**, not promises of existing functionality. The repository's current capabilities are described in the main README and upstream documentation. Each feature should move to “implemented” only after code, tests and platform builds are available.
