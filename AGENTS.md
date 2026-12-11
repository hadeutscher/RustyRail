# Repository instructions

For dependency upgrades, use upstream version tags such as `rust:1.100.1-trixie` for Docker base images. Avoid adding image digests or Cargo Git `rev` hashes unless a specific dependency requires one. Preserve checksums and resolved Git commits in `Cargo.lock`, and keep the build digests used by CI to assemble multi-platform images.

The pre-commit formatter uses `cargo +nightly fmt`. Keep it on the rolling nightly channel when updating dependencies or hooks.
