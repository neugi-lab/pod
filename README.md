<p align="center"><img src="crates/pod/assets/logo.png" width="560" alt="NeuGI PoD Proof of Done"></p>

# Proof of Done by NeuGI

Signed SHA-256 manifests anyone can re-verify. Done is a proof, not a claim.

Part of the [NeuGI MotherShip Rust ecosystem](https://github.com/neugi-lab/ship-ecosystem).
Works alone, integrates totally and optionally:
[contract](https://github.com/neugi-lab/ship-ecosystem/blob/main/docs/MOTHERSHIP.md).

```bash
cargo build --release
./target/release/pod keygen
```

Measured 30 Dec 2026: 2.4 MB peak RSS, Ed25519 via ring, tamper and extra-file detection in tests. Full record:
[MEASURED.json](MEASURED.json).
