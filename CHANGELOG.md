# Changelog

## 0.2.0 — 2026-12-16

- Migrate to the RustCrypto digest-0.11 generation: `rsa 0.10` (with the
  `pkcs1v15` feature), `der 0.8`, `sha2 0.11` and dev-dependency `spki 0.8`.
  This removes RUSTSEC-2023-0071 (`rsa` < 0.10) from consumer graphs: the
  lockfile now resolves a single `rsa` version.
- Raise the direct `crypto-bigint` floor to 0.7.11, required by `rsa 0.10`,
  keeping the RUSTSEC-2026-0387 floor.
- No change to the public verification API, supported algorithms or accepted
  key sizes: RSA moduli stay bounded to 2048–8192 bits via
  `PublicKey::new_with_size_limits`, and PSS salt length stays equal to the
  digest length.

## 0.1.1 — 2026-10-28

- Update ECDSA, P-256 and P-384 dependencies to remove the crypto-bigint versions affected by RUSTSEC-2026-0387. Require crypto-bigint 0.7.10 or later within the 0.7 series, including for consumers with existing lockfiles.
- Preserve the public verification API, supported algorithms and Rust 1.88 minimum.
