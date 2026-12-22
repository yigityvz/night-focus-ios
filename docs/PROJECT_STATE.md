# PROJECT_STATE — Night Focus iOS

**Last checked:** 2026-12-22
**Repository:** https://github.com/yigityvz/night-focus-ios
**Visibility:** PUBLIC
**Default branch:** main
**Working agreement:** v2.0 — APPROVED
**Roadmap:** v2.0 — APPROVED
**Current stage:** Project preparation — IN PROGRESS
**Development entry point:** I00.1 — NOT STARTED
**Active development issue:** #1 — IOS-001

## Evidence register

| Area | Status |
|---|---|
| Product concept | DECIDED |
| Swift + SwiftUI | DECIDED |
| Separate native repositories | DECIDED |
| Educational development workflow | APPROVED |
| Working agreement v2.0 | APPROVED |
| iOS roadmap v2.0 | APPROVED |
| Android roadmap v2.0 | APPROVED |
| GitHub repository | CREATED / PUBLIC |
| Initial repository commit | VERIFIED |
| Native Xcode project | CREATED LOCALLY / UNTRACKED |
| Physical iPhone build | NOT VERIFIED |
| Codex UI/UX designs | REPORTED CREATED / NOT REVIEWED |
| Blocking feasibility | NOT TESTED |
| Automated tests | NOT STARTED |
| Store distribution | NOT STARTED |

## Git/GitHub evidence

- Last verified remote commit: f4233c9
- Verification date: 2026-12-22
- Preparation branch: docs/preparation-v2
- Development branch: feat/ios-foundation
- Development issue: https://github.com/yigityvz/night-focus-ios/issues/1
- Issue state: OPEN
- Native project directory: NightFocus/
- Preparation PR: pending
- Successful build evidence: none
- CI evidence: none

## Accepted decisions

- iOS development first; Android development later.
- Native Swift and SwiftUI application.
- Local-first MVP.
- Strict and Flexible modes.
- Emergency access and safe device-owner exit.
- ChatGPT provides educational coding guidance.
- User writes and executes application code.
- Codex is reserved for UI/UX design.
- Main phases contain smaller learning and implementation phases.
- Push, PR and merge only at main phase completion.
- Local checkpoints are allowed during subphases.
- Preparation documentation is a separate Git workflow.

## Pending validation

- Physical iPhone build and signing.
- Minimum supported iOS version.
- FamilyControls entitlement and authorization.
- ManagedSettings and DeviceActivity feasibility.
- Strict Mode limitations and safe exit behavior.
- Existing UI/UX design review.
- Final early-exit and streak rules.
- App Store distribution requirements.

## Next single action

Complete the preparation documentation workflow.

After preparation is merged, start a new development
conversation at I00.1 and verify the existing local project.

Do not delete or recreate the existing Xcode project
without inspecting it first.

## Handoff rules

Before every handoff, record:

- Active main phase and subphase.
- Completed tasks and supporting evidence.
- Local branch, issue and last verified commit.
- Uncommitted and unpushed changes.
- Build and test results.
- Learning outcomes and technical decisions.
- Blockers and next single action.

Never mark an unverified task as completed.
Append session history to SESSION_LOG.md.
Follow WORKING_AGREEMENT.md and ROADMAP.md.
