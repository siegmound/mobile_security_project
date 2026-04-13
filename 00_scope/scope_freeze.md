# Scope Freeze

## Project title
Security and Privacy Assessment of Android Companion Apps for Bluetooth Headphones

## Project type
Project Option #1 — Security Report

## Platform
Android only

## Targets
- Main target: Sennheiser Smart Control Plus
- Secondary target: Philips Headphones
- Fallback target: Xiaomi Earbuds

## Core focus
- General security assessment of the mobile app
- Privacy assessment
- Network assessment
- Local storage assessment
- Bluetooth-related workflow assessment at the app level

## Advanced scope
- Runtime instrumentation with Frida / Objection
- Certificate pinning assessment and bypass attempts where justified
- Stronger runtime inspection of trust, telemetry, auth, BLE-related code paths

## Bonus scope
- Firmware / update workflow assessment

## Out of scope
- SDR/Ubertooth-based radio tracking as the main project
- Pure RF fingerprinting experiments
- Aggressive cloud-side exploitation outside safe lab conditions
- Hardware/firmware modification of headphones unless explicitly justified

## Research questions
1. Does the application request permissions that are excessive relative to its features?
2. Does static analysis reveal insecure configurations, risky code patterns, or exposed sensitive logic?
3. Are local data, tokens, identifiers, and cached artifacts stored securely?
4. Are network communications appropriately protected and privacy-conscious?
5. Are Bluetooth-related workflows implemented with reasonable trust assumptions?
6. Are firmware/update workflows observable from the app side, and do they expose weak trust or integrity signals?
7. How does the security and privacy posture of the main app compare with the secondary target?

## Minimum success criteria
A rigorous and well-documented assessment is completed even if no critical findings are discovered.

## Ideal success criteria
- At least one concrete and well-supported security finding or near-finding
- At least one concrete and well-supported privacy finding or near-finding
- A meaningful comparison between the two apps
- A credible Bluetooth-related workflow section
- A useful firmware/update bonus section, if feasible

## Ethical and operational constraints
- Testing is limited to owned or authorized devices, accounts, and hardware.
- No active testing against third-party users or services beyond controlled, course-appropriate actions.
- No claims of exploitability without adequate supporting evidence.
- Rooting of the Poco F1 is allowed only if clearly justified by testing needs.

## Current status
- [ ] Scope approved for execution
- [ ] Research questions finalized
- [ ] Toolchain ready
- [ ] APK acquisition complete
