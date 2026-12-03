# Provenance — kube-apiserver (`v1.36.6-CE-ubuntu24.04-r6`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/kubernetes/kubernetes
- Revision built: `v1.36.6` (commit `1b2171b110bb2a2542e1322035c6583ec86eb976`)
- Source tree: `803692e6a7661d2d72c4cdf0a2a2459bdf6646e2b6c955ed7362f279ee4fa004` over 29206 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796206164` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/kubeapiserver:v1.36.6-CE-ubuntu24.04-r6` — index digest `sha256:ce6dc0a3e1a08f7c503bf4681ac07d0f6bcebba89284a3a5abd64250a03694b9` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:653242edf0fd2ed4ed2b1a9c3c4b09a2fdaca3f0f5674bcdc119687a77bce0ac` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kubeapiserver:v1.36.6-CE-ubuntu24.04-r6`

## Pinned inputs, and why

- 31 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 16, components from other repositories 1, pins in the kit's dockerfiles 3, readystack's build engine 1, dependencies upstream chose 2, services the release checks run beside 1).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-kubeapiserver-v1.36.6-CE-ubuntu24.04-r6.trail.json`, published beside this archive and signed with the release key (`ReadyStack-kubeapiserver-v1.36.6-CE-ubuntu24.04-r6.trail.json.sigstore`), and readable at https://readystack.dev/products/kubeapiserver/trail/v1.36.6-CE-ubuntu24.04-r6.

