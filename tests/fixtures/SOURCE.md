# Fixture provenance

These files are the unchanged results emitted by the archfit `v0.10.2` image, source
commit `27c46a75f8441a0f52f368f79ecf6432fbc358df`, published by
[release run 46606411192](https://github.com/coupling-dev/archfit/actions/runs/46606411192).
The image is `ghcr.io/coupling-dev/archfit:v0.10.2`, pinned in `scripts/lib.sh` by its
per-platform digests:

- `linux/amd64` `sha256:883476e2dd6bef460171f5c75519e2248f8e4cc882454eaf2816145fe58b1fd9`
- `linux/arm64` `sha256:e958fcd341da5c679df27a1ea0d5c244adfbba6981c90b3850f5c1705001d292`

They were captured from the `linux/arm64` image with
`RUNNER_ARCH=ARM64 ARCHFIT_FIXTURES_OUT=<dir> bash tests/engine-smoke.sh`, which builds
the scratch repositories and writes these five scenarios. Each result names engine
`0.10.2`. The `Pinned engine image` CI jobs run the same scenarios on both platforms and
upload what they capture as `engine-fixtures-amd64` and `engine-fixtures-arm64`.

| File | SHA-256 |
| --- | --- |
| `result/eol-differs.json` | `f2f886a6f3d7ea07812f733c11dd3c38d43b399ac16fcffcf974d1ee7edd36ab` |
| `result/fail.json` | `8f4738571eb16013a929838791e8516438c880cc0d309cab5727c419d99bb4f7` |
| `result/pass.json` | `586c36c90f38116603cbb058ceab9807cbb0780fa4882fbe1ee6fb564958576d` |
| `result/policy-differs.json` | `60e315af19ef2083968b5f283135d168f862430aa8f705545ad2ceeda8248218` |
| `result/push-at-tip.json` | `dd6df059f7649d36725d3803270fe0c62cc6ae381cdd9cc73f9ba98faa9bf143` |
