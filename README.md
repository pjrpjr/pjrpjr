# Sovereign Verification & Compliance Infrastructure

Zero-dependency, pure-stdlib, offline-verifiable **Ed25519 & Bilateral Dual-Key RFC 3161 TSA** cryptographic engineering toolkits for high-stakes **2026–2027 regulatory cliffs, FinOps renewal leverage, and hardware/energy escrow verification**.

> **Live Flagship Hub & Zero-CDN Certificate Verifier:** [`pjrpjr.github.io`](https://pjrpjr.github.io/)  
> **Flagship 173-Domain DOJ 28 CFR Part 202 Empirical Report:** [`report-2026.html`](https://pjrpjr.github.io/part202-audit-lite/report-2026.html)  
> **Homebrew Tap:** `brew tap pjrpjr/sovereign` ([`pjrpjr/homebrew-sovereign`](https://github.com/pjrpjr/homebrew-sovereign))  
> **All 8 CLI toolkits are MIT-licensed · 0 `pip` dependencies · Python 3.10+ stdlib · 100% offline verifiable.**

---

## Live Interactive Public Toolkits (8 / 8)

| Toolkit | Live Browser Demo | Problem Solved | Enterprise / Counsel Intake |
|---|---|---|---|
| **[`dd2vm`](https://github.com/pjrpjr/dd2vm)** (`v0.1.0`) | [Interactive Playground](https://pjrpjr.github.io/dd2vm/) | Compile Datadog Monitors to VictoriaMetrics `MetricsQL` + 1-line non-blocking shadow stack (`"is_reliable": false`) | [7-Day Fixed-Fee BYOC Pack](https://github.com/pjrpjr/dd2vm/issues/new?template=7-day-readiness-pack.yml) |
| **[`part202-audit-lite`](https://github.com/pjrpjr/part202-audit-lite)** (`v0.2.0`) | [Auditor](https://pjrpjr.github.io/part202-audit-lite/) · [173-Domain Report](https://pjrpjr.github.io/part202-audit-lite/report-2026.html) | Passive DOJ **28 CFR Part 202** `/ads.txt` & SSP `sellers.json` audit across 173 U.S. domains (173/173 Ed25519 certs) | [Privileged Kovel Briefing](https://github.com/pjrpjr/part202-audit-lite/issues/new?template=kovel-privileged-briefing.yml) |
| **[`gpu-carfax-lite`](https://github.com/pjrpjr/gpu-carfax-lite)** (`v0.1.0`) | [H100/A100 Escrow Grader](https://pjrpjr.github.io/gpu-carfax-lite/) | Fail-closed secondary-market GPU lemon detector (HBM remapped rows, ECC, thermal $R_{th}$, NVLink, PCIe) | [Pre-Escrow Lot Certification](https://github.com/pjrpjr/gpu-carfax-lite/issues/new?template=pre-escrow-gpu-lot.yml) |
| **[`nsa-safe-harbor`](https://github.com/pjrpjr/nsa-safe-harbor)** (`v0.1.0`) | [0-BAA 835 Scrubber](https://pjrpjr.github.io/nsa-safe-harbor/) | Auditable HIPAA `45 CFR §164.514(b)(2)` X12 835/837P de-identifier & post-June-2026 `$15` NSA-IDR estimator | [Free 0-BAA 835 Audit](https://github.com/pjrpjr/nsa-safe-harbor/issues/new?template=free-0-baa-835-audit.yml) |
| **[`feedlock-45z-lite`](https://github.com/pjrpjr/feedlock-45z-lite)** (`v0.1.0`) | [§45Z Mass-Balance Demo](https://pjrpjr.github.io/feedlock-45z-lite/) | IRC **§45Z** North America feedstock mass conservation, official DOE `45ZCF-GREET` `.xlsx` lock & CPA dual-key co-sign | [Form 7218 / TCI Pilot](https://github.com/pjrpjr/feedlock-45z-lite/issues/new/choose) |
| **[`machlog-1230-lite`](https://github.com/pjrpjr/machlog-1230-lite)** (`v0.1.0`) | [EU 2023/1230 + CRA Demo](https://pjrpjr.github.io/machlog-1230-lite/) | **EU Machinery Reg (EU) 2023/1230** (`2027-01-20`) FAT/SAT baseline freeze, Art.18 co-sign & CycloneDX/OpenVEX CRA gate | [Jan-2027 Readiness Pack](https://github.com/pjrpjr/machlog-1230-lite/issues/new/choose) |
| **[`bess-passport-lite`](https://github.com/pjrpjr/bess-passport-lite)** (`v0.1.0`) | [BESS SAT & 70-Field DPP](https://pjrpjr.github.io/bess-passport-lite/) | **EU 2023/1542 Art. 77** (`2027-02-18`) air-gapped external revenue-meter vs BMS anti-tamper gate & 70-field JSON-LD DPP | [Dual-Key SAT Escrow & IE Pilot](https://github.com/pjrpjr/bess-passport-lite/issues/new?template=b2b_enterprise_inquiry.yml) |
| **[`humangate-admt-lite`](https://github.com/pjrpjr/humangate-admt-lite)** (`v0.1.0`) | [ADMT HITL Canary Verifier](https://pjrpjr.github.io/humangate-admt-lite/) | **CA CPPA ADMT** (`2027-01-01`) & **EU AI Act Annex III** synthetic canary + meaningful human review gate (Kovel pass-only) | [Kovel ADMT Sandbox Pilot](https://github.com/pjrpjr/humangate-admt-lite/issues/new?template=b2b_kovel_audit_inquiry.yml) |

---

## Quick Install (`Homebrew` & `uvx`)

```bash
brew tap pjrpjr/sovereign
brew install pjrpjr/sovereign/dd2vm pjrpjr/sovereign/part202-audit-lite \
  pjrpjr/sovereign/gpu-carfax-lite pjrpjr/sovereign/nsa-safe-harbor \
  pjrpjr/sovereign/feedlock-45z-lite pjrpjr/sovereign/machlog-1230-lite \
  pjrpjr/sovereign/bess-passport-lite pjrpjr/sovereign/humangate-admt-lite
```

Or run any toolkit ephemerally with zero install via `uvx`:

```bash
uvx --from git+https://github.com/pjrpjr/part202-audit-lite part202-audit-lite --help
uvx --from git+https://github.com/pjrpjr/bess-passport-lite bess-passport-lite --help
uvx --from git+https://github.com/pjrpjr/humangate-admt-lite humangate-admt-lite --help
```

---

## Core Engineering Invariants
- **Zero External Dependencies**: Auditable pure Python 3.10+ stdlib + native OpenSSL `Ed25519` / `ts` (RFC 3161 TSA) + zero-CDN static Pure-JS verifiers on [`pjrpjr.github.io`](https://pjrpjr.github.io/).
- **Fail-Closed & Non-Blocking**: Hardware/BMS/ADMT/feedstock gates fail closed with exit code `2`, unmapped Datadog ML rules quarantine explicitly (`[RED FLAG]`), shadow shipping enforces `"is_reliable": false`, and Part 202 / HumanGate outputs enforce automated non-accusatory wording guardrails.
- **Commercial & Privilege Alignment**: Fixed engineering fees (0% Datadog savings share — MSA confidentiality safe; statutory fixed-tier software mode for NY/CA/FL/IL/NJ/MI RCMs; attorney-client Kovel pass-only privilege architecture for Part 202 and CA CPPA ADMT).
