### Security Policy & Institutional Access Protocol (SECURITY.en.md)

[*譌･譛ｬ隱樒沿 (SECURITY.ja.md)*](./SECURITY.ja.md)

**Document ID:** DLPS-SEC-01  
**Scope:** Public Specification & Foundry Core Boundary Governance  
**License:** MIT License  
**Engineering Note:** AI-Assisted Structural Engineering

---

#### 1. Public / Foundry Core Architectural Security Boundary

To neutralize dependency-graph reconstruction attacks, diamond-DAG royalty inflation, and temporal timing correlation without compromising open protocol interoperability, the **Data Lineage & Provenance Spec (DLPS-SPEC-01)** enforces a strict separation between **Public (Public Protocol Specification)** and **Foundry Core (Calibration)**:

| Disclosure Layer | Visibility & License | Scope & Controlled Components |
| :--- | :--- | :--- |
| **Public: Public Protocol Specification** | Public (MIT License) | Merkle-DAG node/edge JSON Schemas (`LineageNode`, `RoyaltySplitReceipt`), weakest-link invariants (Assurance<sub>eff</sub>), logarithmic purity clamp (`Patch-DL-01`), normalized edge-mass conservation (`Patch-DL-02`), Satori ZKP public I/O relations (<i>R</i><sub>Lineage</sub>), asynchronous assurance-level promotion transitions, cryptographic shredding procedures (`Patch-DL-03`), and C2PA/W3C VC bridge specifications. |
| **Foundry Core: Calibration** | Restricted / Proprietary | Domain-specific DAG attenuation curves (&delta;<sub>dag</sub>), temporal chaffing epoch window schedules, dummy-proof probability distributions, verifier collusion canary-trap sampling rates, adversarial causal-delta embedding margins, and root anchor signing infrastructure. |

##### Expected vs. Out-of-Scope Vulnerability Reports

* **In-Scope (Actionable Reports):** Cryptographic collision or preimage bypasses in Merkle-DAG parent binding, zero-knowledge soundness flaws in $\mathcal{R}_{\text{Lineage}}$, edge-mass normalization bypasses allowing diamond-DAG royalty inflation, lazy-evaluation assurance-level resolution leaks, or JSON Schema parser vulnerabilities.
* **Out-of-Scope (By Design):**
  * Theoretical gaming scenarios evaluated solely against static Public reference baseline constants ($\gamma_{\text{depth}} = 0.01$, $\delta_{\text{dag}} = 0.30$, $\theta_{\text{causal}} = 0.15$) without Foundry Core dynamic calibration.
  * Requests seeking disclosure of Foundry Core proprietary constants, temporal chaffing schedules, or internal upstream oracle mappings.
  * Unregistered bilateral contracts executed off-DAG without cryptographic handover commitments.

---

#### 2. Vulnerability Disclosure & Reporting Procedure

Please **do not** open public GitHub issues or pull requests for exploitable cryptographic, consensus, or privacy vulnerabilities.

1. **Encrypted Transmission:** Encrypt vulnerability reports, proof-of-concept exploits, or formal circuit counterexamples using the Security Response PGP key below.
2. **Response SLA:** Receipt is acknowledged within **48 hours**, followed by an initial cryptographic triage assessment within **5 business days**.
3. **Coordinated Disclosure:** Security patches and specification errata are coordinated privately prior to public advisory publication.

##### Cryptographic Contact & PGP Public Key

* **Security & Institutional Desk:** `KhasziaAja@proton.me`
* **PGP Key Fingerprint:** `DA07 BEED A199 9007 EACB  A185 8841 4523 4142 CE3C`

```text
-----BEGIN PGP PUBLIC KEY BLOCK-----

xjMEawLERhYJKwYBBAHaRw8BAQdAQyBAhWSx+9U/2joh4uwJNuaXgc3G96FX
SLRorFqXyf7NK0toYXN6aWFBamFAcHJvdG9uLm1lIDxLaGFzemlhQWphQHBy
b3Rvbi5tZT7CwBAEExYKAIIFgmsCxEYDCwkHCRCIQUUjQULOPEUUAAAAAAAc
ACBzYWx0QG5vdGF0aW9ucy5vcGVucGdwanMub3Jnc+PMJPqPNAC2L+0NehP2
Xp76A1KxtbxriuRGYc9A7A4DFQoIAxYAAgIZAQKbAwIeARYhBNoHvu2hmZAH
6suhhYhBRSNBQs48AAC8AwEAjzXxD80M7SWvBQ80OVVnm4kg0JyfFZdwxJpu
azAaDoYBANIfgw2ZouFzaCgxn+WDM6BX8/O6Ev3G12m/zgleI04GzjgEawLE
RhIKKwYBBAGXVQEFAQEHQLXF0rfqlBxAjjBXvY1X7nc4Yrk3LjP8mPqATYmj
tE9IAwEKCcK+BBgWCgBwBYJrAsRGCRCIQUUjQULOPEUUAAAAAAAcACBzYWx0
QG5vdGF0aW9ucy5vcGVucGdwanMub3Jn50yg5mwf5XH3Q4muUAUBnVh2kN7J
kP0Mx6rAvXjqD7cCmwwWIQTaB77toZmQB+rLoYWIQUUjQULOPAAAMecBAPQ3
Kc402vsGNeltpCs/3wUt75qunT52pnB8EXhZHBFqAQDrOPi2alh6mRvreAqQ
1YQzhgApxbzfuyQR3XrZFVRkAg==
=70sD
-----END PGP PUBLIC KEY BLOCK-----
```

---

#### 3. Institutional & Foundry Calibration Access

Enterprise R&D consortia, patent clearinghouses, academic repositories, and foundation-model data pipelines seeking production integration with **Foundry Core (Calibration)**窶琶ncluding domain-specific royalty attenuation curves, temporal chaffing relays, and institutional root-anchor signing窶芭ay initiate vetted onboarding:

* **Required Verification:** Submit institutional entity credentials (e.g., W3C Decentralized Identifier or corporate PKI certificate), target artifact domain (`PATENT_CLAIM`, `RND_EXPERIMENTAL_LOG`, `ACADEMIC_PREPRINT`), and expected daily node throughput encrypted under the PGP key above.
* **Audit & Compliance:** All Foundry Core institutional nodes undergo baseline cryptographic enclave attestation (TEE/HSM) and GDPR cryptographic-shredding readiness verification prior to key provisioning.
