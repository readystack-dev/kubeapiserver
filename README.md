[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fkubeapiserver-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/kubeapiserver) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/kubeapiserver)](https://hub.docker.com/r/readystack/kubeapiserver)

# kube-apiserver: ReadyStack build kit

The offline build kit for the Docker image `readystack/kubeapiserver:v1.36.6-CE-ubuntu24.04-r11`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v1.36.6-CE-ubuntu24.04-r11](https://github.com/readystack-dev/kubeapiserver/releases/tag/v1.36.6-CE-ubuntu24.04-r11)
- Image: [`docker.io/readystack/kubeapiserver:v1.36.6-CE-ubuntu24.04-r11`](https://hub.docker.com/r/readystack/kubeapiserver/tags), manifest digest `sha256:041a59314f5ebbe44f3756c59df73d3ecbf1c44beb935954ea94f859107a7720`
- Product page: https://readystack.dev/products/kubeapiserver
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=kubeapiserver

## The image

One binary per image, as upstream's images: /usr/local/bin/kube-apiserver, started by kubeadm's static Pod manifest /etc/kubernetes/manifests/kube-apiserver.yaml (command: kube-apiserver --advertise-address=... ). The image's ENTRYPOINT is /go-runner (upstream's kube-log-runner); a Pod command replaces it. In the Kubernetes VM Stack the image is mirrored into the local registry as <LOCAL_REGISTRY>/kube-apiserver:v1.36.6 and kubeadm init/join pull it from there (imageRepository in kubeadm-config.yaml).

## Who uses kube-apiserver and why

Cluster administrators and platform engineers who build and run their own Kubernetes control plane.

kube-apiserver serves the Kubernetes API. It validates and configures the cluster's objects, such as pods and services, and is the front end to the shared state that every other component works through.

A typical use: When an engineer applies a new deployment, the request goes to kube-apiserver. It checks the request, runs admission control and stores the result in etcd; the scheduler, the controllers and the kubelet on each node watch the API server and act on the change.

From the upstream project's own description: https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/, https://kubernetes.io/docs/concepts/overview/components/.

kube-apiserver is distributed under its upstream licence (Apache-2.0); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v1.36.6-CE-ubuntu24.04-r11 release](https://github.com/readystack-dev/kubeapiserver/releases/tag/v1.36.6-CE-ubuntu24.04-r11): `ReadyStack-kubeapiserver-v1.36.6-CE-ubuntu24.04-r11.tar.gz` (505.0 MB), SHA-256 `e7961e7a16595f1b4f349bf634fe9ae0fba2d301a52d5ee6aa07e918484dcc8c`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-kubeapiserver-v1.36.6-CE-ubuntu24.04-r11.rebuild.json.sigstore ReadyStack-kubeapiserver-v1.36.6-CE-ubuntu24.04-r11.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-kubeapiserver-v1.36.6-CE-ubuntu24.04-r11.tar.gz
cd v1.36.6-CE-ubuntu24.04-r11
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-kubeapiserver-v1.36.6-CE-ubuntu24.04-r11.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/kubeapiserver/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
