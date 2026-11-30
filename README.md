# cri-sdoci

Run Kubernetes containers as host systemd services. **cri-sdoci** connects an upstream kubelet to the sdoci OCI runtime over CRI v1. The recorded Kubernetes v1.36.6 tests cover Pod networking, Service DNS, streaming exec and recovery after reboot. [VM test record](tests/kubelet/TESTING.md#authenticated-kubeadm-cluster)

![Kubelet reconciles Pods and sends CRI v1 requests over a Unix socket to cri-sdoci. The linked sdoci library calls host systemd over D-Bus. systemd supervises workload units and owns their cgroups.](assets/readme/architecture.svg)

## Build and start the service

Use a disposable Linux VM with systemd 261 or later, cgroup v2, OverlayFS and root access. The commands below use an apt-based guest and Rust 1.93.1 or later. Git needs access to both private repositories, `guilhem/cri-sdoci` and its dependency `guilhem/sdoci`. The guest must have `10.89.0.0/24` available for the Pod bridge.

Run these commands from the adapter checkout inside the VM. They build and install `cri-sdoci`, then use the exact sdoci checkout selected by Cargo to build the static `sdoci-init` launcher and install the bridge configuration.

```sh
sudo apt-get update
sudo apt-get install -y build-essential containernetworking-plugins skopeo umoci iproute2 util-linux jq curl
export CARGO_NET_GIT_FETCH_WITH_CLI=true
cargo build --locked --release --target-dir target
sdoci_manifest=$(cargo metadata --locked --format-version 1 |
  jq -er '.packages[] | select(.name == "sdoci") | .manifest_path')
cargo rustc --locked --release --manifest-path "$sdoci_manifest" \
  --target-dir target --bin sdoci-init -- -C target-feature=+crt-static
sudo install -Dm755 target/release/cri-sdoci /usr/local/bin/cri-sdoci
sudo install -Dm755 target/release/sdoci-init /usr/local/libexec/sdoci-init
sudo install -Dm644 "$(dirname "$sdoci_manifest")/tests/bridge.json" /etc/systemd-runner/bridge.json
sudo install -Dm644 tests/kubelet/cri-sdoci.service /etc/systemd/system/cri-sdoci.service
sudo sysctl -w net.ipv4.ip_forward=1
sudo systemctl daemon-reload
sudo systemctl enable --now cri-sdoci
```

## Run a first Pod

Install `crictl` v1.36.0 and kubelet v1.36.6, then check the socket.

```sh
sudo crictl --runtime-endpoint=unix:///run/systemd-runner/cri.sock version
```

The response should report runtime name `sdoci` and runtime API version `v1`. With no kubelet already running and an empty runtime endpoint, start the static Pod fixture.

```sh
sudo bash tests/kubelet/standalone.sh
```

The fixture prints `PASS` after reaching the Pod over its IP and checking synchronous exec, streaming exec and stats. For a kubeadm cluster or selected upstream `critest` cases, use the Kubernetes validation guide. [Kubelet fixtures and supported Pod features](tests/kubelet/TESTING.md)

## Runtime boundary

Kubelet reconciles Pods. The adapter serves the CRI runtime and image APIs and handles exec, attach and port forwarding. The linked sdoci Rust library prepares images and sandboxes, then calls the host systemd manager over D-Bus. systemd supervises each workload unit and owns its cgroup.

## Source and validation

- [CRI request mapping](src/mapping.rs), [RPC handlers](src/service.rs) and [streaming](src/streaming.rs) live in this adapter. The [vendored CRI v1 schema](proto/api.proto) defines the API.
- The [sdoci repository](https://github.com/guilhem/sdoci) contains the standalone runtime and launcher. [Cargo.toml](Cargo.toml) pins the engine revision linked by this adapter.
- The [single-node lab](https://github.com/guilhem/kubernetes-single-node) holds the runtime comparisons and Rūsternetes integration.

Run the adapter's Rust tests for changes to request mapping and streaming.

```sh
CARGO_NET_GIT_FETCH_WITH_CLI=true cargo test --locked
```

The kubeadm and selected CRI transcripts record the earlier VM builds and their executable names. The guide also lists the unsupported requests, including privileged containers and shared Pod PID namespaces. [Test results and limitations](tests/kubelet/TESTING.md#run-selected-upstream-cri-tests)
