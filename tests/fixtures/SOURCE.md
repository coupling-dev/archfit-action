# Fixture provenance

These files are the unchanged results emitted by the archfit `v0.10.0` image, source
commit `38f789a5a801571d7c2bf8b32a141e8c18033f7d`, published by
[release run 46378465408](https://github.com/coupling-dev/archfit/actions/runs/46378465408).
The image is `ghcr.io/coupling-dev/archfit:v0.10.0`, pinned in `scripts/lib.sh` by its
per-platform digests:

- `linux/amd64` `sha256:77bb7ce757bacfdf1f1ce1e8ebc08e4d19717f444c8ff0ab8d682bed782152fb`
- `linux/arm64` `sha256:1cad0340b85d52a5b7e6d28df1731905e753f79e16f59e4206dff5060efd82a1`

They were captured from the `linux/arm64` image with
`RUNNER_ARCH=ARM64 ARCHFIT_FIXTURES_OUT=<dir> bash tests/engine-smoke.sh`, which builds
the scratch repositories and writes these five scenarios. Each result names engine
`0.10.0`. The `Pinned engine image` CI jobs run the same scenarios on both platforms and
upload what they capture as `engine-fixtures-amd64` and `engine-fixtures-arm64`.

| File | SHA-256 |
| --- | --- |
| `result/eol-differs.json` | `69ccd4d547af7e7696506dac866fa2c9c28d860249a20c6314ef01e8943517cc` |
| `result/fail.json` | `3a566e191900292b5e21fc317f936e35ff3c656f68d30b9b04fc16f805a7e2ff` |
| `result/pass.json` | `841ad94258a1ccba7b1957dfef005f98b0e91f5550a5e92a621d6ab9c51f3adb` |
| `result/policy-differs.json` | `3eeb348c0e3994fbc78f24a593da7a72142f0724b7049104422f1eeca459b2c0` |
| `result/push-at-tip.json` | `87fdfa4d27c4f423f986b2818042e2ac4d3b1af53e599bc14843a2bdfda93b2c` |
