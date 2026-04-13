# Research Questions

## Main research questions
1. Does **Sennheiser Smart Control Plus** expose security weaknesses through its Android application design, configuration, local storage, or network behavior?
2. Does **Sennheiser Smart Control Plus** present relevant privacy risks related to permissions, telemetry, location-based features, device identifiers, or account-device linkage?
3. Are there meaningful differences between **Sennheiser Smart Control Plus** and **Philips Headphones** in terms of permissions, privacy exposure, storage behavior, and observable network interactions?
4. Can the Bluetooth-related workflows of the main target be characterized at the application level in a way that reveals weak assumptions, security-relevant logic, or privacy-sensitive metadata flows?
5. Are there observable update or firmware-management behaviors in the main target that deserve security attention from the mobile-application perspective?

## Supporting questions
6. Which permissions are strictly necessary for the core functionality of each app, and which ones appear excessive or weakly justified?
7. Are any sensitive artifacts stored locally in plaintext or in an unnecessarily exposed way?
8. Are authentication, session, telemetry, and update-related flows observable and consistent with good mobile security practice?
9. Is certificate pinning present, and if so, can it be characterized or bypassed in a controlled laboratory setting?
10. Which findings are reproducible, which remain partial, and which are blocked by technical or ethical limitations?

## Session 1 validation checklist
- [ ] Each research question is testable
- [ ] Each research question maps to at least one assessment phase
- [ ] None of the questions pushes the project outside Mobile Security
- [ ] The comparison question between apps is realistic given time and tooling
- [ ] The firmware question is clearly marked as bonus
