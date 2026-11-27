# Test Matrix — IOS

**Status:** test plan only, no tests executed. Update each row with device/OS, test date, issue link, result and proof.

# Cross-platform Test Matrix

**Status:** planned; no tests have been executed. Add results by device/build with evidence.

| ID | Area | iOS | Android | Type | Evidence needed |
|---|---|---|---|---|---|
| T-001 | Routine crosses midnight | Planned | Planned | Unit | Fixed-clock tests |
| T-002 | Repeat weekdays + DST + timezone | Planned | Planned | Unit/manual | Deterministic test and device log |
| T-003 | Denied and revoked permissions | Planned | Planned | UI/manual | Screenshot / steps |
| T-004 | Selected app blocking | Planned | Conditional | Physical-device | Video + OS version |
| T-005 | Strict exceptions & system app safety | Unverified | Unverified | Physical-device | Explicit result matrix |
| T-006 | Scheduled start/end | Unverified | Unverified | E2E/manual | Actual vs expected time |
| T-007 | App kill / reboot / battery saving | Unverified | Unverified | E2E/manual | Test report |
| T-008 | 60-second normal exit | Planned | Planned | UI/unit | Fake clock + real interaction |
| T-009 | Emergency call / alarm safety | Must pass | Must pass | Physical-device | Manual verification |
| T-010 | Success streak / unverified states | Planned | Planned | Unit | Fixtures |
| T-011 | Accessibility / localization | Planned | Planned | UI/manual | VoiceOver/TalkBack |
| T-012 | Store distribution installation | Not started | Not started | Beta | Install test |

**Result entry:** `ID; platform; build; commit; device; OS; setup; expected; actual; PASS|FAIL|BLOCKED|NOT_RUN; evidence URL; reviewer; date`.

**Critical rule:** A passing simulator/emulator UI test does not count as evidence that OS app-blocking policy works on a physical phone.
