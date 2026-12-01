# Fixture provenance

These files are the unchanged results emitted by the archfit `v0.10.3` image, source
commit `9efcaeda9361523e3cbe1b4618650f49c90316f3`, published by
[release run 46643788207](https://github.com/coupling-dev/archfit/actions/runs/46643788207).
The image is `ghcr.io/coupling-dev/archfit:v0.10.3`, pinned in `scripts/lib.sh` by its
per-platform digests:

- `linux/amd64` `sha256:0ee46714073c9abc37109186e25c112444665c9d433d97eb3308e05db70c6cd8`
- `linux/arm64` `sha256:ee8f63ed8f3f1840b174ad603d0e09eac6a4c5ebdb6fb95151023e8dd183f37d`

They were captured from the `linux/arm64` image with
`RUNNER_ARCH=ARM64 ARCHFIT_FIXTURES_OUT=<dir> bash tests/engine-smoke.sh`, which builds
the scratch repositories and writes these five scenarios. Each result names engine
`0.10.3`. The `Pinned engine image` CI jobs run the same scenarios on both platforms and
upload what they capture as `engine-fixtures-amd64` and `engine-fixtures-arm64`.

| File | SHA-256 |
| --- | --- |
| `result/eol-differs.json` | `3c66b8eec0d8299c84378b23eb0eca6ec210f61d6b6cb77538aafd5cbc80a404` |
| `result/fail.json` | `1ba8f1ee84207ef51507ab90f1cbe9a0df3d8cd4c34cddcb36ec811bfe5c6798` |
| `result/pass.json` | `b13bb56ccf3ff69e6b9cbb2894014244d7ed83857a068a279614d8abc5ceb739` |
| `result/policy-differs.json` | `29da433a65e4b17e3ad23d681068e409ea48703a5d55060bb0e4be649c5d63d8` |
| `result/push-at-tip.json` | `d1b94ec42dc2ad6ffc8d93138aeb0f38098a9b4cfcd1b8b452046dde0aeac785` |
