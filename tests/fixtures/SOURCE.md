# Fixture provenance

These files are the unchanged results emitted by the archfit `v0.10.1` image, source
commit `3e0356f306e531e0b1bd3c88c00dd328f5b032ac`, published by
[release run 46403013400](https://github.com/coupling-dev/archfit/actions/runs/46403013400).
The image is `ghcr.io/coupling-dev/archfit:v0.10.1`, pinned in `scripts/lib.sh` by its
per-platform digests:

- `linux/amd64` `sha256:f447a5214b2dd2ebcff141e77f6cf2f78349c876251c7355a78fc9fd1aaa4106`
- `linux/arm64` `sha256:45f679b22514dd4c39fe24df5b8cfbf12d9a37e79d336c32aeb5335976e1de9e`

They were captured from the `linux/arm64` image with
`RUNNER_ARCH=ARM64 ARCHFIT_FIXTURES_OUT=<dir> bash tests/engine-smoke.sh`, which builds
the scratch repositories and writes these five scenarios. Each result names engine
`0.10.1`. The `Pinned engine image` CI jobs run the same scenarios on both platforms and
upload what they capture as `engine-fixtures-amd64` and `engine-fixtures-arm64`.

| File | SHA-256 |
| --- | --- |
| `result/eol-differs.json` | `ebecd48ccb981a219a9e8a10dc31bee5aecaf1f54cbde7073c345c7a96ce2354` |
| `result/fail.json` | `9efa7bf3b66086aed52848cc8b26f646befa66d704a73e80149d68c73dfa2e45` |
| `result/pass.json` | `d95be997170988b3a0b199c2854ffef268439b3ab13343938ec0579ff96f9cc6` |
| `result/policy-differs.json` | `6a101a6b0fdc82dc790bb0d163a7eab7e7c6fdac8e0341b7eb8d65deb1db40f3` |
| `result/push-at-tip.json` | `1666289885020b5d3701ab7ae1df738fd4aa300c8bfce43dd57854bf8adac6da` |
