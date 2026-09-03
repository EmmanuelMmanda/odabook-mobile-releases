<p align="center">
  <img src="assets/icon.png" width="120" alt="OdaBook Mobile icon" />
</p>

<h1 align="center">OdaBook Mobile</h1>
<p align="center"><b>Smart business management — everything your business needs, in your pocket.</b></p>

<p align="center">
  <a href="https://github.com/EmmanuelMmanda/odabook-mobile-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/EmmanuelMmanda/odabook-mobile-releases?label=latest%20release&color=1e40af" alt="Latest release" />
  </a>
  <img src="https://img.shields.io/badge/platform-Android-3ddc84" alt="Android" />
  <img src="https://img.shields.io/badge/languages-English%20%7C%20Kiswahili-informational" alt="English and Swahili" />
</p>

<p align="center">
  <a href="https://github.com/EmmanuelMmanda/odabook-mobile-releases/releases/latest"><b>⬇ Download the latest APK</b></a>
</p>

---

OdaBook is the point-of-sale and business workspace built for Tanzanian traders — from Kariakoo
wholesalers moving phone accessories by the carton to neighbourhood shops selling one item at a
time. One app runs the counter, tracks stock, and keeps the books, in English or Kiswahili,
whether or not the connection holds.

## What it does

- **Point of sale** — fast checkout with barcode scanning, customer lookup, and instant receipts
  you can print to a network printer or share as a PDF.
- **Orders & purchases** — create, update, and track customer orders and supplier purchases from
  the same device you sell from.
- **Customers & suppliers** — a searchable, paginated directory with full create, edit, and
  delete history — not a flat contacts list.
- **Stock that stays honest** — every sale, order, and purchase moves stock through the same
  server-side rules the web app uses. No client can invent its own numbers.
- **Works when the signal doesn't** — sales and mutations queue on the device and retry
  automatically once connectivity returns. Nothing is lost to a dead zone in the market.
- **Price conflicts get caught, not guessed at** — if a price changes between when a sale was
  made offline and when it reaches the server, it's held for a manager to review, never
  silently accepted or silently discarded.
- **One account, many staff** — role-based access controls exactly what each device and each
  person can see and do, enforced by the server on every request.
- **Bilingual by default** — the entire workspace is available in English and Kiswahili,
  switchable per tenant.

Every business rule — pricing, stock, payments, permissions, totals — is decided by the OdaBook
server, never by the phone. The app is a fast, offline-tolerant window into your business, not a
second source of truth.

## Download

Grab the latest signed APK from the [**Releases**](https://github.com/EmmanuelMmanda/odabook-mobile-releases/releases/latest) page. Each release includes:

| File | What it's for |
|---|---|
| `odabook-mobile-<version>-build<code>-universal.apk` | The installable app — works on `armeabi-v7a`, `arm64-v8a`, `x86`, and `x86_64` devices. |
| `SHA256SUMS.txt` | Checksum to confirm your download wasn't corrupted or tampered with. |
| `release-manifest.json` | Machine-readable version, signing certificate, and upgrade metadata. |

Requires Android 7.0 (API 24) or newer.

## Verify what you install

Every OdaBook APK is signed with the same production key across a given release line. Before
installing, especially on a device you didn't build yourself, confirm the download matches:

```sh
sha256sum -c SHA256SUMS.txt
```

Then confirm the file is signed with an OdaBook key:

```sh
apksigner verify --print-certs odabook-mobile-*-universal.apk
```

The current signing certificate fingerprint (SHA-256) is published in every release's
`release-manifest.json`. If a device is coming from a much older install (1.13.19 or earlier),
it was signed with a previous certificate and needs a clean uninstall/reinstall rather than an
in-place update — that release's manifest explains why.

## All versions

Every published version, going back to the first public release, stays available on the
[Releases page](https://github.com/EmmanuelMmanda/odabook-mobile-releases/releases) — each with
its own APK, checksum, and release notes. Nothing is ever deleted or silently replaced.

## What this repository is

This repository holds **public Android binaries only** — no source code, no secrets, no customer
data, no logs. The OdaBook application itself is closed-source; this repository exists so anyone
can download and independently verify the app they're installing.

---

<p align="center"><sub>OdaBook — built in Tanzania, for Tanzanian businesses.</sub></p>
