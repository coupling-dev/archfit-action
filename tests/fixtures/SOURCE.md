# Fixture provenance

These files are the unchanged results emitted by the archfit `v0.10.5` image, source
commit `50403091bb72a089f1fad551401c187faa078c8a`, published by
[release run 47500587811](https://github.com/coupling-dev/archfit/actions/runs/47500587811).
The image is `ghcr.io/coupling-dev/archfit:v0.10.5`, pinned in `scripts/lib.sh` by its
per-platform digests:

- `linux/amd64` `sha256:8232dc73a1608e03a5cc2925b9403c9e786269b68cbe230f9202beed1385651c`
- `linux/arm64` `sha256:b5a193a11b8219b4461f2f5dfe2682797aa5f2fbfb4b4c3289d45566e5975797`

They were captured from the `linux/arm64` image with
`RUNNER_ARCH=ARM64 ARCHFIT_FIXTURES_OUT=<dir> bash tests/engine-smoke.sh`, which builds
the scratch repositories and writes these five scenarios. Each result names engine
`0.10.5`. The `Pinned engine image` CI jobs run the same scenarios on both platforms and
upload what they capture as `engine-fixtures-amd64` and `engine-fixtures-arm64`.

| File | SHA-256 |
| --- | --- |
| `result/eol-differs.json` | `4a5160b44da34a83ea54053db171700238fee45e89d9613dab0ad6d89b18c6c6` |
| `result/fail.json` | `cf50bbffc8a0b21e5729bf4df255f1232421fc2d759b26845055beaa1adcefb3` |
| `result/pass.json` | `80af2541f76b7f786a19c8b3d52e118bc0a90ef8b20d64c321ebc06d808ddfa2` |
| `result/policy-differs.json` | `8201a195dbf8ed91a58067f4c2bd7fbe3595793658e976929dcd1774c6047178` |
| `result/push-at-tip.json` | `547455cf790c97f5923f7aeda7bcf8a802ff5777e5d972dc841ae7c7d074d8ae` |
