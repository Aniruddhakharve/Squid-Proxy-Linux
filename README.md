<div align="center">

# Squid-Proxy-Linux

### Hardened Enterprise Forward Proxy Server on CentOS Stream 10

A hands-on Linux system administration lab deploying and hardening **Squid (`squid-6.10`)** on **CentOS Stream 10** with scoped subnet ACLs, external domain blocklists, Basic Proxy Authentication (`basic_ncsa_auth`), `firewalld` service profiling, SELinux enforcement, and two-VM LAN browser verification.

[![Status](https://img.shields.io/badge/Status-Verified%20Lab-brightgreen?style=for-the-badge)](docs/squid-lab-guide.md)
[![Version](https://img.shields.io/badge/Version-v1.0.0-informational?style=for-the-badge)](docs/squid-lab-guide.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)
[![Demo](https://img.shields.io/badge/Demo-Screenshots-blue?style=for-the-badge)](#screenshots--demonstration)

![OS](https://img.shields.io/badge/OS-CentOS%20Stream%2010-262577?style=for-the-badge&logo=centos&logoColor=white)
![Squid](https://img.shields.io/badge/Squid-v6.10--15.el10-EE0000?style=for-the-badge&logo=redhat&logoColor=white)

**Install. Configure. Secure. Verify.**

<br />

<img src="screenshots/08b-firefox-blocked-site.png" alt="Firefox displaying Squid 6.10 Access Denied page for blocked domain on CentOS Stream 10" width="85%" />

<br />

[Overview](#overview) • [Tech Stack](#tech-stack) • [Architecture](#architecture) • [Implementation](#implementation) • [Screenshots](#screenshots--demonstration) • [Troubleshooting](#troubleshooting) • [Roadmap](#roadmap)

</div>

---

## Overview

Allowing enterprise workstations and Linux servers to connect directly to the internet removes visibility into outbound HTTP/HTTPS traffic and makes enforcing domain-level controls difficult. This project builds and verifies a hardened **Squid Forward Proxy** on **CentOS Stream 10** (`Alpha`, `192.168.93.131/24`, Kernel `6.12.0-289.el10.x86_64`) and validates it end-to-end from a second CentOS Stream 10 client VM (`192.168.93.130/24`) running Firefox.

### What I Built

* **Scoped Subnet Access & Fail-Closed ACL Ordering:** Removed the broad default `http_access allow localnet` rule in `/etc/squid/squid.conf`, restricted proxy access strictly to `192.168.93.0/24` (`lab_net`), and ordered `http_access deny blocked_sites` above the allow rule with an explicit `http_access deny all` catch-all.
* **External Domain Blocklist (`dstdomain`):** Isolated blocked domains (`.example.com`, `.facebook.com`) in `/etc/squid/blocked_domains.txt` so administrators can update filtering rules cleanly and validate changes with `squid -k parse` before reloading.
* **Basic Proxy Authentication & Per-User Auditing:** Configured Squid's `/usr/lib64/squid/basic_ncsa_auth` helper backed by an `htpasswd` credential store (`/etc/squid/passwd`) so unauthenticated requests receive `407 Proxy Authentication Required` and every allowed request logs the authenticated username (`proxyuser`) in `/var/log/squid/access.log`.
* **Least-Privilege Permissions, SELinux & `firewalld`:** Hardened `/etc/squid/passwd` to `640` (`root:squid`), verified its `squid_conf_t` SELinux label in enforcing mode, and exposed port `3128/tcp` exclusively via the persistent `firewalld` `squid` service profile.
* **Two-VM End-to-End Verification:** Verified HTTP (`GET`) and HTTPS (`CONNECT :443`) proxy routing, authentication prompts, `200`/`403`/`407` status codes, and centralized logging using both `curl` and Firefox across two VMs in [`docs/squid-lab-guide.md`](docs/squid-lab-guide.md).

---

## Tech Stack

<div align="center">

<a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=linux,redhat,bash,git,github" alt="Linux, Red Hat, Bash, Git, GitHub" height="48" /></a>
<img src="assets/icons/squid-icon.svg" alt="Squid Proxy Server" height="48" />

</div>

| Component / Daemon | Version / Package | Architectural Role |
| :--- | :--- | :--- |
| **CentOS Stream 10** | Kernel `6.12.0-289.el10.x86_64` | Base RHEL-family Linux proxy server (`Alpha`, `192.168.93.131`) and client VM (`192.168.93.130`) |
| **Squid Proxy Server** | `squid-6.10-15.el10.x86_64` | Forward HTTP/HTTPS caching proxy listening on TCP port `3128` (`squid-1` worker + `logfile-daemon`) |
| **NCSA Auth & `htpasswd`** | `basic_ncsa_auth` + `httpd-tools` | Authenticates non-shell proxy users (`proxyuser`) against `/etc/squid/passwd` with a 2-hour credential TTL |
| **firewalld** | `squid` service profile | Host-based firewall persistently allowing `3128/tcp` alongside `ssh`, `http`, and `cockpit` |
| **SELinux & File Modes** | `squid_conf_t` + `chmod 640` | Confines Squid access to `/etc/squid/passwd` (`root:squid`) while keeping SELinux Enforcing |
| **systemd & Diagnostics** | `systemctl`, `squid -k parse`, `ss` | Manages daemon lifecycle, pre-reload syntax validation, listening socket checks, and `access.log` auditing |
| **Client Verification** | `curl` + Firefox | Validates `407` unauthenticated rejections, `200` authenticated tunnels, and `403` blocked domains |

---

## Architecture

### 1. End-to-End Forward Proxy Architecture

Client traffic on `192.168.93.0/24` enters `Alpha` on TCP port `3128`, passes `firewalld`'s `squid` service rule, and is evaluated by Squid `6.10`. Approved HTTP/HTTPS (`CONNECT`) requests are forwarded upstream (`HIER_DIRECT`), while `logfile-daemon` records every transaction with source IP, HTTP status, and `proxyuser` in `/var/log/squid/access.log`.

<div align="center">
  <img src="assets/diagrams/squid-architecture.svg" alt="Squid Forward Proxy Architecture on CentOS Stream 10" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    C[LAN Client VM<br/>192.168.93.130 • Firefox/curl] --> FW[firewalld<br/>service: squid • 3128/tcp]
    FW --> SQ[squid.service v6.10<br/>basic_ncsa_auth • Domain ACLs]
    SQ --> NET[Upstream Internet<br/>HIER_DIRECT • TCP_TUNNEL/200]
    SQ --> LOG[Centralized Audit Log<br/>/var/log/squid/access.log]
```

</details>

### 2. Top-to-Bottom ACL & Basic Authentication Decision Flow

Squid evaluates `http_access` rules sequentially (**first match wins**). Blocked domains are rejected immediately with `403 Forbidden`, unauthenticated requests are challenged with `407 Proxy Authentication Required`, and authenticated `lab_net` requests pass through `basic_ncsa_auth` to upstream destinations.

<div align="center">
  <img src="assets/diagrams/squid-acl-auth-flow.svg" alt="Squid Top-to-Bottom ACL and Basic Authentication Decision Flow" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    R1[Blocked Domain<br/>.example.com / .facebook.com] --> D1[http_access deny blocked_sites] --> O1[HTTP 403 Forbidden<br/>TCP_DENIED/403]
    R2[Missing Credentials] --> D2[acl authenticated proxy_auth REQUIRED] --> O2[HTTP 407 Auth Required<br/>TCP_DENIED/407]
    R3[lab_net + proxyuser] --> D3[basic_ncsa_auth PASS • 2h TTL] --> O3[HTTP 200 / TCP_TUNNEL<br/>Logged as proxyuser]
```

</details>

### 3. Two-VM LAN Verification Topology

Both VMs share VMware virtual subnet `192.168.93.0/24`. Firefox on the client VM (`192.168.93.130`) routes both HTTP and HTTPS traffic through `192.168.93.131:3128`, confirming end-to-end LAN firewall traversal, browser auth prompts, and HTTPS `CONNECT` domain blocking.

<div align="center">
  <img src="assets/diagrams/squid-client-lan-flow.svg" alt="Two-VM LAN Verification Topology for Squid Proxy" width="100%" />
</div>

<details>
<summary>View Mermaid Source Diagram</summary>

```mermaid
flowchart LR
    CL[CentOS Stream 10 Client<br/>192.168.93.130 • Firefox] -->|HTTP & HTTPS :3128| PX[Alpha Squid 6.10 Proxy<br/>192.168.93.131:3128]
    PX -->|proxyuser verified| OK[Allowed Sites<br/>TCP_TUNNEL/200]
    PX -->|dstdomain match| NO[Blocked Sites<br/>example.com • facebook.com:443<br/>TCP_DENIED/403]
```

</details>

---

## Repository Structure

```text
Squid-Proxy-Linux/
├── README.md                                    # Portfolio overview, architecture, walkthrough & evidence
├── LICENSE                                      # Repository license (MIT)
├── .gitignore                                   # Ignore OS and editor metadata
├── assets/
│   └── diagrams/
│       ├── squid-architecture.svg               # Animated end-to-end Squid architecture diagram
│       ├── squid-acl-auth-flow.svg              # Animated top-to-bottom ACL & Basic Auth flow
│       └── squid-client-lan-flow.svg            # Animated two-VM LAN verification topology
├── docs/
│   └── squid-lab-guide.md                       # Complete 8-step reproducible lab runbook
└── screenshots/
    ├── 01-system-preflight.png                  # Baseline OS, IP, and package verification
    ├── 02-squid-installation-backup.png         # Squid 6.10 install & permission-preserving backup
    ├── 03-squid-service-firewall.png            # systemd status, port 3128 socket, and firewalld rule
    ├── 04-squid-acl-config.png                  # squid -k parse Syntax OK & active ACL rules
    ├── 05-squid-curl-test-logs.png              # Pre-auth curl 200 vs 403 tests & access.log
    ├── 06-squid-basic-auth-setup.png            # /etc/squid/passwd 640 root:squid, SELinux & auth config
    ├── 07-squid-auth-verification.png           # curl 407, 200 (proxyuser), and 403 verification
    ├── 08a-firefox-proxy-settings.png           # Client VM Firefox manual HTTP/HTTPS proxy setup
    ├── 08b-firefox-blocked-site.png             # Firefox Access Denied error page from Alpha (squid/6.10)
    └── 08c-client-access-logs.png               # Alpha access.log showing 192.168.93.130 & proxyuser
```

---

## Implementation

For the complete command-by-command procedure, explanations, and screenshots, see [`docs/squid-lab-guide.md`](docs/squid-lab-guide.md).

<details>
<summary><b>Environment Variables & Configuration Parameters</b></summary>

> **Security Reminder:** Never commit real passwords, `/etc/squid/passwd` hashes, or internal network credentials to Git.

| Parameter | Lab Value | Purpose |
| :--- | :--- | :--- |
| `PROXY_HOST` | `Alpha` (`192.168.93.131/24`) | CentOS Stream 10 Squid proxy server (`ens33`) |
| `CLIENT_VM_IP` | `192.168.93.130/24` | Second CentOS Stream 10 VM running Firefox |
| `LAB_SUBNET` | `192.168.93.0/24` | Authorized source CIDR defined in `acl lab_net` |
| `SQUID_PORT` | `3128/tcp` | Default Squid forward proxy listening port |
| `SQUID_CONFIG` | `/etc/squid/squid.conf` | Primary Squid configuration (backed up to `.bak`) |
| `BLOCKLIST_FILE` | `/etc/squid/blocked_domains.txt` | External domain blocklist (`.example.com`, `.facebook.com`) |
| `PASSWD_FILE` | `/etc/squid/passwd` | `htpasswd` credential store (`640`, `root:squid`, `squid_conf_t`) |
| `AUTH_HELPER` | `/usr/lib64/squid/basic_ncsa_auth` | Squid NCSA Basic Authentication helper binary |
| `PROXY_USER` | `proxyuser` | Non-shell lab proxy user logged in `/var/log/squid/access.log` |

</details>

### 1. Install Squid, Back Up Default Config, & Open `firewalld`

```bash
sudo dnf install -y squid httpd-tools
sudo cp -p /etc/squid/squid.conf /etc/squid/squid.conf.bak
sudo systemctl enable --now squid
sudo firewall-cmd --add-service=squid --permanent
sudo firewall-cmd --reload
```

### 2. Create Domain Blocklist & Hardened `htpasswd` Store

```bash
cat << 'EOF' | sudo tee /etc/squid/blocked_domains.txt
.example.com
.facebook.com
EOF

sudo htpasswd -c /etc/squid/passwd proxyuser
sudo chown root:squid /etc/squid/passwd
sudo chmod 640 /etc/squid/passwd
ls -lZ /etc/squid/passwd
```

### 3. Configure Auth & ACLs in `/etc/squid/squid.conf`

Place these directives above the final `http_access deny all` (and remove `http_access allow localnet`):

```text
auth_param basic program /usr/lib64/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic realm Squid Proxy Authentication
auth_param basic credentialsttl 2 hours

acl lab_net src 192.168.93.0/24
acl blocked_sites dstdomain "/etc/squid/blocked_domains.txt"
acl authenticated proxy_auth REQUIRED

http_access deny blocked_sites
http_access allow lab_net authenticated
http_access deny all
```

### 4. Validate Syntax, Reload, & Run Verification Checks

```bash
# Config validation & reload
sudo squid -k parse 2>&1 | grep -iE "error|fatal|warning" || echo "Syntax OK"
sudo systemctl reload squid

# Socket & firewall verification
ss -tulpn | grep 3128 | column -t
firewall-cmd --list-services

# Functional smoke tests (407 unauthenticated -> 200 authenticated -> 403 blocked)
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) [https://www.google.com](https://www.google.com)
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) -U proxyuser:<password> [https://www.google.com](https://www.google.com)
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) -U proxyuser:<password> [http://example.com](http://example.com)
tail -n 5 /var/log/squid/access.log
```

**Observed Output (`Alpha`):**

```text
Syntax OK
-rw-r-----. 1 root squid unconfined_u:object_r:squid_conf_t:s0 48 Dec  2 15:49 /etc/squid/passwd
tcp  LISTEN  0  4096  *:3128  *:*  users:(("squid",pid=13169,fd=11))
cockpit dhcpv6-client http squid ssh

1796207415.890    570 192.168.93.131 TCP_DENIED/407 3468 CONNECT [www.google.com:443](https://www.google.com:443) - HIER_NONE/- text/html
1796207471.479    329 192.168.93.131 TCP_TUNNEL/200 5690 CONNECT [www.google.com:443](https://www.google.com:443) proxyuser HIER_DIRECT/142.251.157.119 -
1796207509.242     24 192.168.93.131 TCP_DENIED/403 318 HEAD [http://example.com/](http://example.com/) - HIER_NONE/- text/html
1796207990.504    139 192.168.93.130 TCP_DENIED/403 3365 CONNECT facebook.com:443 - HIER_NONE/- text/html
1796208005.713     13 192.168.93.130 TCP_TUNNEL/200 39 CONNECT push.services.mozilla.com:443 proxyuser HIER_DIRECT/34.107.243.93 -
```

---

## Skills Demonstrated

* **Linux Service & Config Management:** `systemd` unit lifecycle (`squid.service`), permission-preserving config backups (`cp -p`), pre-reload syntax validation (`squid -k parse`), and socket inspection (`ss -tulpn`).
* **Network Security & Access Control:** Top-to-bottom Squid ACL engineering (`src`, `dstdomain`, `proxy_auth`), fail-closed `deny all` defaults, `firewalld` service profiling, and `640` (`root:squid`) credential hardening under SELinux (`squid_conf_t`).
* **Authentication & Auditability:** Separating proxy identities from Linux shell accounts with `htpasswd` + `basic_ncsa_auth` and verifying per-user attribution in `/var/log/squid/access.log`.
* **Cross-Host Troubleshooting & Verification:** Testing HTTP and HTTPS (`CONNECT`) proxy behavior from both CLI (`curl -x`) and a remote LAN Firefox client VM.

---

## Screenshots & Demonstration

| Stage | Verification Proof |
| :--- | :--- |
| **1. Pre-Flight Baseline** | ![System Pre-Flight](screenshots/01-system-preflight.png) |
| **2. Squid Install & Backup** | ![Squid Installation and Backup](screenshots/02-squid-installation-backup.png) |
| **3. Service, Port `3128`, & `firewalld`** | ![Squid Service and Firewall](screenshots/03-squid-service-firewall.png) |
| **4. ACL Config & `Syntax OK`** | ![Squid ACL Configuration](screenshots/04-squid-acl-config.png) |
| **5. `curl` Allowed vs. Blocked & Logs** | ![Squid Curl Test and Access Logs](screenshots/05-squid-curl-test-logs.png) |
| **6. Basic Auth & `640` SELinux Setup** | ![Squid Basic Auth Setup](screenshots/06-squid-basic-auth-setup.png) |
| **7. `407` / `200` / `403` Auth Verification** | ![Squid Authentication Verification](screenshots/07-squid-auth-verification.png) |
| **8a. Client VM Firefox Proxy Settings** | ![Firefox Proxy Settings](screenshots/08a-firefox-proxy-settings.png) |
| **8b. Firefox `Access Denied` Page** | ![Firefox Blocked Site Error Page](screenshots/08b-firefox-blocked-site.png) |
| **8c. Client VM `access.log` on `Alpha`** | ![Client Access Logs on Alpha](screenshots/08c-client-access-logs.png) |

---

## Troubleshooting

Full troubleshooting notes are documented in [`docs/squid-lab-guide.md#troubleshooting--real-world-notes`](docs/squid-lab-guide.md#troubleshooting--real-world-notes).

| Symptom | Root Cause | Verified Resolution |
| :--- | :--- | :--- |
| Blocked domains still load via `127.0.0.1:3128` | Default `http_access allow localhost` sits above custom `deny` rules in `squid.conf` | Test through the LAN IP (`192.168.93.131:3128`) or a separate client VM (`192.168.93.130`) |
| `407 Proxy Authentication Required` | Missing or invalid credentials for `basic_ncsa_auth` | Pass `-U proxyuser:<password>` in `curl` or sign in via Firefox's proxy auth prompt |
| HTTPS sites bypass Squid in Firefox | **Also use this proxy for HTTPS** checkbox was left unchecked | Enable the HTTPS proxy option so `CONNECT :443` tunnels route through port `3128` |
| Squid cannot read `/etc/squid/passwd` | Wrong file ownership/permissions or SELinux label mismatch | Run `chown root:squid /etc/squid/passwd && chmod 640 /etc/squid/passwd && restorecon -v /etc/squid/passwd` |

---

## Security & Operational Considerations

* **Basic Auth Transport Security:** HTTP Basic Proxy Authentication base64-encodes credentials on the LAN hop between client and proxy. In production, secure proxy connections with TLS (`https_port`) or integrate Kerberos/LDAP (`negotiate_kerberos_auth`) over an isolated management/corporate VLAN.
* **No Shell Privilege Exposure:** Using `htpasswd` keeps proxy users completely separate from `/etc/passwd`, preventing `proxyuser` from logging into `Alpha` via SSH.
* **SELinux & File Permissions:** Keeping `/etc/squid/passwd` at `640` (`root:squid`) with `squid_conf_t` ensures non-privileged local users cannot read password hashes and SELinux stays `Enforcing`.
* **Lab Cost & Resource Cleanup:** This lab runs locally on VMware Workstation with zero cloud cost. To tear down the service cleanly on `Alpha`: `sudo systemctl disable --now squid && sudo firewall-cmd --remove-service=squid --permanent && sudo firewall-cmd --reload`.

---

## Key Learnings

* **ACL order dictates security posture:** Because Squid uses first-match-wins evaluation, placing `http_access deny blocked_sites` above `http_access allow lab_net authenticated` is mandatory—otherwise allowed users bypass the blocklist.
* **Multi-ACL lines act as logical AND:** Combining `lab_net` and `authenticated` on a single `http_access allow` line enforces both network boundary control and user identity simultaneously.
* **Always validate across a real client VM:** Testing from `192.168.93.130` with Firefox caught real-world proxy behavior (including HTTPS `CONNECT` tunneling and the `Also use this proxy for HTTPS` setting) that local loopback tests miss.

---

## Roadmap

- [x] Install Squid 6.10 on CentOS Stream 10 and back up default configuration
- [x] Configure `firewalld` `squid` service rule and verify port `3128/tcp`
- [x] Scope access to `192.168.93.0/24` and block `.example.com` / `.facebook.com`
- [x] Implement `basic_ncsa_auth` with `640` `root:squid` permissions and verify `proxyuser` in `access.log`
- [x] Validate end-to-end HTTP/HTTPS filtering from a second CentOS Stream 10 client VM via Firefox
- [ ] Configure on-disk caching (`cache_dir ufs /var/spool/squid`) and benchmark `TCP_HIT` vs `TCP_MISS` ratios
- [ ] Restrict `3128/tcp` in `firewalld` to `192.168.93.0/24` using rich rules
- [ ] Configure TLS-encrypted client-to-proxy connections (`https_port`) or LDAP/Kerberos authentication