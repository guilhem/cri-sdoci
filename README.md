# cri-sdoci

Connect a Kubernetes kubelet to sdoci over CRI v1. The daemon serves the runtime and image APIs over a Unix socket, and sdoci runs the workloads as systemd services. The adapter pins a specific sdoci commit in [Cargo.toml](Cargo.toml).

## Build and start the service

Use a disposable Linux VM with systemd 261 or later, cgroup v2, OverlayFS and root access. Build with Rust 1.93.1 or later. Git must be able to authenticate to both private GitHub repositories, including the sdoci dependency. The bridge configuration uses `10.89.0.0/24`, so choose a guest where that subnet is free.

Run these commands from the adapter repository root inside the VM. Build the static `sdoci-init` and use the bridge configuration from the sdoci checkout selected by Cargo.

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

With `crictl` v1.36.0 installed, check the socket before attaching a kubelet.

```sh
sudo crictl --runtime-endpoint=unix:///run/systemd-runner/cri.sock version
```

The response should report runtime name `sdoci` and runtime API version `v1`. For a first workload, install kubelet v1.36.6 and run the static Pod fixture on an empty endpoint. It prints `PASS` after checking Pod networking, exec and stats. [Static Pod and kubeadm fixtures](tests/kubelet/TESTING.md#standalone-static-pod)

## Runtime boundary

```mermaid
flowchart LR
    Kubelet -->|CRI v1| Adapter[cri-sdoci]
    Adapter -->|Rust API| Runtime[sdoci]
    Runtime -->|D-Bus| Systemd[systemd]
```

The adapter maps CRI requests, serves streaming endpoints and reports runtime status. The sdoci library prepares images and sandboxes and asks the host's systemd to supervise the workloads. The supported Pod features and recorded Kubernetes tests are in the [kubelet guide](tests/kubelet/TESTING.md). [Standalone sdoci project](https://github.com/guilhem/sdoci)

## Check local changes

```sh
CARGO_NET_GIT_FETCH_WITH_CLI=true cargo test --locked
```

The Rust tests exercise CRI request mapping and streaming. The VM guide covers static Pods, a kubeadm cluster and selected upstream CRI cases. [Kubernetes validation](tests/kubelet/TESTING.md)
