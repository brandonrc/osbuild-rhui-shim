# osbuild-rhui-shim

A workaround for building RHEL AMIs with `osbuild-composer` on AWS RHUI-enabled instances. This Ansible playbook deploys a local nginx reverse proxy that transparently injects the required RHUI authentication headers, allowing `osbuild-composer` to resolve and download packages from RHUI repos without native RHUI support.

## The Problem

On AWS, RHEL instances access Red Hat packages through **RHUI** (Red Hat Update Infrastructure). RHUI requires two custom HTTP headers on every request:

- `X-RHUI-ID` — the EC2 instance identity document (URL-safe base64)
- `X-RHUI-SIGNATURE` — the instance identity signature (URL-safe base64)

Normally, the `amazon-id` DNF plugin handles this transparently. However, **osbuild-composer uses an internal libdnf/librepo** for depsolving and downloading packages — this bypasses DNF plugins entirely, so RHUI requests fail with `403 Forbidden`.

```mermaid
flowchart LR
    subgraph "Normal DNF (works)"
        DNF[dnf install] --> Plugin[amazon-id plugin]
        Plugin -->|"+ X-RHUI-ID\n+ X-RHUI-SIGNATURE"| RHUI[RHUI CDN]
    end

    subgraph "osbuild-composer (broken)"
        OSB[osbuild-composer] --> LibDNF[internal libdnf]
        LibDNF -->|"no headers"| RHUI2[RHUI CDN]
        RHUI2 -->|403 Forbidden| LibDNF
    end
```

## The Solution

Deploy a local nginx reverse proxy on `127.0.0.1:8080` that:

1. Accepts plain HTTP requests from osbuild-composer
2. Injects the `X-RHUI-ID` and `X-RHUI-SIGNATURE` authentication headers
3. Presents the RHUI mTLS client certificate to the upstream
4. Forwards the request to the RHUI HTTPS backend

osbuild-composer is then configured with custom repository definitions pointing to the local proxy instead of directly to RHUI.

```mermaid
flowchart TB
    subgraph EC2["EC2 Instance (RHEL 8.10)"]
        OSB["osbuild-composer<br/>(depsolve + download)"]
        NGINX["nginx reverse proxy<br/>127.0.0.1:8080"]
        IMDS["EC2 IMDS v2<br/>(169.254.169.254)"]
        CERTS["RHUI Client Certs<br/>/etc/pki/rhui/"]

        OSB -->|"HTTP GET /pulp/content/..."| NGINX
        NGINX -.->|"fetch identity doc + sig<br/>(at setup time)"| IMDS
        NGINX -.->|"mTLS client cert"| CERTS
    end

    RHUI["RHUI CDN<br/>rhui.REGION.aws.ce.redhat.com"]

    NGINX -->|"HTTPS + mTLS<br/>+ X-RHUI-ID<br/>+ X-RHUI-SIGNATURE<br/>+ Host header"| RHUI
    RHUI -->|"RPM packages<br/>+ repo metadata"| NGINX

    style NGINX fill:#4a9,stroke:#333,color:#fff
    style OSB fill:#36a,stroke:#333,color:#fff
    style RHUI fill:#c44,stroke:#333,color:#fff
```

## Architecture

```mermaid
sequenceDiagram
    participant Setup as setup-shim.yml
    participant IMDS as EC2 IMDS v2
    participant Repo as /etc/yum.repos.d/*rhui*.repo
    participant RHUI as RHUI CDN
    participant Nginx as nginx (127.0.0.1:8080)
    participant OSB as osbuild-composer

    Note over Setup: Step 1 — Fetch IMDS credentials
    Setup->>IMDS: PUT /latest/api/token
    IMDS-->>Setup: session token
    Setup->>IMDS: GET /instance-identity/document
    IMDS-->>Setup: identity doc (JSON)
    Setup->>IMDS: GET /instance-identity/signature
    IMDS-->>Setup: identity sig

    Note over Setup: Step 2 — Discover RHUI config
    Setup->>Repo: Read repo file
    Repo-->>Setup: sslcacert, sslclientcert, sslclientkey, mirrorlist URL

    Note over Setup: Step 3 — Resolve mirrorlist
    Setup->>RHUI: curl mirrorlist (with certs + headers)
    RHUI-->>Setup: actual content paths

    Note over Setup: Step 4 — Deploy nginx proxy
    Setup->>Nginx: Write config + RHUI headers
    Setup->>Nginx: Start service

    Note over Setup: Step 5 — Verify proxy
    Setup->>Nginx: GET /repodata/repomd.xml
    Nginx->>RHUI: Proxy request (mTLS + headers)
    RHUI-->>Nginx: repomd.xml
    Nginx-->>Setup: 200 OK

    Note over Setup: Step 6-7 — Configure osbuild-composer
    Setup->>OSB: Install + write repo overrides
    Setup->>OSB: Restart service

    Note over OSB: Build time
    OSB->>Nginx: depsolve (GET repodata)
    Nginx->>RHUI: Proxy + auth
    RHUI-->>Nginx: metadata
    Nginx-->>OSB: metadata
    OSB->>Nginx: download RPMs
    Nginx->>RHUI: Proxy + auth
    RHUI-->>Nginx: RPM packages
    Nginx-->>OSB: RPM packages
```

## Quick Start

### Prerequisites

- AWS CLI configured with credentials (`aws sts get-caller-identity`)
- Ansible 2.14+ with `amazon.aws` collection
- An AWS EC2 key pair (the playbook creates `rhui-shim-key` by default)

### Install dependencies

```bash
ansible-galaxy collection install -r requirements.yml
```

### 1. Provision the builder instance

```bash
ansible-playbook provision.yml
```

This launches a RHEL 8.10 `m5.xlarge` instance with:
- IMDSv2 required, hop limit = 2
- 50GB gp3 root volume
- Security group allowing SSH

### 2. Set up the RHUI shim

```bash
ansible-playbook setup-shim.yml
```

This bootstraps Python 3.9 for Ansible, then applies the `rhui_shim` role which:
- Fetches EC2 IMDS credentials and encodes RHUI auth headers
- Auto-discovers RHUI configuration from the host's repo files
- Resolves mirrorlist URLs to actual content paths
- Deploys nginx as a reverse proxy with mTLS and header injection
- Installs and configures osbuild-composer with proxy-backed repo overrides

### 3. Build an AMI

```bash
ansible-playbook build-ami.yml
```

This pushes a blueprint, depsolves, starts an AMI compose, and polls until completion.

### 4. Tear down

```bash
ansible-playbook teardown.yml
```

Terminates the instance, deletes the security group, and removes the dynamic inventory.

## Project Structure

```
.
├── ansible.cfg                              # SSH, become, connection settings
├── requirements.yml                         # Ansible Galaxy dependencies
├── group_vars/
│   ├── all.yml                              # AWS region, AMI, instance type
│   └── builders.yml                         # Python interpreter for RHEL 8
├── inventory/
│   └── localhost.yml                        # Static localhost inventory
├── roles/
│   └── rhui_shim/
│       ├── defaults/main.yml                # Proxy port, listen address
│       ├── handlers/main.yml                # Restart nginx / osbuild-composer
│       ├── tasks/main.yml                   # Core shim logic (7 steps)
│       └── templates/
│           ├── nginx.conf.j2                # Reverse proxy config
│           ├── rhui-headers.conf.j2         # X-RHUI-ID / X-RHUI-SIGNATURE
│           └── osbuild-repos.json.j2        # osbuild-composer repo overrides
├── provision.yml                            # Launch EC2 instance
├── setup-shim.yml                           # Bootstrap + apply rhui_shim role
├── build-ami.yml                            # Build AMI via composer-cli
└── teardown.yml                             # Clean up AWS resources
```

## Configuration

Key variables in `group_vars/all.yml`:

| Variable | Default | Description |
|----------|---------|-------------|
| `aws_region` | `us-east-1` | AWS region |
| `aws_key_name` | `rhui-shim-key` | EC2 key pair name |
| `ec2_instance_type` | `m5.xlarge` | Instance type |
| `ec2_volume_size` | `50` | Root volume size (GB) |
| `ec2_rhel_ami` | `ami-00d7536dfbfcab998` | RHEL 8.10 AMI |
| `rhui_proxy_port` | `8080` | nginx proxy port |
| `rhui_proxy_listen` | `127.0.0.1` | nginx listen address |
| `blueprint_name` | `base-rhel8` | osbuild blueprint name |
| `blueprint_distro` | `rhel-810` | osbuild target distro |

## How It Works (Detail)

### RHUI Authentication

AWS RHUI requires two headers derived from EC2 instance metadata:

```
X-RHUI-ID:        base64url(instance-identity-document)
X-RHUI-SIGNATURE: base64url(instance-identity-signature)
```

The encoding uses **URL-safe base64** (`+` → `-`, `/` → `_`), matching the `amazon-id` DNF plugin's `urlsafe_b64encode()`.

### nginx Proxy Configuration

The proxy handles three critical functions:

1. **Header injection** — Adds `X-RHUI-ID` and `X-RHUI-SIGNATURE` to every request
2. **mTLS** — Presents the RHUI client certificate and key to the upstream CDN
3. **Host header** — Sets `Host` to the RHUI hostname for correct SNI routing

All configuration is auto-discovered from the host's existing RHUI repo files — no hardcoded hostnames or cert paths.

### osbuild-composer Integration

Repository overrides are written to `/etc/osbuild-composer/repositories/` as JSON files. Multiple filename conventions are used (`rhel-8.json`, `rhel-810.json`, `rhel-8.10.json`) to cover different osbuild-composer versions. Each defines `baseos` and `appstream` repos with:

- `baseurl` pointing to `http://127.0.0.1:8080/pulp/content/...`
- `rhsm: false` (authentication handled by proxy, not subscription-manager)
- `module_hotfixes: true` (avoids RHEL 8 modularity conflicts during depsolve)
- GPG key embedded from the host's RPM keyring

### RHEL 8 Python Workaround

RHEL 8 ships with `platform-python` (3.6) for system tools, but Ansible requires Python 3.9+. Installing `python39` can break osbuild because its stage scripts use `#!/usr/bin/python3` and the `osbuild` module is only installed for platform-python. The role uses `alternatives` to ensure `/usr/bin/python3` resolves to `/usr/libexec/platform-python` while Ansible uses `/usr/bin/python3.9` via `ansible_python_interpreter`.

## Known Limitations

- **Static IMDS credentials**: The RHUI headers are fetched once at setup time. If the instance identity rotates (unlikely during a build), nginx must be reconfigured.
- **Single region**: The mirrorlist resolution and RHUI hostname are region-specific. The playbook auto-detects the region from IMDS.
- **RHEL 8 only**: Tested on RHEL 8.10. RHEL 9 has different repo paths and may need adjustments to the mirrorlist URLs.
- **Workaround, not a fix**: This shim exists because osbuild-composer lacks native RHUI support. See [brandonrc/osbuild:rhui-support](https://github.com/brandonrc/osbuild/tree/rhui-support) and [brandonrc/osbuild-composer:rhui-support](https://github.com/brandonrc/osbuild-composer/tree/rhui-support) for the upstream fix.

## License

MIT
