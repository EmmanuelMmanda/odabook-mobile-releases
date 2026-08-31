# OdaBook Mobile Releases

Public Android binaries only for OdaBook Mobile. This repository contains no source code, secrets, customer data, or internal logs.

Each version directory contains APK artifacts, SHA256SUMS.txt, release-manifest.json, and release-notes.md. Install only APKs matching the installed package and signing certificate. The Laravel API is the update policy authority.

Pushing a version tag matching `v*.*.*` publishes that directory as an immutable
GitHub Release through the repository workflow. APKs are kept below the normal
Git file-size limit so the binary-only repository remains reproducible.
