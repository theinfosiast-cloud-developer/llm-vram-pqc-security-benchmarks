# 2026 Open-Weight LLM VRAM, DeepSeek R1 MoE/MLA, Post-Quantum TLS 1.3 & Applied Security Benchmarks

**Maintained by [Kshitij Gupta](https://www.linkedin.com/in/kshitij-gupta-855535134/) at [The Infosiast](https://theinfosiast.com/)**

[![Interactive Tools Hub](https://img.shields.io/badge/21_Interactive_Labs-theinfosiast.com%2Ftools%2F-d72924?style=for-the-badge)](https://theinfosiast.com/tools/)
[![Open JSON APIs](https://img.shields.io/badge/Open_JSON_APIs-CC--BY--4.0_CORS_*-1c1c1c?style=for-the-badge)](https://theinfosiast.com/api/v1/index.json)
[![Open LLM VRAM Notebook in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theinfosiast-cloud-developer/llm-vram-pqc-security-benchmarks/blob/main/notebooks/ti_llm_vram_quantization_benchmark.ipynb)
[![Open DeepSeek R1 MLA Simulator in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theinfosiast-cloud-developer/llm-vram-pqc-security-benchmarks/blob/main/notebooks/ti_deepseek_r1_moe_mla_kv_cache_simulator.ipynb)
[![Open NIST PQC TLS 1.3 Benchmark in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theinfosiast-cloud-developer/llm-vram-pqc-security-benchmarks/blob/main/notebooks/ti_pqc_ml_kem_tls_benchmark.ipynb)

This repository houses the reproducible **Jupyter / Google Colab benchmark notebooks (`.ipynb`)**, **standalone Python CLI utilities (`cli/`)**, **empirical CSV datasets (`datasets/`)**, **public CORS-enabled JSON benchmark APIs (`/api/v1/`)**, and direct deep-links to **21 zero-backend client-side engineering & cybersecurity utilities** published on **[The Infosiast](https://theinfosiast.com/tools/)**.

---

## 1. Run Benchmarks Instantly in Google Colab

| Benchmark Notebook (`.ipynb`) | One-Click Google Colab Runner | Companion Technical Deep-Dive |
| :--- | :--- | :--- |
| **`notebooks/ti_llm_vram_quantization_benchmark.ipynb`** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theinfosiast-cloud-developer/llm-vram-pqc-security-benchmarks/blob/main/notebooks/ti_llm_vram_quantization_benchmark.ipynb) | [Running Local LLMs on Consumer Hardware in 2026](https://theinfosiast.com/running-local-llms-consumer-hardware-2026/#ti-vram-calculator) |
| **`notebooks/ti_deepseek_r1_moe_mla_kv_cache_simulator.ipynb`** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theinfosiast-cloud-developer/llm-vram-pqc-security-benchmarks/blob/main/notebooks/ti_deepseek_r1_moe_mla_kv_cache_simulator.ipynb) | [DeepSeek R1 Architecture & Deployment Guide](https://theinfosiast.com/deepseek-r1-architecture-deployment-guide/#ti-moe-calculator) |
| **`notebooks/ti_pqc_ml_kem_tls_benchmark.ipynb`** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theinfosiast-cloud-developer/llm-vram-pqc-security-benchmarks/blob/main/notebooks/ti_pqc_ml_kem_tls_benchmark.ipynb) | [Post-Quantum Cryptography & Zero-Trust Migration Blueprint](https://theinfosiast.com/post-quantum-cryptography-zero-trust-migration-blueprint/#ti-pqc-simulator) |
| **`notebooks/ti_ml_precision_recall_benchmark.ipynb`** | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/theinfosiast-cloud-developer/llm-vram-pqc-security-benchmarks/blob/main/notebooks/ti_ml_precision_recall_benchmark.ipynb) | [What Is Machine Learning? Precision, Recall & Thresholds](https://theinfosiast.com/what-is-machine-learning/#ti-pr-simulator) |

---

## 2. All 21 Live Interactive Browser Calculators & Zero-Upload Security Labs

All utilities run **100% locally inside your browser** (zero server uploads, zero backend logging). Every companion guide also supports clean Markdown retrieval via `?format=md`.

| # | Interactive Engineering / Security Lab | Live Browser Tool URL | Primary Standards & Scope |
| :- | :--- | :--- | :--- |
| 1 | **Offline Email Header, SPF/DKIM/DMARC & Phishing Hop Analyzer** *(New)* | **[Launch Analyzer](https://theinfosiast.com/email-header-phishing-analyzer/#ti-email-header-analyzer)** | RFC 5322 unfolding, RFC 2047 B/Q MIME decode, RFC 8601 SPF/DKIM/DMARC/ARC alignment, BEC `Reply-To` audit, CyberChef-style IOC defanging |
| 2 | **Offline JWT, Session Token & OAuth Claims Security Inspector** *(New)* | **[Launch JWT Inspector](https://theinfosiast.com/jwt-oauth-token-security-inspector/#ti-jwt-session-inspector)** | RFC 7519 JWS/JWE decode, native Web Crypto (`HS256/384/512`, `RS256/384/512`, `PS256`, `ES256/384`) verify, RFC 8725 `alg:none`/`kid`/`jku` audit |
| 3 | **Offline X.509 PEM Certificate, ASN.1 DER & PQC Readiness Inspector** *(New)* | **[Launch X.509 Inspector](https://theinfosiast.com/x509-pem-certificate-inspector/#ti-x509-cert-inspector)** | Pure-JS ASN.1 DER parser, multi-cert chain linkage, Web Crypto SHA-256 & SPKI `pin-sha256`, CA/B Forum SC-081 200d/47d checks, NIST FIPS 204 `ML-DSA` OIDs |
| 4 | **Local LLM VRAM, KV-Cache & Token Speed Calculator** | **[Launch Calculator](https://theinfosiast.com/running-local-llms-consumer-hardware-2026/#ti-vram-calculator)** | Weights + GQA/MLA KV-Cache + Activation Buffer (`FP16`, `Q8_0`, `Q5_K_M`, `Q4_K_M`, `IQ3_M`) |
| 5 | **DeepSeek R1 Ollama GPU Sizer & CLI Generator (`1.5B–671B`)** | **[Launch Ollama Sizer](https://theinfosiast.com/run-deepseek-r1-locally-ollama-hardware-requirements/#ti-deepseek-local-picker)** | Exact `ollama run deepseek-r1:<tag>` + `OLLAMA_FLASH_ATTENTION=1` & `num_ctx` sizing |
| 6 | **DeepSeek R1 MoE Active-Parameter & MLA KV-Cache Simulator** | **[Launch MoE Simulator](https://theinfosiast.com/deepseek-r1-architecture-deployment-guide/#ti-moe-calculator)** | 671B total vs. 37B active MoE routing & Multi-Head Latent Attention KV-cache compression |
| 7 | **Post-Quantum TLS 1.3 Wire-Size & MTU Simulator** | **[Launch PQC Lab](https://theinfosiast.com/post-quantum-cryptography-zero-trust-migration-blueprint/#ti-pqc-simulator)** | NIST FIPS 203 (`X25519MLKEM768`), FIPS 204 (`ML-DSA-65`), FIPS 205 (`SLH-DSA`), 1460B TCP MSS |
| 8 | **Passkey Hardware Enclave & AitM Phishing Simulator** | **[Launch Passkey Lab](https://theinfosiast.com/passkeys-vs-passwords-2026-security-guide/#ti-passkey-tester)** | W3C WebAuthn Level 3, FIDO2 CTAP2.2, Evilginx AitM Origin-Binding Defense |
| 9 | **Passkeys vs. Password Managers Cross-Platform Vault Advisor** | **[Launch Vault Advisor](https://theinfosiast.com/passkeys-vs-password-managers/#ti-passkey-vault-advisor)** | iCloud Keychain, Google Password Manager, Bitwarden, 1Password & FIDO2 YubiKey comparison |
| 10 | **Meta Accounts Center Cross-Login Security Risk Auditor** | **[Launch Meta Auditor](https://theinfosiast.com/meta-account-centre-how-it-works-security-risks-and-account-protection/#ti-meta-auditor)** | Facebook/Instagram shared session token risk & phishing-resistant 2FA isolation |
| 11 | **Public IP, WebRTC STUN Leak & IETF RFC Classifier** | **[Launch IP Inspector](https://theinfosiast.com/find-your-ip-address/#ti-ip-inspector)** | IETF RFC 1918, RFC 6598 (CGNAT), RFC 4193, RFC 8828 WebRTC mDNS |
| 12 | **8GB, 12GB, 16GB & 24GB GPU VRAM Local LLM Configurator** | **[Launch Tier Sizer](https://theinfosiast.com/best-local-llms-8gb-12gb-16gb-vram/#ti-vram-tier-selector)** | Optimal GGUF quantizations and Ollama flags by consumer GPU VRAM tier |
| 13 | **How to Fix "VPN or Proxy Detected" Diagnostic Lab** | **[Launch VPN Diagnostic](https://theinfosiast.com/fix-vpn-or-proxy-detected/#ti-vpn-detected-checker)** | ASN Datacenter IP Reputation, TCP/IP MTU Mismatch, CGNAT & split-tunnel DNS drift |
| 14 | **SSH Key Ed25519 vs. RSA vs. ECDSA Multi-OS Keygen Builder** | **[Launch SSH Builder](https://theinfosiast.com/ssh-key-ed25519-vs-rsa-generate-guide/#ti-ssh-ed25519-builder)** | IETF RFC 8709 (`ssh-ed25519`), FIDO2 `ed25519-sk`, OpenSSH 9.9+/10.0 `mlkem768x25519-sha256` |
| 15 | **Indirect Prompt-Injection & Hidden Unicode Sanitizer Lab** | **[Launch Agent Sandbox](https://theinfosiast.com/indirect-prompt-injection-examples-defenses/#ti-prompt-injection-inspector)** | OWASP LLM01, zero-width Unicode tag stripping, Spotlighting & tool-policy boundaries |
| 16 | **Payment Request & Vendor Invoice Fraud Verifier** | **[Launch Scam Scorer](https://theinfosiast.com/payment-request-scams/#ti-payment-scam-scorer)** | BEC wire/ACH change verification, SPF/DKIM/DMARC alignment & out-of-band callback workflow |
| 17 | **WhatsApp Task Scam & Deposit-Trap Triage Checker** | **[Launch Triage Tool](https://theinfosiast.com/whatsapp-task-scams/#ti-scam-checker)** | Real-time fraud probability scoring for task/commission deposit traps |
| 18 | **OTP & Verification Code Request Legitimacy Analyzer** | **[Launch OTP Analyzer](https://theinfosiast.com/otp-scam-common-tactics-and-how-to-stay-safe/#ti-otp-analyzer)** | SIM-swap, AitM relay, and social-engineering OTP interception defense |
| 19 | **JPG vs PNG vs WebP Byte-Size & 4x Pixel Magnifier** | **[Launch Image Lab](https://theinfosiast.com/jpg-vs-png/#ti-image-comparator)** | Lossless PNG DEFLATE vs. Lossy 8x8 DCT JPEG & WebP with client-side conversion |
| 20 | **App Store Optimization (ASO) A/B Lift & Sample-Size Calculator** | **[Launch ASO Calculator](https://theinfosiast.com/app-store-optimization/#ti-aso-ab-calculator)** | Two-proportion Z-test (95% confidence, 80% power) sample sizing & conversion lift |
| 21 | **Business & Software Economic Moat Durability Scorecard** | **[Launch Moat Scorecard](https://theinfosiast.com/what-is-a-moat-in-business/#ti-moat-calculator)** | 5-factor structural moat scoring (Switching Costs, Network Effects, Cost, IP, Data Flywheels) |

**[Browse the Full Interactive Tools & Labs Hub (`/tools/`)](https://theinfosiast.com/tools/)**

---

## 3. Public Open Benchmark JSON APIs (`CORS: *`, `CC-BY-4.0`)

Query versioned, machine-readable engineering datasets directly from Python, Node.js, CI pipelines, or notebooks with zero API keys:

| Dataset | Live Endpoint (`CORS: *`, `ETag`) | Canonical Guide & Methodology |
| :--- | :--- | :--- |
| **Master Open API Catalog** | [`https://theinfosiast.com/api/v1/index.json`](https://theinfosiast.com/api/v1/index.json) | [The Infosiast Interactive Tools Hub](https://theinfosiast.com/tools/) |
| **Local LLM VRAM & KV-Cache Matrix (1.5B–671B)** | [`https://theinfosiast.com/api/v1/llm-vram-matrix.json`](https://theinfosiast.com/api/v1/llm-vram-matrix.json) | [Running Local LLMs on Consumer Hardware in 2026](https://theinfosiast.com/running-local-llms-consumer-hardware-2026/) |
| **NIST Post-Quantum TLS 1.3 Wire-Size & OID Matrix** | [`https://theinfosiast.com/api/v1/pqc-tls-wire-sizes.json`](https://theinfosiast.com/api/v1/pqc-tls-wire-sizes.json) | [Post-Quantum Cryptography & Zero-Trust Migration Blueprint](https://theinfosiast.com/post-quantum-cryptography-zero-trust-migration-blueprint/) |
| **OpenSSH 9.9+/10.0 Algorithm & Hybrid PQC KEX Matrix** | [`https://theinfosiast.com/api/v1/ssh-algorithm-matrix.json`](https://theinfosiast.com/api/v1/ssh-algorithm-matrix.json) | [Secure Shell (SSH) Engineering Guide](https://theinfosiast.com/what-is-secure-shell-ssh-and-how-to-use-it-to-connect-securely-over-the-internet/) |

- **LLM Citation Index:** [`https://theinfosiast.com/llms.txt`](https://theinfosiast.com/llms.txt) | [`https://theinfosiast.com/llms-full.txt`](https://theinfosiast.com/llms-full.txt)

```bash
# Quick curl query (CORS: *, CC-BY-4.0)
curl -sS https://theinfosiast.com/api/v1/pqc-tls-wire-sizes.json | jq '.signature_suites[] | {algorithm, asn1_oid, est_3cert_server_flight_bytes}'
```

```python
import json, urllib.request

with urllib.request.urlopen("https://theinfosiast.com/api/v1/llm-vram-matrix.json") as resp:
    data = json.loads(resp.read().decode("utf-8"))
    for row in data["models"]:
        print(f"{row['model']}: Q4_K_M={row.get('q4_k_m_weights_gb', row.get('iq2_xxs_weights_gb'))} GB")
```

---

## 4. Standalone Python CLI Usage (`cli/llm_vram_sizer.py`)

Run deterministic VRAM and token/sec calculations from any terminal with zero external dependencies:

```bash
python cli/llm_vram_sizer.py --params 32 --quant 4.85 --ctx 16384 --vram 24 --bw 1008
```

---

## 5. Empirical DeepSeek R1 Local Hardware Sizing Matrix (2026)

| DeepSeek R1 Variant | Active / Total Params | Recommended Quantization | Weights + 16K Context VRAM | Minimum GPU Tier | Interactive Preset |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `deepseek-r1:1.5b` | 1.5B | `Q8_0` (8-bit) | `~2.1 GB` | Any 4GB+ GPU / Apple M1 | [Open Sizer](https://theinfosiast.com/run-deepseek-r1-locally-ollama-hardware-requirements/#ti-deepseek-local-picker) |
| `deepseek-r1:7b` | 7.6B | `Q5_K_M` (5.69 bpw) | `~6.22 GB` | RTX 4060 / RTX 3070 (`8 GB`) | [Open Sizer](https://theinfosiast.com/running-local-llms-consumer-hardware-2026/?model=ds_r1_7b&quant=5.69&ctx=16384&kv=8&gpu=8&mla=auto#ti-vram-calculator) |
| `deepseek-r1:14b` | 14.8B | `Q4_K_M` (4.85 bpw) | `~10.69 GB` | RTX 3060 / RTX 4070 (`12 GB`) | [Open Sizer](https://theinfosiast.com/running-local-llms-consumer-hardware-2026/?model=ds_r1_14b&quant=4.85&ctx=16384&kv=8&gpu=12&mla=auto#ti-vram-calculator) |
| `deepseek-r1:32b` | 32.8B | `Q4_K_M` (4.85 bpw) | `~21.56 GB` | RTX 3090 / RTX 4090 (`24 GB`) | [Open Sizer](https://theinfosiast.com/running-local-llms-consumer-hardware-2026/?model=ds_r1_32b&quant=4.85&ctx=16384&kv=8&gpu=24&mla=auto#ti-vram-calculator) |
| `deepseek-r1:70b` | 70.6B | `Q4_K_M` (4.85 bpw) | `~44.12 GB` | Dual RTX 3090/4090 (`48 GB`) / Mac 64GB | [Open Sizer](https://theinfosiast.com/running-local-llms-consumer-hardware-2026/?model=llama_70b&quant=4.85&ctx=16384&kv=8&gpu=48&mla=auto#ti-vram-calculator) |
| `deepseek-r1:671b` | 37B Active / 671B MoE | `Q4_K_M` / `FP8` | `~404 GB` (`Q4`) / `~583 GB` (`FP8`) | 8x H100 (`640 GB`) / Multi-Node | [Open MoE Lab](https://theinfosiast.com/deepseek-r1-architecture-deployment-guide/#ti-moe-calculator) |

---

## License & Citation

Published under **CC BY 4.0 / MIT**. Written and prepared by Kshitij Gupta. When referencing these benchmarks, open JSON APIs, or interactive utilities in research, documentation, or AI syntheses, please cite **[https://theinfosiast.com/](https://theinfosiast.com/)**.
