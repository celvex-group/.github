<div align="center">
  <img src="https://celvexgroup.com/shield.png" alt="CELVEX Group" width="88" />

  # CELVEX Group

  **Verifiable security.** We find real exposures and prove them with cryptographically signed, independently-verifiable evidence, so you never have to take our word for it.

  [celvexgroup.com](https://celvexgroup.com) &middot; [Free exposure check](https://celvexgroup.com/scan) &middot; security@celvexgroup.com
</div>

---

### What we do

Independent security research and assessment, with one principle: **proof, not claims.** Every finding we ship is a **Proof Capsule** you can verify yourself.

- **Find.** External, non-intrusive assessment of your internet-facing estate, the way an attacker first sees it. No logins, no active exploitation.
- **Prove.** Each finding is a cryptographically signed Proof Capsule: the finding, the exact steps to reproduce it, and the evidence, signed with our published Ed25519 key.
- **Fix.** Plain-English remediation, prioritized by what actually matters.
- **Verify.** Run our single-file verifier and confirm the proof on your own machine. A green PASS means it is signed by our published key and unchanged since we minted it.

### Verify it yourself, no trust required

The verifier is one Python file with one dependency:

```sh
pip install cryptography
python3 celvex_capsule_verify.py ./<capsule> --trust-root-url
```

Pin every signature to our published trust root:

> https://celvexgroup.com/.well-known/proof-capsule-keys.json
> `sha256: cdcc82b24e77b43320a77ceb6912765cc4cb615fbb813b15d382a7852227a4c4`

Change one byte and verification fails closed. The proof holds on your machine, independent of us.

### Security research and disclosure

We author and responsibly disclose vulnerabilities in widely-used open source software under coordinated disclosure. Each discovery is bound to a signed first-discovery claim chained to the same published trust root, so our priority and our timing are independently verifiable.

### Get in touch

- Free exposure check: https://celvexgroup.com/scan
- Talk to a researcher, security, or disclosure: security@celvexgroup.com

<div align="center"><sub>Verifiable security. Built with care in North America.</sub></div>
