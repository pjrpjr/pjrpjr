# Sovereign Verification & Compliance Infrastructure

Zero-dependency, pure-stdlib, offline-verifiable **Ed25519 Bilateral Co-Sign & RFC 3161 TSA** engineering toolkits covering **15 high-stakes 2026–2028 regulatory cliffs, FinOps renewal leverage, and hardware escrow verification** + a **12-tool zero-dependency MCP Server (`v0.3.0`)**.

> **Live Flagship Hub & Certificate Verifier:** [pjrpjr.github.io](https://pjrpjr.github.io/) · **HuggingFace Mirror:** [1111dw/sovereign-verification-hub](https://huggingface.co/spaces/1111dw/sovereign-verification-hub)  
> **Homebrew Tap (16 Formulae):** `brew tap pjrpjr/sovereign` · **MCP Server:** `uvx --from git+https://github.com/pjrpjr/sovereign-verify-mcp sovereign-verify-mcp`  
> **Empirical 2026 Dataset:** [359-Domain U.S. 28 CFR Part 202 Supply-Chain Whitepaper (`v0.3.0`)](https://pjrpjr.github.io/part202-audit-lite/report-2026.html)

---

## Live Interactive Public Toolkits (MIT Repos · 0 `pip` Deps · HTTP 200)

| # | Toolkit | Live Browser Demo | Statutory / Commercial Cliff | B2B Intake |
|---:|---|---|---|---|
| 1 | **[`dd2vm`](https://github.com/pjrpjr/dd2vm)** | [Playground](https://pjrpjr.github.io/dd2vm/) | Datadog → VictoriaMetrics AST compiler + `"is_reliable": false` shadow stack | [7-Day BYOC Pack](https://github.com/pjrpjr/dd2vm/issues/new/choose) |
| 2 | **[`part202-audit-lite`](https://github.com/pjrpjr/part202-audit-lite)** | [359-Site Index](https://pjrpjr.github.io/part202-audit-lite/) | DOJ **28 CFR Part 202** `/ads.txt` & SSP `sellers.json` passive audit (`v0.3.0`) | [Kovel Briefing](https://github.com/pjrpjr/part202-audit-lite/issues/new/choose) |
| 3 | **[`gpu-carfax-lite`](https://github.com/pjrpjr/gpu-carfax-lite)** | [Escrow Grader](https://pjrpjr.github.io/gpu-carfax-lite/) | Secondary-market H100/A100 fail-closed lemon detector (HBM/ECC/$R_{th}$/NVLink) | [Pre-Escrow Lot](https://github.com/pjrpjr/gpu-carfax-lite/issues/new/choose) |
| 4 | **[`nsa-safe-harbor`](https://github.com/pjrpjr/nsa-safe-harbor)** | [0-BAA Scrubber](https://pjrpjr.github.io/nsa-safe-harbor/) | 237-line HIPAA `45 CFR §164.514(b)(2)` X12 835 de-identifier & `$15` IDR estimator | [Free 0-BAA Audit](https://github.com/pjrpjr/nsa-safe-harbor/issues/new/choose) |
| 5 | **[`feedlock-45z-lite`](https://github.com/pjrpjr/feedlock-45z-lite)** | [§45Z Demo](https://pjrpjr.github.io/feedlock-45z-lite/) | IRC **§45Z** North America feedstock mass conservation & DOE GREET `.xlsx` lock | [Form 7218 Pilot](https://github.com/pjrpjr/feedlock-45z-lite/issues/new/choose) |
| 6 | **[`machlog-1230-lite`](https://github.com/pjrpjr/machlog-1230-lite)** | [EU 1230 Demo](https://pjrpjr.github.io/machlog-1230-lite/) | **EU Machinery Reg 2023/1230** (Jan 20, 2027) FAT/SAT & CRA CycloneDX/OpenVEX | [Jan-2027 Pack](https://github.com/pjrpjr/machlog-1230-lite/issues/new/choose) |
| 7 | **[`bess-passport-lite`](https://github.com/pjrpjr/bess-passport-lite)** | [BESS DPP Demo](https://pjrpjr.github.io/bess-passport-lite/) | **EU 2023/1542** (Feb 18, 2027) external meter vs BMS anti-tamper & 70-field DPP | [BESS SAT Audit](https://github.com/pjrpjr/bess-passport-lite/issues/new/choose) |
| 8 | **[`humangate-admt-lite`](https://github.com/pjrpjr/humangate-admt-lite)** | [ADMT Demo](https://pjrpjr.github.io/humangate-admt-lite/) | **CA CPPA ADMT** (Jan 1, 2027) & EU AI Act Annex III zero-PII synthetic canary | [Kovel ADMT Audit](https://github.com/pjrpjr/humangate-admt-lite/issues/new/choose) |
| 9 | **[`macr-gate-48e-lite`](https://github.com/pjrpjr/macr-gate-48e-lite)** | [MACR Demo](https://pjrpjr.github.io/macr-gate-48e-lite/) | **OBBBA & IRS Notice 2026-15** §48E/§45Y/§45X PFE MACR (Jan 1, 2027 +5% cliff) | [MACR Safe Harbor](https://github.com/pjrpjr/macr-gate-48e-lite/issues/new/choose) |
| 10 | **[`gridbond-proof-lite`](https://github.com/pjrpjr/gridbond-proof-lite)** | [GridBond Demo](https://pjrpjr.github.io/gridbond-proof-lite/) | **ERCOT SB 6** (`$50k/MW`, Apr 9, 2027) & FERC 2023-A bond/LC & GeoJSON verifier | [Underwriting Pack](https://github.com/pjrpjr/gridbond-proof-lite/issues/new/choose) |
| 11 | **[`ppwr-seal-2027-lite`](https://github.com/pjrpjr/ppwr-seal-2027-lite)** | [PPWR Demo](https://pjrpjr.github.io/ppwr-seal-2027-lite/) | **EU PPWR 2025/40** (Feb 12, 2027 fines) PFAS, formulation-drift & Art.39 DoC | [ISO 17025 Lab Kit](https://github.com/pjrpjr/ppwr-seal-2027-lite/issues/new/choose) |
| 12 | **[`sovereign-verify-mcp`](https://github.com/pjrpjr/sovereign-verify-mcp)** | [MCP Docs](https://pjrpjr.github.io/sovereign-verify-mcp/) | Zero-dependency 12-tool stdio MCP Server (`v0.3.0`) for Claude Desktop, Cursor & Windsurf | [Enterprise MCP](https://github.com/pjrpjr/sovereign-verify-mcp/issues/new/choose) |
| 13 | **[`smeltgate-232-lite`](https://github.com/pjrpjr/smeltgate-232-lite)** | [Live Oracle](https://store-v2.206.189.67.53.sslip.io) | Section 232 live USITC HTS (`9903.85.68`) & 19 U.S.C. 1484/1592 audit packet | [Section 232 Intake](https://github.com/pjrpjr/smeltgate-232-lite/issues/new?template=customs-audit-inquiry.yml) |
| 14 | **[`ainaive-cloud-offload-lite`](https://github.com/pjrpjr/ainaive-cloud-offload-lite)** | [x402 Oracles](https://store-v2.206.189.67.53.sslip.io) | Zero-dep SSRF-hardened Zero-RAM web-to-Markdown fetcher, air-gapped Daytona sandbox exec & multi-cloud router | [x402 Quickstart](https://github.com/pjrpjr/causal-bazaar/releases/tag/v2.2.0) |
| 15 | **[`iron-atoms`](https://github.com/pjrpjr/iron-atoms)** | [WASM Playground](https://pjrpjr.github.io/iron-atoms/) | 7 OMEGA-100x zero-dep math micro-kernels, 46 KB `no_std` Rust/WASM runtime & PyPI/npm SDKs (`v1.0.0`) | [WASM / x402](https://github.com/pjrpjr/iron-atoms/releases/tag/v1.0.0) |
| 16 | **[`fast-ipaddress-cext`](https://github.com/pjrpjr/fast-ipaddress-cext)** | [Bazaar Card](https://store-v2.206.189.67.53.sslip.io/card/fast_ipaddress_cext_dualstack_v1_3_2) | Zero-copy C99 CPython C-API dual-stack IPv4/IPv6 drop-in & DIR-16/Waldvogel LPM (`v1.3.2`, 8 wheels) | [Release v1.3.2](https://github.com/pjrpjr/fast-ipaddress-cext/releases/tag/v1.3.2) |
| 17 | **[`vcg-outcome-escrow`](https://github.com/pjrpjr/vcg-outcome-escrow)** | [Bazaar Card](https://store-v2.206.189.67.53.sslip.io/card/vcg_outcome_escrow_v1_0_0) | Zero-dep exact-rational Generalized VCG clearing, DSIC auditor & conservation escrow (`v1.0.0`) | [Release v1.0.0](https://github.com/pjrpjr/vcg-outcome-escrow/releases/tag/v1.0.0) |
| 18 | **[`fastmesh-verify`](https://github.com/pjrpjr/fastmesh-verify)** | [1-min Live Check](https://product.fastmesh.dev/) | Zero-dep CLI verifying AI API capacity before you rely on it: alive/dead verdict, measured latency & reachable-model list per credential, timestamped JSON + exit codes for pipeline gating | [Capacity Check](https://github.com/pjrpjr/fastmesh-verify/issues/new) |


---

## Live Autonomous Agent APIs (`Causal Bazaar` · 14/14 Live Base Mainnet `x402` Oracles)

Pay-per-call remote Streamable HTTP MCP marketplace (`<4.5 KB`, 5 meta-tools) with Base Mainnet USDC (`eip155:8453`) `x402` rails ([`https://store-v2.206.189.67.53.sslip.io/x402/info`](https://store-v2.206.189.67.53.sslip.io/x402/info)) · **Official MCP Registry**: [`io.github.pjrpjr/causal-bazaar`](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.pjrpjr%2Fcausal-bazaar/versions/2.0.0) · **Glama Connector**: [`io.github.pjrpjr/causal-bazaar`](https://glama.ai/mcp/connectors/io.github.pjrpjr/causal-bazaar) · **MIT Source & Zero-Dep Python/TS x402 Buyer SDKs**: [`pjrpjr/causal-bazaar`](https://github.com/pjrpjr/causal-bazaar) ([`v2.2.0`](https://github.com/pjrpjr/causal-bazaar/releases/tag/v2.2.0)):

- `part202_us_forensic_oracle_live` (`$0.05` / call) — US-direct 28 CFR Part 202 `/ads.txt`, `sellers.json`, cookie-sync & FreeTSA RFC 3161 forensic oracle.
- `smeltgate_232_usitc_oracle_live` (`$0.03` / call) — Section 232 live USITC Reststop HTS & Reasonable Care audit oracle.
- `evm_proxy_sourcify_oracle_live` (`$0.03` / call) — Ethereum/Arbitrum/Base/Optimism EIP-1967 & ZeppelinOS proxy slot decoder, bytecode SHA-256, Sourcify & FreeTSA RFC 3161 oracle.
- `us_tls_dnssec_dmarc_witness_live` (`$0.02` / call) — US-direct live TCP/443 leaf cert SHA-256, Cloudflare DoH DNSSEC (`AD`), CAA/MX/SPF/DMARC & FreeTSA RFC 3161 witness.
- `us_zero_ram_web_markdown_fetch_live` (`$0.02` / call) — SSRF-hardened US-direct zero-RAM web-to-Markdown fetcher & FreeTSA RFC 3161 witness ([`ainaive-cloud-offload-lite`](https://github.com/pjrpjr/ainaive-cloud-offload-lite)).
- `us_airgapped_cloud_sandbox_exec_live` (`$0.05` / call) — Air-gapped US Daytona `networkBlockAll=true` ephemeral sandbox exec + FreeTSA RFC 3161 witness ([`ainaive-cloud-offload-lite`](https://github.com/pjrpjr/ainaive-cloud-offload-lite)).
- `evm_patch_drift_oracle_live` (`$0.05` / call) — 8-chain 4-standard EVM proxy/beacon/patch-drift verifier with Sourcify v2 metadata, Keccak-256 read-only probes, 9 curated L1/L2 DeFi protocol presets + FreeTSA RFC 3161 seal.

---

## Engineering Invariants
- **Zero External Dependencies**: Pure Python 3.10+ stdlib + native OpenSSL `Ed25519` & `ts` (RFC 3161).
- **Bilateral Anti-GIGO Architecture**: Hardware/meter/CBP/LIMS external anchors + dual-key independent counterparty co-signing (`require_distinct_keys=True`) + fail-closed exit codes (`2`) on statutory breaches.
- **Commercial Hygiene**: Fixed engineering fees (0% Datadog savings share, 0% contingency brokering, statutory NY/CA/FL/IL/NJ/MI fixed-tier RCM licensing, Kovel attorney-client privilege structure).

<!-- GEN7-X402-BEGIN -->
### Gen-7 & Gen-8 Supramolecular Proof Graph, EU AI Act / DORA / CBAM / CRA & 7 Live x402 Paid APIs

- **AI / MCP Auto-Discovery**: [`llms.txt`](https://pjrpjr.github.io/llms.txt) · [`llms-full.txt`](https://pjrpjr.github.io/llms-full.txt) · [`.well-known/mcp.json`](https://pjrpjr.github.io/.well-known/mcp.json) · [`server.json`](https://pjrpjr.github.io/server.json) · [HuggingFace Interactive Mirror](https://huggingface.co/spaces/1111dw/sovereign-verification-hub)
- **12-Tool Zero-Dep MCP Server (`v0.3.0`)**: [`sovereign-verify-mcp`](https://github.com/pjrpjr/sovereign-verify-mcp) (`uvx --from git+https://github.com/pjrpjr/sovereign-verify-mcp sovereign-verify-mcp`)
- **Gen-7 & Gen-8 EU Statutory Hard Cliffs (MIT, 0 external pip deps)**:
  - [`aia-annex4-lite`](https://github.com/pjrpjr/aia-annex4-lite) ([Live Verifier](https://pjrpjr.github.io/aia-annex4-lite/)) — EU AI Act `(EU) 2024/1689` Art. 5 gate (€35M/7%), 9/9 Annex IV Merkle & Art. 12 SHA-256 log chain dual-key sealer
  - [`dora-roi-seal-lite`](https://github.com/pjrpjr/dora-roi-seal-lite) ([Live Verifier](https://pjrpjr.github.io/dora-roi-seal-lite/)) — EU DORA `(EU) 2022/2554` & ITS `(EU) 2024/2956` RoI (exact ISO 17442 Mod-97 LEI & Art. 30 CIF) dual-key sealer
  - [`cbam-seal-2027-lite`](https://github.com/pjrpjr/cbam-seal-2027-lite) ([Live Verifier](https://pjrpjr.github.io/cbam-seal-2027-lite/)) — EU CBAM `(EU) 2023/956` + Omnibus `(EU) 2025/2083` Sept 30 2027 surrender, 50t de minimis & €100/tCO2e Art. 26 sealer
  - [`cra-seal-2027-lite`](https://github.com/pjrpjr/cra-seal-2027-lite) ([Live Verifier](https://pjrpjr.github.io/cra-seal-2027-lite/)) — EU Cyber Resilience Act `(EU) 2024/2847` CycloneDX/SPDX SBOM Merkle, live Art. 14 24h/72h/14d SLA & Annex V DoC sealer (€15M / 2.5%)
- **Homebrew Tap (`16` Formulae)**: `brew tap pjrpjr/sovereign` ([`homebrew-sovereign`](https://github.com/pjrpjr/homebrew-sovereign))
- **7 Live Base Mainnet `x402` USDC Autonomous Agent Hands** ([x402 Discovery](https://store-v2.206.189.67.53.sslip.io/x402/info)): `sovereign_dd2vm_live_compiler` ($0.025) · `sovereign_nsa_idr_live_packer` ($0.050) · `sovereign_48e_macr_live_auditor` ($0.075) · `sovereign_ppwr_pfas_live_sealer` ($0.050) · `sovereign_eu_ai_act_annex4_sealer` ($0.075) · `sovereign_eu_dora_roi_sealer` ($0.075) · `sovereign_supramolecular_chain_sealer` ($0.100)
<!-- GEN7-X402-END -->
