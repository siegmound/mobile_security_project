# Scope Freeze

## Project title
**Security and Privacy Assessment of Android Companion Apps for Bluetooth Headphones**

## Project type
**Project Option #1 – Security Report**

## Main target
- **Sennheiser Smart Control Plus**

## Comparative target
- **Philips Headphones**

## Fallback comparative target
- **Xiaomi Earbuds**

## Platform
- **Android only**

## Main objective
Perform a structured **security and privacy assessment** of Android companion applications for Bluetooth headphones, using **Sennheiser Smart Control Plus** as the main case study and **Philips Headphones** as the comparative target.

## Core scope
The core scope of the project includes:
- static analysis of the APKs
- dynamic analysis of the apps during execution
- network traffic inspection
- local storage assessment
- privacy assessment
- Bluetooth-related workflow analysis at the app level
- comparative analysis between the two apps
- final security report with findings and recommendations

## Advanced scope
The advanced scope of the project includes:
- runtime instrumentation with Frida/Objection
- certificate pinning bypass attempts
- deeper runtime inspection of trust, token, telemetry, and BLE-related logic

## Bonus scope
The bonus scope of the project includes:
- firmware/update workflow analysis
- limited inspection of update integrity logic from the application side

## Out of scope
The following activities are explicitly out of scope:
- radio-frequency tracking as the core topic
- SDR/Ubertooth as the main methodology
- cloud-side exploitation outside controlled and ethical testing
- invasive hardware modification of the headphones
- firmware reverse engineering as a standalone project
- aggressive actions against third-party systems or accounts

## Assessment areas
The project will focus on the following areas:
1. Application attack surface
2. Permission model and privacy exposure
3. Network security and backend interaction
4. Local data storage and sensitive information persistence
5. Bluetooth-related app-device workflow
6. Update and firmware logic as bonus section

## Success criteria
### Minimum success
A rigorous, well-documented mobile security assessment with reproducible methodology and structured reporting, even if no critical vulnerability is found.

### Ideal success
- concrete security findings
- concrete privacy findings
- meaningful comparison between apps
- strong Bluetooth-related workflow characterization
- useful bonus observations on firmware/update logic

## Current assumptions to verify
- TODO: exact Sennheiser APK version
- TODO: exact Philips APK version
- TODO: exact Philips device model available for testing
- TODO: decide whether Session 1 includes APK acquisition or only repository/scope setup

## Scope freeze decision
This document is considered frozen at the end of Session 1 unless a justified scope change is explicitly logged in `notes/session_log.md`.
