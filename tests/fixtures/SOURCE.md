# Fixture provenance

These files are the unchanged results emitted by the archfit `v0.10.4` image, source
commit `7943c16cb3d326a4b7018fa192aefc93e4e39594`, published by
[release run 46685750429](https://github.com/coupling-dev/archfit/actions/runs/46685750429).
The image is `ghcr.io/coupling-dev/archfit:v0.10.4`, pinned in `scripts/lib.sh` by its
per-platform digests:

- `linux/amd64` `sha256:36508310a23dbe2d18b4fcac83e11f00fd60b92f26c827cc8a520af69dbc13d8`
- `linux/arm64` `sha256:765a183b07fcc53eb9416664d73086eb77a686fe6acaaf700a88c1c5f0be13f1`

They were captured from the `linux/arm64` image with
`RUNNER_ARCH=ARM64 ARCHFIT_FIXTURES_OUT=<dir> bash tests/engine-smoke.sh`, which builds
the scratch repositories and writes these five scenarios. Each result names engine
`0.10.4`. The `Pinned engine image` CI jobs run the same scenarios on both platforms and
upload what they capture as `engine-fixtures-amd64` and `engine-fixtures-arm64`.

| File | SHA-256 |
| --- | --- |
| `result/eol-differs.json` | `5151a8b01645b0c5ee85bbbc6883ee93c9e503c089e010125c2ad5caf8e8d0a6` |
| `result/fail.json` | `d444324a6a9ae7cac70f7d4d7935100906bc4775b7756622d344e25880de07cf` |
| `result/pass.json` | `3e948a07d87bdfed0292afc630f3e908152fc994f5973a7d03806ae3eeb81132` |
| `result/policy-differs.json` | `8d89888c9426434e8fa4e86c1fbe95a365d6e527cd69f88e2e2026bf85ed7145` |
| `result/push-at-tip.json` | `40151e7808ca3f4348f18608c07c985d3ebfd784f10a0532730648a94903fa7f` |
