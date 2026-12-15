# NVIDIA GPU & Network Operator Deployment

This repository provides a streamlined way to deploy the NVIDIA GPU Operator and NVIDIA Network Operator on a remote Kubernetes cluster (K3s or RKE2) running on SUSE Linux Enterprise Server (SLES). It supports multiple target environments (cloud instances, on-premises hardware, etc.) via a flexible per-target configuration. Deployments can be launched interactively via `wizard-deploy.sh` or automated with `deploy.sh`.

## Overview

The `deploy.sh` script automates the following steps:

1. **Dependency Verification**: Checks for local (`kubectl`, `helm`) and remote (`podman`, etc.) dependencies. Removes `nvidia-container-toolkit` from the host if present (it conflicts with the GPU Operator).
2. **Cluster Management**: Detects or installs K3s/RKE2 on the target host.
3. **Local Access Configuration**: Fetches the remote `kubeconfig`, updates it with the target host address, and configures local `kubectl` access (with insecure TLS skip for ease of use).
4. **CoreDNS Tuning**: Configures CoreDNS to respect the host's `/etc/hosts`.
5. **In-Cluster Registry**: Deploys a private Docker registry within the cluster to host driver and operator images.
6. **Driver Image Setup**: Either builds the NVIDIA GPU driver container on the remote host, or pulls a prebuilt image. If the target cannot reach the internal registry directly (`NEEDS_MIRROR=true`), images are mirrored via the local system.
7. **DOCA Driver Image Setup (Optional)**: If `--build-doca-driver` is enabled, compiles the DOCA-OFED driver container using `doca-driver-build` (with support for SLES 16.0 and SLES 16.1 multi-flavor kernels such as `nvidia64kb` on `aarch64`) and pushes it to the in-cluster registry.
8. **Operator Installation**: Installs the NVIDIA GPU Operator and/or NVIDIA Network Operator via Helm, configured to use the local or prebuilt images. Optionally applies `NicClusterPolicy` if specified.

## Prerequisites

* **Local Machine**: `kubectl`, `helm`, and `ssh` client.
* **Remote Host**: SLES 15 SP6/SP7 recommended. SSH access with sudo privileges.
* **Network**: Ensure security groups/firewalls allow SSH and Kubernetes API access (typically port 6443).

## Configuration

### Private configuration (`config.sh`)

All host-specific settings are stored in `config.sh` (gitignored). Each target is defined by a set of variables using the pattern `<VAR>_<target>`:

| Variable pattern | Description |
| :--- | :--- |
| `HOST_<target>` | Hostname or IP of the remote machine. |
| `USER_<target>` | SSH user for the remote machine. |
| `K8S_DISTRO_<target>` | Kubernetes distribution (`k3s` or `rke2`). |
| `NEEDS_MIRROR_<target>` | Set to `true` if the target cannot reach `INTERNAL_REGISTRY` directly (images will be mirrored via the local system). |
| `DEFAULT_TARGET` | Target to use when `TARGET_OS` is not set. |
| `INTERNAL_REGISTRY` | Internal registry domain (used for registries.yaml configuration and mirroring). |
| `INTERNAL_DRIVER_REGISTRY_*` | Full registry paths for prebuilt driver containers per SLES service pack. |
| `DEFAULT_UPGRADE_DRIVER_REPOSITORY` | Default prebuilt driver repository for `upgrade.sh`. |
| `USE_HELM_PRIVATE_REGISTRY` | Set to `true` (globally or per-target) to use a private Helm repository for the GPU Operator chart instead of the default NVIDIA repository. |
| `HELM_PRIVATE_URL` | **Global**: Base URL or full path to a private Helm chart for the GPU Operator. If it's a base URL (no `.tgz`), the filename is assumed to be `gpu-operator-${GPU_OPERATOR_VERSION}.tgz`. |
| `NGC_API_KEY` | **Global**: API Key for authenticating with the private Helm repository (used as the password with `$oauthtoken` as the username). |

See `config.sh.example` for the full template.

### Environment variable overrides

These environment variables can override config.sh values or control script behavior:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `TARGET_OS` | `DEFAULT_TARGET` from config.sh | Selects a target configuration (e.g. `15.7`, `16.0`, `16.1`, `onprem`, `vera72`). |
| `TARGET_HOST` | `HOST_<target>` from config.sh | Override the hostname or IP of the remote machine. |
| `TARGET_USER` | `USER_<target>` from config.sh | Override the SSH user. |
| `K8S_DISTRO` | `K8S_DISTRO_<target>` from config.sh | Override the Kubernetes distribution. |
| `USE_SSH_TUNNEL` | _auto-detected_ | If `true` (overridable with `USE_SSH_TUNNEL_<TARGET>`), establishes an SSH tunnel for the Kubernetes API (port 6443) locally. Useful for firewalled targets or bastions where remote port 6443 is blocked. |
| `LOCAL_K8S_PORT` | `6443` | Local port used for the SSH tunnel when `USE_SSH_TUNNEL=true` (overridable with `LOCAL_K8S_PORT_<TARGET>`). |
| `RKE2_NO_RPM` | `false` | If `true`, installs RKE2 from the tarball (`INSTALL_RKE2_METHOD=tar`) instead of the RPM package. Useful when RKE2 RPMs are not available for the target OS (e.g. SLES 16). |
| `NEEDS_MIRROR` | `NEEDS_MIRROR_<target>` from config.sh | Override the mirroring behavior (`true` or `false`). |
| `DEPLOY_LOG` | `deploy-sles<VERSION>.log` | Path to the log file for the deployment output (auto-named with OS version). |
| `NVIDIA_DRIVER_VERSION` | _auto-detected_ | Version of the NVIDIA driver to build (`615.71.09` on SLES 16.1, `595.91.07` otherwise). |
| `GPU_OPERATOR_VERSION` | `v26.7.2` | Version of the GPU Operator to install. |
| `DRIVER_CONTAINER_REPO` | `https://github.com/SUSE/BCI-dockerfile-generator.git` | Git repository for driver container Dockerfiles. |
| `DRIVER_CONTAINER_BRANCH` | _auto-detected_ | Git branch for driver container repo (`16.1` for SLES 16.1, `16.0` for SLES 16.0, `sle15-sp7` for SLES 15.7). |
| `DRIVER_IMAGE_NAME` | `driver` | Name of the driver image to build and push. |
| `DRIVER_REPOSITORY` | _auto-derived_ | Override the prebuilt driver repository location (used with `USE_PREBUILT_CONTAINER=true`). |
| `USE_PREBUILT_CONTAINER` | `production` | If `production` (default), uses the public `registry.suse.com/third-party/nvidia`. If `true`, pulls pre-built images from the internal registry (configured in `config.sh`). If `false`, builds driver container locally. |
| `USE_UPSTREAM_GPU_OPERATOR` | `true` | If `true` (default), uses the upstream GPU Operator from NVIDIA. The upstream GPU Operator dynamically mounts host `/lib/modules` into precompiled driver daemonsets (`USE_PRECOMPILED=true` on versions `> v26.3.0`). For other configurations, `deploy.sh` injects the `/lib/modules` host mount into the operator manifest before enabling the driver. |
| `KERNEL_MODULE_TYPE` | `auto` | Type of kernel module to use (`auto`, `proprietary`, `open-gpu-kernel-modules`). |
| `USE_PRECOMPILED` | `false` | If `true`, enables precompiled driver containers in the GPU Operator (overridable per target with `USE_PRECOMPILED_<TARGET>`). The driver version in ClusterPolicy is automatically set to the branch (e.g. `615`), and when building locally (`USE_PREBUILT_CONTAINER=false`), the image is tagged following `<branch>-<kernel-version>-sles<version>` (e.g. `615-6.12.0-160100.1-nvidia64kb-sles16.1`). See [NVIDIA precompiled drivers docs](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/precompiled-drivers.html). |
| `GPU_OPERATOR_BRANCH` | _auto-detected_ | Override the GPU operator git branch. If not set, defaults to `precompiled_lib_modules_mount` when `USE_PRECOMPILED=true`, otherwise `suse_lib_modules`. Only used when `USE_UPSTREAM_GPU_OPERATOR=false`. |
| `GPU_OPERATOR_IMAGE` | _empty_ | Optional override for the GPU operator image. If set and `USE_UPSTREAM_GPU_OPERATOR=false`, this image will be mirrored to the in-cluster registry and used instead of building the operator from source. If `NEEDS_MIRROR=true`, the image is mirrored via the local system. |
| `USE_HELM_PRIVATE_REGISTRY` | `false` | If `true`, enables the use of a private Helm registry for the GPU Operator chart. Can be overridden per target. |
| `HELM_PRIVATE_URL` | _empty_ | **Global**: Base URL or full path to a private Helm chart for the GPU Operator. |
| `NGC_API_KEY` | _empty_ | **Global**: API Key for NGC authentication when `HELM_PRIVATE_URL` is used. |
| `DEPLOY_NETWORK_OPERATOR` | `false` | If `true`, deploys NVIDIA Network Operator via Helm (overridable per target with `DEPLOY_NETWORK_OPERATOR_<TARGET>` or CLI flag `--network-operator`). |
| `NETWORK_OPERATOR_ONLY` | `false` | If `true` (or CLI flag `--network-operator-only`), skips GPU Operator / driver builds and deploys only Network Operator. |
| `NETWORK_OPERATOR_VERSION` | `v26.7.0` | Version of the `nvidia/network-operator` Helm chart to install. |
| `NETWORK_OPERATOR_NAMESPACE` | `nvidia-network-operator` | Namespace for Network Operator (automatically labeled with privileged Pod Security Admission). |
| `NIC_CLUSTER_POLICY_FILE` | _empty_ | Optional path to a `NicClusterPolicy` YAML manifest to apply after deploying Network Operator (see `nic-cluster-policy.yaml.example`). |
| `APPLY_NIC_CLUSTER_POLICY` | `false` | If `true` (or CLI flag `--apply-nic-cluster-policy`), automatically generates and applies `NicClusterPolicy` configured with the resolved DOCA driver repository, image, and precompiled settings. |
| `USE_PRECOMPILED_DOCA_DRIVER` | `true` | If `true` (or CLI flag `--precompiled-doca-driver`), configures Network Operator to use precompiled DOCA-OFED driver containers (`forcePrecompiled: true` in `NicClusterPolicy`). See [NVIDIA DOCA driver docs](https://docs.nvidia.com/networking/display/kubernetes2610/advanced/doca-drivers.html). |
| `DOCA_USE_PREBUILT_CONTAINER` | `production` | Source of precompiled DOCA driver container: `production` (`registry.suse.com`), `development` / `true` (`registry.suse.de` in a configurable registry path), or `false` (build on node via `doca-driver-build`). |
| `DOCA_DRIVER_REPOSITORY` | _auto-detected_ | Direct override for the DOCA driver container repository (e.g. `registry.suse.com/third-party/nvidia` or custom path). |
| `INTERNAL_DOCA_DRIVER_REGISTRY` | _empty_ | Base internal development registry path on `registry.suse.de` (e.g. `registry.suse.de/nvidia/containerfile_doca/nvidia`). Also supports per-version overrides `INTERNAL_DOCA_DRIVER_REGISTRY_16_1`, `INTERNAL_DOCA_DRIVER_REGISTRY_16`, `INTERNAL_DOCA_DRIVER_REGISTRY_15SP7`, `INTERNAL_DOCA_DRIVER_REGISTRY_15SP6`. |
| `BUILD_DOCA_DRIVER` | `false` | If `true` (or CLI flag `--build-doca-driver`), builds the precompiled DOCA-OFED driver container on target using `doca-driver-build` and pushes it to the in-cluster registry. Overridable per target with `BUILD_DOCA_DRIVER_<TARGET>`. |
| `DOCA_VERSION` | `3.5.0` | Version of DOCA sources to download (used with `BUILD_DOCA_DRIVER=true`). |
| `DOCA_OFED_VERSION` | `26.07-0.7.7.0` | Version of MLNX_OFED sources (used with `BUILD_DOCA_DRIVER=true`). |
| `DOCA_CONTAINER_VER` | `0` | Container version suffix for the DOCA driver image tag. |
| `DOCA_VERSION_PREFIX` | _auto-derived_ | Base version prefix for `NicClusterPolicy` (`doca<doca_ver>-<driver_ver>-<container_ver>`, e.g. `doca3.5.0-26.07-0.7.7.0-0`). |
| `DOCA_DRIVER_REPO` | `https://github.com/fcrozat/doca-driver-build.git` | Git repository for DOCA driver container builds. |
| `DOCA_DRIVER_BRANCH` | `SLES16` | Git branch for DOCA driver container builds (supports SLES 16.0 and SLES 16.1 multi-flavor kernels). |
| `DOCA_DRIVER_IMAGE` | `doca-driver` | Name of the DOCA driver image. |
| `DOCA_DRIVER_PREBUILT_IMAGE` | _empty_ | Full reference to an explicit prebuilt DOCA driver container (e.g. `registry.suse.de/.../doca-driver:<tag>`). Mirrored via the local system into the in-cluster registry. Overridable per target with `DOCA_DRIVER_PREBUILT_IMAGE_<TARGET>`. |

## Usage

### Interactive Deployment Wizard (`wizard-deploy.sh`)

The repository includes an interactive wizard (`wizard-deploy.sh`) that guides you step-by-step through configuring `config.sh`, validating local and remote requirements, detecting hardware capabilities, and launching `deploy.sh`.

#### Usage Syntax

```bash
# Launch interactive wizard (scans targets in config.sh or helps configure a new one)
./wizard-deploy.sh

# Pre-select a target environment (e.g. 16.1, 16.0, 15.7, vera72, onprem)
./wizard-deploy.sh 16.1

# Pre-select target and pass deploy.sh flags directly
./wizard-deploy.sh 16.1 --network-operator
./wizard-deploy.sh 16.1 --k3s-only
./wizard-deploy.sh vera72 --network-operator --build-doca-driver

# Show wizard help
./wizard-deploy.sh --help
```

#### What the Wizard Does (6 Guided Stages)

1. **Stage 1 · Local Tooling & Prerequisites**
   - Verifies local tools (`kubectl`, `helm`, `ssh`, and optional `podman`).
   - If any required tool is missing, provides documentation links and pauses so you can install them in another terminal before continuing.

2. **Stage 2 · Target Host & Cluster Configuration**
   - Scans existing configured targets from `config.sh` and lets you pick one or define a new one.
   - Prompts for remote host address (`HOST_<target>`), SSH username (`USER_<target>`, e.g. `root` for baremetal or `ec2-user` for cloud instances), and Kubernetes distribution (`K8S_DISTRO_<target>`, `k3s` or `rke2`).
   - **Kubernetes API SSH Tunneling**: Configures `USE_SSH_TUNNEL_<target>`. Auto-suggested for firewalled targets or bastion gateways where port 6443 is blocked. Detects local port conflicts on `6443` and defaults to an alternative port (e.g. `16443`) if needed.
   - **Image Mirroring**: Configures `NEEDS_MIRROR_<target>` if the target cannot reach the internal registry directly.
   - Persists all settings into `config.sh` in place, preserving existing variable references and file layout.

3. **Stage 3 · Remote Host Connectivity & Hardware Probing**
   - Validates non-interactive SSH authentication and passwordless `sudo` privileges on the target node.
   - Automatically inspects and displays:
     - Remote operating system release and kernel version.
     - Architecture and **kernel page size** (detects 64KB page size systems such as Grace Hopper / HGX GB200).
     - Connected **NVIDIA GPUs** via `lspci` (e.g. HGX GB200, H100, L40S).
     - Connected **Mellanox ConnectX / BlueField network devices** via `lspci`.

4. **Stage 4 · Workload & Driver Selection**
   - Prompts for the deployment mode:
     - `1) Full`: Kubernetes cluster + NVIDIA GPU Operator (default).
     - `2) Kubernetes only`: Installs K3s or RKE2 only (`--k3s-only` or `--rke2-only`), skipping operator deployment.
     - `3) GPU + Network Operator`: Deploys both operators (recommended automatically if Mellanox NICs are detected).
     - `4) Network Operator only`: Skips GPU Operator and deploys NVIDIA Network Operator (`--network-operator-only`).
   - Configures driver container source (`production` for official SUSE-signed images, `true` for internal registry, or `false` to build on the node, recommended for SLES 16.1).
   - Configures driver version (defaulting to `615.71.09` on SLES 16.1, `595.91.07` on earlier versions) and precompiled driver settings.
   - For Network Operator modes, prompts whether to use precompiled DOCA-OFED driver containers, select the driver source (`production` on `registry.suse.com`, `development` on `registry.suse.de`, or target build via `doca-driver-build`), and optionally generate and apply `NicClusterPolicy`.

5. **Stage 5 · Registries & NGC Credentials**
   - Optionally configures private Helm registry authentication and prompts securely for an NGC API key (offering to open the NGC portal in your browser).
   - Configures internal registry endpoints (`INTERNAL_REGISTRY`, `INTERNAL_DRIVER_REGISTRY_16_1`).

6. **Stage 6 · Review & Launch Deployment**
   - Displays a comprehensive summary of target host parameters, detected hardware, SSH tunnel status, and the final `deploy.sh` command.
   - Prompts for confirmation before executing. If declined, all settings remain saved in `config.sh` and the exact manual command is printed so you can run it later.

---

### Manual Deployment Workflow

If you prefer to configure and run the deployment manually without the interactive wizard, follow these steps:

### 1. Create your configuration file

```bash
cp config.sh.example config.sh
# Edit config.sh with your target hosts, registry URLs, and mirroring settings
```

### 2. Run the deployment script

```bash
chmod +x deploy.sh
./deploy.sh --help    # list configured targets and options
./deploy.sh
```

To target a specific configuration defined in `config.sh`:

```bash
# Deploy to SLES 15.7
TARGET_OS=15.7 ./deploy.sh

# Deploy to SLES 16.0
TARGET_OS=16.0 ./deploy.sh

# Deploy to SLES 16.1
TARGET_OS=16.1 ./deploy.sh

# Deploy to an on-premises host (if configured)
TARGET_OS=onprem ./deploy.sh

# Deploy to a baremetal host (if configured)
TARGET_OS=vera72 ./deploy.sh
```

#### Deploying with NVIDIA Network Operator and DOCA Driver

Following [NVIDIA Network Operator Precompiled DOCA-OFED Documentation](https://docs.nvidia.com/networking/display/kubernetes2610/advanced/doca-drivers.html#precompiled-container-build-instructions-for-nvidia-doca-ofed-driver-container), precompiled DOCA-OFED driver containers allow deploying Network Operator on SLES nodes without needing compiler toolchains or `kernel-default-devel` headers on worker nodes at runtime.

When `forcePrecompiled: true` is configured in `NicClusterPolicy`, the Network Operator dynamically resolves driver container images matching the node's kernel and OS using the tag pattern:
```text
<repository>/<image>:doca<doca_ver>-<driver_ver>-<container_ver>-<kernel_ver>-<os>-<arch>
# Example on SLES 16.1 (arm64):
registry.suse.com/third-party/nvidia/doca-driver:doca3.5.0-26.07-0.7.7.0-0-6.12.0-160100.1-nvidia64kb-sles16.1-arm64
```

Precompiled driver containers can be sourced from:
1. **Production Registry (`registry.suse.com`)**: Default for official signed releases (`DOCA_USE_PREBUILT_CONTAINER="production"`).
2. **Development Registry (`registry.suse.de`)**: Configurable path for development builds (`DOCA_USE_PREBUILT_CONTAINER="development"`, using `INTERNAL_DOCA_DRIVER_REGISTRY_16_1`, `INTERNAL_DOCA_DRIVER_REGISTRY`, or `DOCA_DRIVER_REPOSITORY`). Automatically mirrored to the in-cluster registry if the target host cannot access the internal development registry directly.
3. **Target Node Build**: Built on the node from sources via `doca-driver-build` using `--build-doca-driver` (`DOCA_USE_PREBUILT_CONTAINER="false"`).

```bash
# Deploy GPU Operator and Network Operator together with precompiled DOCA drivers and auto-generated NicClusterPolicy
TARGET_OS="16.1" ./deploy.sh --network-operator --precompiled-doca-driver --apply-nic-cluster-policy

# Deploy Network Operator using development registry on registry.suse.de
TARGET_OS="16.1" DOCA_USE_PREBUILT_CONTAINER="development" \
  DOCA_DRIVER_REPOSITORY="registry.suse.de/nvidia/containerfile_doca/nvidia" \
  ./deploy.sh --network-operator --apply-nic-cluster-policy

# Deploy Network Operator and build precompiled DOCA driver container on the target node
TARGET_OS="vera72" ./deploy.sh --network-operator --build-doca-driver --apply-nic-cluster-policy

# Deploy only Network Operator (skipping GPU Operator) with precompiled DOCA drivers
TARGET_OS="16.1" ./deploy.sh --network-operator-only --precompiled-doca-driver --apply-nic-cluster-policy
```

##### Synchronizing OBS DOCA Driver Container Tags with SCC (`update-dockerfile-tags.py`)

SUSE Linux Enterprise maintenance releases maintain kABI compatibility for standard kernels (`kernel-default`, `kernel-64kb`) across package releases. Consequently, a single DOCA driver container built in OBS can run across all maintenance kernels of that product release.

Before committing OBS package updates to IBS (`osc commit`), run `update-dockerfile-tags.py` (located in the `doca-driver-build` package checkout) to query the SUSE Customer Center (SCC) package search API for all available maintenance kernel versions and automatically adapt `#!BuildTag:` directives for each kernel version (both standard `doca<doca_ver>-...` format and legacy unprefixed format):

```bash
cd ~/ibs/home/fcrozat/nvidia/doca-driver-build

# Preview tags for doca-driver-build (dry-run)
./update-dockerfile-tags.py --dry-run .

# Update all flavor Dockerfiles in both SLES 16.1 and SLES 16.0 checkouts
./update-dockerfile-tags.py --all

# Check in CI or git hooks if tags are up-to-date (returns exit code 1 if updates needed)
./update-dockerfile-tags.py --check .
```

> **Note:** NVIDIA kernel flavors (such as `nvidia64kb`) do **not** maintain kABI compatibility across releases and are automatically pinned to their specific target kernel version without multi-release tag expansion.

#### Only install Kubernetes (k3s or rke2)

If you only want to install the Kubernetes cluster (K3s or RKE2) and fetch the kubeconfig without deploying the GPU Operator, use the `--k3s-only` or `--rke2-only` flags:

```bash
./deploy.sh --k3s-only
# OR
./deploy.sh --rke2-only
```

This will force the respective `K8S_DISTRO`, install/start the cluster on the target, fetch the kubeconfig locally, and then stop execution.

### 3. Verify the installation

#### Configure local kubectl access

The deployment script saves the cluster kubeconfig in the current working directory as `<distro>-sles<version>.yaml` (for example, `k3s-sles16.1.yaml`).

Set your `KUBECONFIG` environment variable:

```bash
export KUBECONFIG=$PWD/k3s-sles16.1.yaml
kubectl get nodes

# Or pass --kubeconfig with each command without exporting:
# kubectl --kubeconfig=$PWD/k3s-sles16.1.yaml get nodes
```

#### Kubernetes API SSH Tunnel (when required)

When deploying to hosts behind a firewall, bastion, or gateway where port 6443 is not directly accessible, `USE_SSH_TUNNEL=true` directs `kubectl` to `127.0.0.1:<LOCAL_K8S_PORT>` (default `6443`, or fallback `16443`).

The deployment script automatically establishes a background SSH tunnel during deployment. If the tunnel terminates, your machine reboots, or you connect from a new terminal session, re-establish the tunnel with:

```bash
# General syntax:
ssh -f -N -L <LOCAL_K8S_PORT>:127.0.0.1:6443 -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 <USER>@<HOST>

# Example when username contains @ or special characters (using -l):
ssh -f -N -L 6443:127.0.0.1:6443 -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -l 'remote-user' remote-host.example.com
```

#### Monitor operator pods

Wait for the GPU Operator pods to be ready:

```bash
kubectl get pods -n gpu-operator -w
```

If Network Operator was deployed:

```bash
kubectl get pods -n nvidia-network-operator -w
kubectl get nicclusterpolicy
```

### 4. Run a CUDA test

Use the provided `cuda-test.yaml` to verify that a container can access the GPU:

```bash
kubectl apply -f cuda-test.yaml
# Wait for completion
kubectl logs gpu-pod
```

### 5. Upgrade the NVIDIA Driver

To upgrade to a different driver version without redeploying the entire operator:

```bash
NVIDIA_DRIVER_VERSION=580.126.09 ./upgrade.sh

# Or target a specific host
TARGET_OS=16.0 NVIDIA_DRIVER_VERSION=580.126.09 ./upgrade.sh
```

## Files

* `wizard-deploy.sh`: Interactive step-by-step wizard to configure and launch deployment.
* `config.sh.example`: Template for private configuration (hosts, registries, mirroring). Copy to `config.sh`.
* `deploy.sh`: The main deployment orchestration script.
* `upgrade.sh`: Script to mirror a specific NVIDIA driver version and patch the ClusterPolicy.
* `container-registry.yaml`: Manifest for the in-cluster Docker registry.
* `cuda-test.yaml`: A simple CUDA vectorAdd pod to verify GPU functionality.
* `nic-cluster-policy.yaml.example`: Template for NVIDIA Network Operator `NicClusterPolicy` resource, including precompiled driver configuration.
