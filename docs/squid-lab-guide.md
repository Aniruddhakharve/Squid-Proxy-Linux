# Squid Proxy Server on CentOS Stream 10 — Reproducible Lab Guide

## What is a Proxy Server?

A **proxy server** is a middleman between your computer (or browser) and the internet. Instead of your browser talking directly to websites like `google.com`, it sends the request to the proxy server first, and the proxy forwards it to the website and brings the reply back.

---

## What is Squid Proxy Server?

**Squid** is a popular, free, open-source proxy server for Linux. By default, it listens on **TCP port `3128`** and handles HTTP and HTTPS (`CONNECT`) web traffic.

---

## Why Use Squid & What Problem Does It Solve?

In an office, college, or lab network, letting every machine connect directly to the internet creates a few headaches:

* **No central control:** Blocking unwanted websites on 50 or 100 machines one by one is slow and easy to miss.
* **No per-user accountability:** Without proxy authentication and logs, it is hard to tell which user or machine made a request.
* **Wasted bandwidth:** Repeatedly downloading the same files or web pages wastes network bandwidth.

Squid solves these problems in one place by letting admins **allow or block subnets and domains**, **require a username and password**, **cache repeat traffic**, and **keep a single access log** (`/var/log/squid/access.log`).

---

## Lab Setup Used in This Guide

| Item | Value Used in This Lab |
| :--- | :--- |
| **Proxy Server Hostname** | `Alpha` |
| **Proxy Server OS** | CentOS Stream 10 (`Kernel 6.12.0-289.el10.x86_64`) |
| **Proxy Server IP** | `192.168.93.131/24` (interface `ens33`) |
| **Client VM** | Second CentOS Stream 10 VM (`192.168.93.130/24`) with Firefox |
| **Squid Version** | `squid-6.10-15.el10.x86_64` |
| **Proxy Port** | `3128/tcp` |

> **Tip for reproducing on your own VMs:** Replace `192.168.93.131` and `192.168.93.130` with your own VM IP addresses if your subnet is different.

---

## Step-by-Step Instructions

### Step 1: Check System Info, IP Address, & Existing Squid Package

**Why we do this:** Confirm the server hostname, IP address (which clients will point to), and whether Squid is already installed before making changes.

```bash
hostnamectl
ip -br a
rpm -qa | grep squid
```

**What to look for:**
* `hostnamectl` shows `CentOS Stream 10`.
* `ip -br a` shows your active IPv4 address on `ens33` (`192.168.93.131/24`).
* `rpm -qa | grep squid` is empty on a fresh machine.

![System Pre-Flight Verification](../screenshots/01-system-preflight.png)

---

### Step 2: Install Squid & Back Up the Original Config

**Why we do this:** Install `squid` and make a backup copy (`cp -p`) of `/etc/squid/squid.conf` while preserving permissions and ownership. If a config change breaks traffic later, you can easily restore `.bak`.

```bash
dnf install -y squid
rpm -qa squid
cp -p /etc/squid/squid.conf /etc/squid/squid.conf.bak
ls -l /etc/squid/squid.conf*
```

**What to look for:**
* `squid-6.10-15.el10.x86_64` (or current repo version) is installed.
* Both `squid.conf` and `squid.conf.bak` exist with `root:squid` ownership.

![Squid Installation and Backup](../screenshots/02-squid-installation-backup.png)

---

### Step 3: Start Squid, Verify Port `3128`, & Open `firewalld`

**Why we do this:** Start Squid at boot and right now, confirm it listens on port `3128`, and allow the `squid` service through `firewalld` so other VMs on the network can reach it.

```bash
systemctl enable --now squid
systemctl status squid --no-pager
ss -tulpn | grep 3128 | column -t
firewall-cmd --add-service=squid --permanent
firewall-cmd --reload
firewall-cmd --list-services
```

**What to look for:**
* `squid.service` is `active (running)`.
* `ss -tulpn` shows `squid` listening on `*:3128`.
* `firewall-cmd --list-services` includes `squid`.

![Squid Service and Firewall](../screenshots/03-squid-service-firewall.png)

---

### Step 4: Block Domains & Restrict Access to Your Lab Subnet

**Why we do this:** By default, Squid allows broad local networks and blocks nothing. Here we:
1. Put blocked domains in `/etc/squid/blocked_domains.txt` (a leading dot like `.example.com` blocks both `example.com` and its subdomains).
2. Allow only our lab subnet (`192.168.93.0/24`) instead of a wide default network.
3. Put `http_access deny blocked_sites` **above** the allow rule—because Squid checks rules **from top to bottom and stops at the first match**.

Create the blocklist file:

```bash
cat << 'EOF' > /etc/squid/blocked_domains.txt
.example.com
.facebook.com
EOF
```

Edit `/etc/squid/squid.conf` (using `vim` or `nano`) so your custom rules look like this (and remove the broad `http_access allow localnet` line):

```text
acl lab_net src 192.168.93.0/24
acl blocked_sites dstdomain "/etc/squid/blocked_domains.txt"
http_access deny blocked_sites
http_access allow lab_net
http_access deny all
```

Check syntax with `squid -k parse` and reload Squid:

```bash
squid -k parse 2>&1 | grep -iE "error|fatal|warning" || echo "Syntax OK"
systemctl reload squid
grep -Ev '^\s*#|^\s*$' /etc/squid/squid.conf
```

**What to look for:**
* `Syntax OK` appears with no errors or warnings.

![Squid ACL Configuration](../screenshots/04-squid-acl-config.png)

---

### Step 5: Test Allowed vs. Blocked Traffic with `curl` & Check Logs

**Why we do this:** Verify from the command line that allowed sites return `200`, blocked domains return `403 Forbidden`, and requests appear in `/var/log/squid/access.log`.

```bash
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) [https://www.google.com](https://www.google.com)
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) [http://example.com](http://example.com)
tail -n 10 /var/log/squid/access.log
```

**What to look for:**
* `https://www.google.com` returns `200 Connection established` -> `HTTP/2 200` (`TCP_TUNNEL/200` in logs).
* `http://example.com` returns `HTTP/1.1 403 Forbidden` (`TCP_DENIED/403` in logs).
* Notice the username column in `access.log` shows `-` right now because login isn't turned on yet.

![Squid Curl Test and Access Logs](../screenshots/05-squid-curl-test-logs.png)

---

### Step 6: Require a Username & Password (Basic Proxy Authentication)

**Why we do this:** IP-based rules only know *which IP* used the proxy, not *which user*. Using `htpasswd` and Squid's `basic_ncsa_auth` helper creates a proxy-only user (`proxyuser`)—not a Linux SSH login user—so every request can be tied to a username in the logs.

Install `httpd-tools` (for `htpasswd`) and verify Squid's auth helper:

```bash
dnf install -y httpd-tools
ls -l /usr/lib64/squid/basic_ncsa_auth
```

Create `/etc/squid/passwd` for `proxyuser`, restrict file permissions (`640`, owned by `root:squid`) so normal users cannot read password hashes, and check the SELinux label:

```bash
htpasswd -c /etc/squid/passwd proxyuser
chown root:squid /etc/squid/passwd
chmod 640 /etc/squid/passwd
ls -lZ /etc/squid/passwd
```

Add these lines to `/etc/squid/squid.conf` above `http_access deny all` (putting `lab_net` and `authenticated` on the same `http_access allow` line means **both** must match):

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

Validate syntax and reload Squid:

```bash
squid -k parse 2>&1 | grep -iE "error|fatal|warning" || echo "Syntax OK"
systemctl reload squid
```

**What to look for:**
* `Syntax OK` and `/etc/squid/passwd` shows `-rw-r-----. 1 root squid` with `squid_conf_t`.

![Squid Basic Auth Setup](../screenshots/06-squid-basic-auth-setup.png)

---

### Step 7: Test Authentication (`407`, `200`, `403`) & Check `access.log`

**Why we do this:** Prove that requests without a password are blocked with `407`, valid `proxyuser` credentials work (`200`), blocked domains still fail (`403`), and `proxyuser` is recorded in `access.log`.

```bash
# 1. Without credentials -> expects 407 Proxy Authentication Required
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) [https://www.google.com](https://www.google.com)

# 2. With valid proxyuser credentials -> expects 200
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) -U proxyuser:<your-password> [https://www.google.com](https://www.google.com)

# 3. Blocked domain even with valid credentials -> expects 403 Forbidden
curl -I -x [http://192.168.93.131:3128](http://192.168.93.131:3128) -U proxyuser:<your-password> [http://example.com](http://example.com)

# 4. Check recent log entries
tail -n 5 /var/log/squid/access.log
```

**What to look for:**
* `TCP_DENIED/407` when no credentials are sent.
* `TCP_TUNNEL/200` with `proxyuser` in the log when authenticated.
* `TCP_DENIED/403` for `http://example.com/`.

![Squid Authentication Verification](../screenshots/07-squid-auth-verification.png)

---

### Step 8: Test From Firefox on a Second CentOS Stream 10 VM

**Why we do this:** Testing from another VM (`192.168.93.130`) proves real network reachability, browser login prompts, and HTTPS (`CONNECT`) blocking across the LAN.

1. On the second CentOS Stream 10 VM, open **Firefox** -> **Settings** -> search **Network Settings** -> click **Settings...**.
2. Choose **Manual proxy configuration**:
   * **HTTP Proxy:** `192.168.93.131` | **Port:** `3128`
   * Check **Also use this proxy for HTTPS** so HTTPS websites also go through Squid.
3. Click **OK**.

![Firefox Proxy Settings](../screenshots/08a-firefox-proxy-settings.png)

4. Visit `https://www.google.com` and enter `proxyuser` and your password when the login box appears.
5. Visit `http://example.com` or `https://facebook.com` and confirm Squid blocks it.

![Firefox Blocked Site Error Page](../screenshots/08b-firefox-blocked-site.png)

6. On `Alpha`, inspect `/var/log/squid/access.log` to see the client VM's IP (`192.168.93.130`) and `proxyuser`:

```bash
tail -n 10 /var/log/squid/access.log
```

![Client Access Logs on Alpha](../screenshots/08c-client-access-logs.png)

---

## Common Issues & Quick Fixes

| Problem | Why It Happens | Fix |
| :--- | :--- | :--- |
| **Blocked site still opens when testing `127.0.0.1:3128`** | Squid's default `http_access allow localhost` comes before custom `deny` rules. | Test using `192.168.93.131:3128` or from a separate client VM (`192.168.93.130`). |
| **Getting `407 Proxy Authentication Required`** | Username/password was not supplied or was wrong. | Supply `proxyuser` and the password set with `htpasswd`. |
| **HTTPS sites skip Squid in Firefox** | **Also use this proxy for HTTPS** was left unchecked. | Check **Also use this proxy for HTTPS** and click **OK**. |
| **Squid cannot read `/etc/squid/passwd`** | Wrong permissions, ownership, or SELinux label. | Run `chown root:squid /etc/squid/passwd && chmod 640 /etc/squid/passwd && restorecon -v /etc/squid/passwd`. |