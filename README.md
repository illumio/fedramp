# fedramp

Illumio authoritative FedRAMP Marketplace Certification Package Overview.

This repository holds the machine-readable Certification Package Overview for **Illumio Government Cloud (IGC)**, together with a human-readable copy. It is the file that the FedRAMP Marketplace listing points to.

## Package

| Item | Value |
|---|---|
| Provider | Illumio, Inc. |
| Service | Illumio Government Cloud (IGC) |
| FedRAMP package ID | FR2230244107 |
| Certification | Rev5, Agency path, Class C |
| Independent assessor | Schellman Compliance, LLC |
| Service model | SaaS, Government Community Cloud |

## Files

| File | Purpose |
|---|---|
| [`illumio-government-cloud.json`](illumio-government-cloud.json) | The Certification Package Overview, in the machine-readable format FedRAMP defines. This is the authoritative file. |
| [`illumio-government-cloud.md`](illumio-government-cloud.md) | The same content for people to read. |
| [`SECURITY.md`](SECURITY.md) | How to report a security vulnerability. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How the files are maintained. |

If the two overview files ever differ, the JSON file is correct.

## Validation

The JSON file is written to the FedRAMP Certification Package Overview schema (`fedramp-certification-package-overview-schema-2026-06-24`, JSON Schema Draft 2020-12), published at <https://fedramp.gov/schemas/fedramp-certification-package-overview-schema-2026-06-24.json>. Any Draft 2020-12 validator can check it against that schema.

## Contacts

- Federal sales: federalsales@illumio.com
- Security, including vulnerability reports: security@illumio.com (see [`SECURITY.md`](SECURITY.md))
