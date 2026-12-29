# GI DIGITAL WALLET — Project Status

**Status date:** 29 December 2026  
**Repository:** `gwavesdigital/Gidigitalwallet`  
**Branch:** `main`  
**Purpose:** Living progress tracker. Update this document after each wallet milestone, audit, or release-readiness step.

## Status legend

- [x] Implemented in the current prototype / verified in repository
- [~] Designed or partially implemented; integration or testing remains
- [ ] Pending

> A checked prototype item does not mean production-ready. Sensitive data must not be entered until secure storage, encryption, authentication and recovery have been implemented and independently tested.

## 1. Product foundation

- [x] GI DIGITAL WALLET identity and approved logo direction
- [x] Light / Dark theme direction; System is the initial preference
- [x] Telugu and English language direction
- [x] Twelve Wallet definitions retained in code; 10 active Wallets shown in Home
- [x] Four-tab footer: Home, Activity, Reminders, Profile
- [x] Full-screen Wallet navigation pattern
- [x] PWA-first, Android-later development strategy
- [~] Full cross-screen navigation and responsive audit
- [ ] Final accessibility and device compatibility audit

## 2. Wallet progress

### 1. Doc Wallet
- [x] Person folders: Myself, Father, Mother, Brother, Wife, Kids, Friend
- [x] Custom person folder concept and flow
- [x] Six document categories
- [x] Multiple image / PDF selection
- [x] Camera and gallery selection paths
- [x] Add Pages flow
- [x] Preview, rotate, remove-page and visual adjustment controls
- [x] Passport Photos and Signatures gallery-style presentation
- [x] Share / download options in the prototype
- [ ] Actual crop and scan-quality processing
- [ ] Image-to-PDF export
- [ ] Persistent encrypted file storage
- [ ] Secure sharing and full device testing

**Status:** Prototype implemented; storage and security work pending.

### 2. ID Wallet
- [x] Government IDs
- [x] Address Proofs
- [x] Tax & Financial IDs
- [x] Travel IDs
- [x] Other Identity Cards
- [x] Add / view / edit / delete prototype flow
- [x] Issuing authority and expiry-date fields
- [x] Image / PDF attachment preview
- [ ] Persistent encrypted record and file storage
- [ ] Sensitive-record re-authentication integration
- [ ] Common reminder-engine integration
- [ ] Full device testing

**Status:** Prototype implemented; persistence, security and shared reminders pending.

### 3. Security Wallet — DISABLED
- [x] Wallet definition and prototype code retained for possible future reconsideration
- [x] Hidden from the active Home Wallet grid and cannot be opened from Home
- [x] No new records can be created through the active app navigation
- [ ] Decide whether any legacy Security Wallet prototype data needs explicit deletion

**Status:** Disabled by product decision. Not part of the 10 active Wallets. No financial credentials should be entered or retained.

### 4. Password Wallet
- [ ] Design and confirm sections
- [ ] Add / view / edit / delete record flow
- [ ] Secure credential storage and reveal flow
- [ ] Reminder integration where applicable
- [ ] Testing

### 5. Social Wallet
- [ ] Design and confirm sections
- [ ] Profile and account reference management
- [ ] Add / view / edit / delete flow
- [ ] Reminder integration where applicable
- [ ] Testing

### 6. Card Wallet — DISABLED
- [x] Wallet definition retained in code for possible future reconsideration
- [x] Hidden from the active Home Wallet grid and cannot be opened from Home
- [ ] Decide whether any legacy Card Wallet prototype data needs explicit deletion

**Status:** Disabled by product decision. Not part of the 10 active Wallets.

### 7. Health Wallet
- [ ] Design and confirm sections
- [ ] Health record management
- [ ] Relevant expiry / renewal reminders
- [ ] Secure file handling
- [ ] Testing

### 8. Notes Wallet
- [ ] Design and confirm sections
- [ ] Notes create / view / edit / delete
- [ ] Search and favourites
- [ ] Optional date reminders
- [ ] Testing

### 9. Money Wallet — KEEP ACTIVE
- [ ] Design and confirm sections
- [ ] Budget and money records
- [ ] Expense tracking and reports
- [ ] Relevant maturity / renewal reminders
- [ ] Testing

### 10. Bill Wallet — KEEP ACTIVE
- [ ] Design and confirm sections
- [ ] Bill records and due dates
- [ ] Reminder and overdue handling
- [ ] Future payment integration assessment
- [ ] Testing

### 11. Subscription Wallet
- [ ] Design and confirm sections
- [ ] Plan and subscription records
- [ ] Validity and renewal dates
- [ ] Renewal reminders
- [ ] Testing

### 12. Planner Wallet
- [ ] Design and confirm sections
- [ ] Planner entries and dated tasks
- [ ] Custom reminders
- [ ] Testing

## 3. Shared reminder system — approved specification

- [x] One common reminder system for all 12 Wallets
- [x] Expiry and renewal dates supported where relevant
- [x] Default reminder intervals: 30, 15, 7 and 1 day before, plus due date
- [x] User can customise intervals per record (approved requirement)
- [x] On renewal, ask user to confirm the new date before scheduling again
- [~] Reminders preview exists for Security Wallet in the current prototype
- [ ] Connect all applicable wallet record types to the shared engine
- [ ] Upcoming / Due Today / Overdue / Completed lifecycle and history
- [ ] Persistent reminder scheduling
- [ ] PWA notification permission and delivery testing
- [ ] Android notification integration and testing

## 4. Shared app features

- [x] Full-screen Add New form — approved UI pattern
- [x] Record actions in a bottom sheet — approved UI pattern
- [x] Sensitive Wallet authentication — approved design
- [x] Re-authentication before revealing sensitive records — approved design
- [ ] Consistent record-menu implementation across all Wallets
- [ ] Favourites across all applicable Wallets
- [ ] Activity history connected to real record changes
- [ ] Global search and filtering
- [ ] Common data model and storage abstraction

## 5. Security and privacy — release blockers

- [~] Browser-side device-authentication prototype exists
- [ ] Trusted server-side authentication verification
- [ ] Encryption at rest for records and files
- [ ] Secure key generation, storage, rotation and recovery
- [ ] Secure file access and sharing controls
- [ ] Session lock, backgrounding and timeout tests
- [ ] Backup, restore and device migration
- [ ] Threat modelling and independent security review
- [ ] Privacy policy and data-handling documentation

## 6. PWA and Android release

- [x] PWA manifest and service-worker files exist
- [ ] Install / update / offline behaviour testing
- [ ] Cross-device and browser testing
- [ ] Persistent storage and data recovery testing
- [ ] Notification testing
- [ ] Production security review before public use
- [ ] Android native biometric and secure-storage implementation
- [ ] Android release build and QA
- [ ] Store listing assets, privacy disclosures and Google Play review

## 7. Working agreement for progress updates

After each Wallet is completed, update this file in the same repository commit or a follow-up commit:

1. Mark only features actually implemented and verified as `[x]`.
2. Use `[~]` for partial work, agreed design, or integration still pending.
3. Keep unstarted work as `[ ]`.
4. Add a short dated entry to the changelog with the Wallet, files changed, checks performed and known limitations.
5. Do not mark a Wallet complete until its agreed flows have been implemented and tested.
6. Keep security and production-readiness separate from visual / prototype completion.

## 8. Changelog

### 2026-12-29 — Wallet availability update
- Disabled Security Wallet and Card Wallet in the Home grid while retaining their definitions and prototype code.
- Updated Home count to 10 active Wallets; Money Wallet and Bill Wallet remain active.
- No existing data was deliberately deleted. This UI change does not provide secure storage or guarantee deletion of any legacy data.

### 2026-12-29 — Initial project tracker
- Added the living status checklist for all 12 Wallets and shared app systems.
- Recorded Doc Wallet and ID Wallet as implemented prototypes, with persistence and security still pending.
- Recorded Security Wallet as a prototype with five sections, demo-only credential fields and temporary reminder preview.
- Recorded the common reminder specification and release blockers.
- This is a baseline status document; it does not claim a new end-to-end device test.
