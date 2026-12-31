<p align="center"><img src="crates/pod/assets/logo.png" width="560" alt="NeuGI PoD Proof of Done"></p>

<p align="center"><b>2.4 MB peak memory. Done is a proof, not a claim.</b></p>

<p align="center">Part of the NeuGI ship ecosystem. <a href="https://neugi.com">neugi.com</a></p>

# NeuGI PoD

Proof of Done. Signed SHA-256 manifests anyone can re-verify.
Done is a proof, not a claim.

Part of the [NeuGI MotherShip Rust ecosystem](https://github.com/neugi-lab/ship-ecosystem).
Works alone, integrates totally and optionally:
[contract](https://github.com/neugi-lab/ship-ecosystem/blob/main/docs/MOTHERSHIP.md).

```bash
cargo build --release
./target/release/pod keygen
```

Measured 30 Dec 2026: 2.4 MB peak RSS, Ed25519 via ring, tamper and extra-file detection in tests. Full record:
[MEASURED.json](MEASURED.json).

Part of the NeuGI ship ecosystem: private, local-first Indonesian AI
that runs on the hardware people already own. Data stays in the
building.

Built by NeuGI, Jakarta, since July 2025. Founder/CEO: Rangga Prayoga
Hermawan, rangga@neugi.com. More at [neugi.com](https://neugi.com).
Identity: navy `#070d1f`, orange `#ff7a1a`, bone `#f5f0e6`.
