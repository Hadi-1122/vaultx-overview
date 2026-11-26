# VaultX — Overview

**An offline-first, ultra-premium digital banking app for iOS & Android — built for the Pakistani market with international payments.**

> This repository is a **public overview for review**: product scope, architecture, security model and screenshots.
> The full source code lives in a private repository.

> ⚠️ **Simulation.** VaultX does not connect to any bank, card scheme or payment network. Every balance, card and payment is
> stored and processed locally on the device. Account numbers, IBANs and the `VLTX` bank code are fictional.

---

## Screenshots

| Payments hub | Raast & IBFT | Send abroad |
|:---:|:---:|:---:|
| <img src="screenshots/payments.png" width="240" /> | <img src="screenshots/raast-ibft.png" width="240" /> | <img src="screenshots/international.png" width="240" /> |

| Analytics | Mobile top-up |
|:---:|:---:|
| <img src="screenshots/analytics.png" width="240" /> | <img src="screenshots/topup.png" width="240" /> |

---

## What it does

| Area | Highlights |
|---|---|
| **Security** | 6-digit vault PIN, Face ID / Touch ID, escalating lockout, one-time recovery code, auto-lock, encrypted database |
| **Accounts** | Current, savings and multi-currency accounts (PKR, USD, EUR, GBP, AED, SAR, INR), PK-format IBANs, PDF/CSV statements |
| **Pakistan payments** | Raast (IBAN or Raast ID), IBFT, JazzCash / Easypaisa wallets, mobile top-up with operator detection (Jazz, Zong, Telenor, Ufone), bills, beneficiaries, scheduled payments |
| **International** | Outward remittance with transparent quotes (rate, markup, fees), OUR / SHA / BEN charges, purpose of payment, IBAN & SWIFT/BIC validation, delivery tracker |
| **QR payments** | Personal payment QR (with optional amount); pay by camera scan, photo or pasted link |
| **Tap to Pay** | Simulated contactless checkout that honours each card's contactless setting, status and daily limit |
| **Cards** | Virtual & physical debit / credit cards with 3D flip, freeze, limits, channel controls, biometric-gated reveal |
| **Wealth** | Savings goals, fixed deposits, loans with amortisation schedules, budgets with alerts, spending analytics |
| **Records** | Searchable history, receipts, notifications, encrypted backup & restore, demo data mode |

## Design

- Two themes — **Midnight** (dark, default) and **Ivory** (light) — with gold accents, Manrope + Fraunces typography
- 3D interface: drawer that swings the app like a door, tilt-and-flip cards, stacked wallet, cover-flow account carousel
- Collapsible, frosted headers across the whole app; haptics; spring animations; keyboard-aware forms

## Architecture

```mermaid
flowchart TD
  UI["Expo Router screens<br/>(drawer + stack, protected group)"] --> Hooks["useData / useAction<br/>(memoised reads, haptics, toasts)"]
  Hooks --> Services["Domain services<br/>banking · cards · pk · intl · qr · wealth · budgets · analytics"]
  Services --> Ledger["Ledger engine<br/>double-entry · append-only · idempotent"]
  Ledger --> DB[("SQLite + SQLCipher<br/>on device")]
  Services --> Crypto["Crypto<br/>PBKDF2 · HMAC · XChaCha20-Poly1305"]
  Crypto --> Keychain[["iOS Keychain /<br/>Android Keystore"]]
```

- **Stack:** React Native (Expo SDK 58), TypeScript, Expo Router, Reanimated, Gesture Handler, expo-sqlite (SQLCipher)
- **No backend.** No cloud, no analytics SDKs, no paid APIs. The database is the single source of truth.
- **Ledger:** every money movement is a balanced double-entry transaction in integer minor units, posted atomically
  with idempotency keys. Entries are append-only (enforced by database triggers); corrections are compensating reversals.
  Pending card holds, settlement, FX legs and fees are all ledger entries. An integrity check re-derives every balance.
- **Testability:** the same synchronous database adapter runs on `expo-sqlite` in the app and `node:sqlite` in tests,
  so the 64 automated tests exercise the real SQL, not mocks.

## Security model

| Concern | Approach |
|---|---|
| Data at rest | SQLCipher (AES-256) with a random key stored in the Keychain / Keystore; a missing key opens a recovery screen rather than silently creating a new vault |
| PIN | PBKDF2-HMAC-SHA256 over HMAC(device pepper, PIN); lockout after repeated failures; hashes upgraded transparently on login |
| Sensitive actions | Card reveal and Tap to Pay require Face ID or the vault PIN — never the device passcode |
| Recovery | One-time recovery code, stored hashed and rotated on use |
| Backups | XChaCha20-Poly1305, key derived from the user's passphrase (audited `@noble` libraries) |
| Money | Integer minor units only; FX with BigInt half-up rounding |

## Quality

- 64 automated tests: ledger balance & atomicity, idempotency, rollback, holds & reversals, FX rounding, card limits,
  loans, deposits, budgets, PIN lockout, recovery, encrypted backup/restore, migrations, QR codes, PK IBAN & Raast/IBFT,
  international quotes and charges
- Strict TypeScript, zero type errors

---

© VaultX. All rights reserved. Shared for review only; no licence is granted to copy or redistribute.
