# RHOS-VAF Dev-Tools

Automated deployment toolkit for Single Node OpenShift (SNO) and Red Hat OpenStack Services on OpenShift (RHOSO).

This is a wrapper of:

- **SNO cluster provisioning** — uses the `bm_sno` role from
  [ci-framework](https://github.com/openstack-k8s-operators/ci-framework).
- **SNO managed-cluster provisioning via ACM** — agent-based install
  driven via OpenShift objects.
- **RHOSO deployment via GitOps** — uses
  [gitops](https://github.com/openstack-k8s-operators/gitops.git).
- **Secrets management (ESO / Vault)** — uses
  [gitops-tools](https://github.com/rhos-vaf/gitops-tools.git).

## Quick Start

### 1. Configure Deployment

```bash
cp configs/sno.example.sh configs/sno.local.sh
vi configs/sno.local.sh  # Set BMC host, network, and cluster details
source configs/sno.local.sh
```

`configs/sno.example.sh` is the authoritative source for defaults and
documentation — the Makefile deliberately has no fallbacks for required
variables; missing ones are caught by `make validate_config` or the
per-target `check-var-*` gates.

To deploy SNOs as **ACM managed clusters**, first install the ACM hub on an
existing OpenShift cluster:

```bash
make install_acm_operator   # ACM hub: operator + MultiClusterHub + AgentServiceConfig
                             # (ACM_VERSION, ACM_ASSISTED_STORAGE_CLASS required)
```

### 2. Deploy Single Node OpenShift

```bash
make validate_config  # Verify configuration
make deploy_sno       # Deploy SNO cluster (ci-framework bm_sno)
```

Or deploy the SNO as an ACM **managed cluster**:

```bash
make deploy_sno_acm     # BMH → install → ManagedCluster → labels
```

### 3. Deploy RHOSO

```bash
# Install prerequisites
make install_lvms_operator              # Install LVM Storage Operator
make configure_lvms_cluster             # Configure LVMCluster device class (LVMS_DEVICES required)
make install_gitops_operator            # OpenShift GitOps (ArgoCD)
make enable_argocd                      # Enable ArgoCD with OpenStack health checks
make configure_openshift_gitops         # Configure ArgoCD permissions and TLS

# Deploy OpenStack infrastructure
make deploy_openstack_dependencies     # Cert-manager, MetalLB, NMState
make deploy_openstack_operator         # OpenStack operator
make deploy_openstack_operator_cr      # OpenStack operator CR (bootstrap services)
make deploy_eso_secrets_operator       # External Secrets Operator (Recommended)
make deploy_vault_secrets_operator     # Vault Secrets Operator

# Configure secrets authentication
make configure_eso_authentication      # ESO SecretStore with Vault AppRole authentication (Recommended)
make configure_vault_authentication    # Vault AppRole authentication
```

## Configuration

See `configs/sno.example.sh` for all available options.

**Essential variables:**
- `SNO_BMC_HOST` - iDRAC hostname or IP
- `SNO_NODE_MAC` - Provisioning interface MAC address
- `SNO_NODE_IP` - IP address for the node
- `SNO_NODE_IFACE` - Network interface name
- `OPENSHIFT_VERSION` - Full version (e.g., 4.20.46)
- `SNO_ROOT_DEVICE` - Root disk for the install (e.g., /dev/sda)

**Additional essentials for ACM managed clusters:**
- `SNO_NODE_PREFIX` - Prefix length (e.g., 24)
- `SNO_NODE_GW` - Gateway
- `SNO_NODE_DNS` - DNS server
- `SNO_INSTALL_TIMEOUT` - Install wait timeout (e.g., 5400s)
- `SNO_RELEASE_IMAGE` - Derived automatically from `OPENSHIFT_VERSION`;
  set only to override (e.g. a specific `ocp-release` tag)
- `SNO_LABELS` - Optional ManagedCluster labels (e.g. `rhoso-version=18`)
  for ApplicationSet/Placement-based GitOps fan-out

**Per-target variables:**
- `configure_lvms_cluster`: `LVMS_DEVICES`, `LVMS_DEVICE_CLASS_NAME`
- `install_acm_operator`: `ACM_VERSION`, `ACM_ASSISTED_STORAGE_CLASS`
- `install_mce_operator`: `MCE_VERSION`

**Vault credentials** are auto-fetched from Vault if `VAULT_BMC_SECRET_PATH` and `VAULT_APPROLE_PATH` are set.

## Documentation

Run `make help` for full command reference.
