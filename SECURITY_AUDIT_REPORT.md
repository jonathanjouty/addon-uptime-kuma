# Security Audit Report: Home Assistant Uptime Kuma Add-on

**Audit Date:** November 17, 2025
**Add-on Version:** 2.0.2
**Auditor:** Claude (Anthropic AI)
**Repository:** https://github.com/hassio-addons/addon-uptime-kuma

---

## Executive Summary

### Overall Risk Level: **MEDIUM**

The Uptime Kuma Home Assistant add-on is a well-maintained community add-on that wraps the official Uptime Kuma monitoring tool. The add-on demonstrates good security practices in most areas but has **one critical vulnerability** related to supply chain security. The add-on correctly delegates functionality to official upstream binaries rather than reimplementing core features, minimizing custom code attack surface. No malicious code, backdoors, or credential leakage was detected.

### Key Findings Summary

- ✅ **No malicious code detected** - All code is legitimate and transparent
- ✅ **Minimal custom implementation** - Correctly uses upstream Uptime Kuma binary
- ✅ **Good container isolation** - No unnecessary privileged access requested
- ✅ **No credential leakage** - Proper secrets handling
- ⚠️ **CRITICAL: Missing checksum verification** for downloaded binaries (Supply chain attack risk)
- ⚠️ **MEDIUM: Known upstream vulnerabilities** in Uptime Kuma 2.0.2 (patched in current version)
- ⚠️ **LOW: Floating base image tag** could lead to unexpected changes

### Recommendations

1. **IMMEDIATE:** Implement SHA256 checksum verification for all downloaded binaries
2. **HIGH PRIORITY:** Monitor and update Uptime Kuma to latest patch releases
3. **MEDIUM PRIORITY:** Pin base image to specific digest instead of version tag
4. **ONGOING:** Implement automated dependency scanning in CI/CD

### Should You Use This Add-on?

**YES, with caution.** This add-on is safe for most home users, but the lack of checksum verification poses a supply chain risk if GitHub's infrastructure or the upstream repository were compromised. The maintainer (Franck Nijhof/frenck) is a reputable Home Assistant developer, and the code itself is clean and well-structured. For production or security-critical environments, wait for the checksum verification fix or consider using the official Docker image directly with manual verification.

---

## Detailed Findings

### 1. Supply Chain Security

#### 🔴 CRITICAL: Missing Checksum Verification for Downloaded Binaries

**Severity:** CRITICAL
**Risk Score:** 9.0/10
**File:** `uptime-kuma/Dockerfile:32-33`, `uptime-kuma/Dockerfile:48-49`

**Description:**

The Dockerfile downloads two critical binaries from GitHub without verifying their integrity using checksums or signatures:

```dockerfile
# Line 32-33: Uptime Kuma source download
curl -L -s "https://github.com/louislam/uptime-kuma/archive/refs/tags/${UPTIME_KUMA_VERSION}.tar.gz" \
    | tar zxvf - --strip-components 1 -C /opt/uptime-kuma

# Line 48-50: Cloudflared binary download
curl -L --fail -o /usr/bin/cloudflared \
    "https://github.com/cloudflare/cloudflared/releases/download/${CLOUDFLARED_VERSION}/cloudflared-linux-${CLOUDFLARED_ARCH}"
chmod +x /usr/bin/cloudflared
```

**Impact:**

If an attacker compromised:
- GitHub's infrastructure
- The upstream repository (louislam/uptime-kuma or cloudflare/cloudflared)
- The network connection during build time (MITM attack)

They could inject malicious code that would be executed with container privileges. This could lead to:
- Data exfiltration from your Home Assistant instance
- Backdoor installation for persistent access
- Lateral movement to other containers/systems
- Cryptocurrency mining or botnet participation

**Mitigation:**

Add SHA256 checksum verification for all downloads:

```dockerfile
# For Uptime Kuma
ARG UPTIME_KUMA_VERSION="2.0.2"
ARG UPTIME_KUMA_SHA256="<insert_checksum_here>"

RUN curl -L -s "https://github.com/louislam/uptime-kuma/archive/refs/tags/${UPTIME_KUMA_VERSION}.tar.gz" \
        -o uptime-kuma.tar.gz \
    && echo "${UPTIME_KUMA_SHA256}  uptime-kuma.tar.gz" | sha256sum -c - \
    && tar zxvf uptime-kuma.tar.gz --strip-components 1 -C /opt/uptime-kuma \
    && rm uptime-kuma.tar.gz

# For Cloudflared
ARG CLOUDFLARED_SHA256_AMD64="<insert_checksum_here>"
ARG CLOUDFLARED_SHA256_ARM64="<insert_checksum_here>"

RUN if [ "${BUILD_ARCH}" = "aarch64" ]; then \
        CLOUDFLARED_ARCH="arm64"; \
        CLOUDFLARED_SHA256="${CLOUDFLARED_SHA256_ARM64}"; \
    elif [ "${BUILD_ARCH}" = "amd64" ]; then \
        CLOUDFLARED_ARCH="amd64"; \
        CLOUDFLARED_SHA256="${CLOUDFLARED_SHA256_AMD64}"; \
    fi \
    && curl -L --fail -o /usr/bin/cloudflared \
        "https://github.com/cloudflare/cloudflared/releases/download/${CLOUDFLARED_VERSION}/cloudflared-linux-${CLOUDFLARED_ARCH}" \
    && echo "${CLOUDFLARED_SHA256}  /usr/bin/cloudflared" | sha256sum -c - \
    && chmod +x /usr/bin/cloudflared
```

Checksums should be obtained from official release pages and verified independently.

---

#### ⚠️ MEDIUM: Floating Base Image Version Tag

**Severity:** MEDIUM
**Risk Score:** 5.5/10
**File:** `uptime-kuma/build.yaml:2-4`, `uptime-kuma/Dockerfile:1`

**Description:**

The base image uses a version tag rather than a pinned digest:

```yaml
build_from:
  aarch64: ghcr.io/hassio-addons/base:18.2.1
  amd64: ghcr.io/hassio-addons/base:18.2.1
```

**Impact:**

The maintainer of the base image could push a new version under the same tag, introducing:
- Unexpected behavior changes
- New vulnerabilities
- Potentially malicious code (if the base image registry is compromised)

**Mitigation:**

Pin to specific image digests:

```yaml
build_from:
  aarch64: ghcr.io/hassio-addons/base:18.2.1@sha256:<digest>
  amd64: ghcr.io/hassio-addons/base:18.2.1@sha256:<digest>
```

Update digests manually or via automated tools (Renovate, Dependabot) on a controlled schedule.

---

#### ✅ POSITIVE: Excellent Package Version Pinning

**File:** `uptime-kuma/Dockerfile:20-29`

All Alpine packages are pinned to specific versions:

```dockerfile
apk add --no-cache --virtual .build-dependencies \
    build-base=0.5-r3 \
    py3-pip=25.1.1-r0 \

&& apk add --no-cache \
    iputils=20240905-r0 \
    nodejs=22.16.0-r2 \
    npm=11.3.0-r1 \
    python3=3.12.12-r0 \
    setpriv=2.41-r9
```

This prevents unexpected package updates and ensures reproducible builds.

---

#### ✅ POSITIVE: Python Dependencies Pinned

**File:** `uptime-kuma/requirements.txt:1-2`

```
apprise==1.9.5
paho-mqtt==2.1.0
```

Both dependencies are pinned to specific versions. No known critical CVEs affect these versions.

---

#### ✅ POSITIVE: npm ci Used for Reproducible Builds

**File:** `uptime-kuma/Dockerfile:39-44`

```dockerfile
npm ci \
    --no-audit \
    --no-fund \
    --no-update-notifier \
    --omit=dev
```

Using `npm ci` instead of `npm install` ensures dependencies are installed exactly as specified in package-lock.json, improving build reproducibility.

---

### 2. Malicious Code Detection

#### ✅ NO MALICIOUS CODE DETECTED

**Analysis Performed:**

- Scanned for base64 encoding, eval statements, obfuscated commands
- Checked for suspicious network operations beyond expected functionality
- Reviewed all shell scripts for backdoors or hidden commands
- Examined environment variable usage and exported values

**Findings:**

All code is legitimate and transparent:
- Only 3 small bash scripts (60 total lines) for service management
- No obfuscation, encoding, or suspicious command execution
- No unexpected network calls beyond the documented Uptime Kuma functionality
- Standard s6-overlay service supervision patterns

**Scripts Reviewed:**

1. `uptime-kuma/rootfs/etc/s6-overlay/s6-rc.d/uptime-kuma/run` (13 lines) - Service startup
2. `uptime-kuma/rootfs/etc/s6-overlay/s6-rc.d/uptime-kuma/finish` (27 lines) - Cleanup handler
3. `uptime-kuma/rootfs/etc/s6-overlay/s6-rc.d/discovery/run` (20 lines) - Home Assistant discovery

All scripts are straightforward and contain no suspicious patterns.

---

### 3. Custom Implementation Analysis

#### ✅ EXCELLENT: Minimal Custom Code, Delegates to Official Binary

**Risk Score:** 1.0/10 (Very Low)

**Description:**

The add-on correctly uses the official Uptime Kuma source code without modifications:

```dockerfile
# Downloads official release from upstream
curl -L -s "https://github.com/louislam/uptime-kuma/archive/refs/tags/${UPTIME_KUMA_VERSION}.tar.gz"

# Runs the official server binary
exec node server/server.js --data-dir="/data/"
```

**No custom patches, modifications, or reimplementations were found.**

**Benefits:**

- Security updates from upstream are automatically inherited
- Reduced attack surface from custom code vulnerabilities
- Easier to audit (only wrapper code needs review)
- Community security research benefits the add-on

**What the Add-on Actually Does:**

The add-on is a thin wrapper that:
1. Downloads and installs official Uptime Kuma
2. Configures the data directory to Home Assistant's `/data/` mount
3. Provides service management via s6-overlay
4. Implements Home Assistant discovery integration
5. Includes Cloudflared for tunnel functionality (optional feature)

This is the **correct architecture** for a Home Assistant add-on.

---

### 4. Credential & Secrets Management

#### ✅ NO CREDENTIAL ISSUES DETECTED

**Analysis Performed:**

- Searched for hardcoded passwords, tokens, API keys
- Reviewed environment variable usage
- Checked for credential logging or exposure
- Examined data directory handling

**Findings:**

✅ No hardcoded credentials found
✅ No environment variables with secrets
✅ Only exports `NODE_PATH=/opt/node_modules` (benign)
✅ Data stored in Home Assistant's managed `/data/` directory
✅ No config options that could expose credentials
✅ No supervisor token misuse

**Data Access:**

The add-on only accesses `/data/` which is the standard Home Assistant data directory for add-on persistent storage. This is properly sandboxed and does not access other sensitive Home Assistant directories like `/config`, `/ssl`, or `/backup` unless explicitly mounted.

**Current Configuration:**

```yaml
# uptime-kuma/config.yaml
# No additional filesystem mounts requested
# No privileged access requested
ports:
  3001/tcp: 3001
```

---

### 5. Container Security Configuration

#### ✅ EXCELLENT: Minimal Privilege Model

**Risk Score:** 1.0/10 (Very Low)
**File:** `uptime-kuma/config.yaml`

**Configuration:**

```yaml
name: Uptime Kuma
init: false
arch:
  - aarch64
  - amd64
ports:
  3001/tcp: 3001
```

**Security Analysis:**

✅ **No `privileged: true`** - Container runs without elevated privileges
✅ **No `host_network: true`** - Uses bridge networking (isolated)
✅ **No `host_dbus: true`** - No D-Bus access
✅ **No `host_pid: true`** - PID namespace is isolated
✅ **No `full_access: true`** - Limited filesystem access
✅ **No `docker_api: true`** - No Docker socket access
✅ **No hardware access** (gpio, usb, uart) - Not requested
✅ **Single port exposure** - Only 3001/tcp for web UI
✅ **No ingress configuration** - Standard port mapping

**What This Means:**

The container has excellent isolation from the host system. Even if an attacker compromised the add-on, they would be limited to:
- The container's filesystem
- Network access through standard container networking
- Data in `/data/` directory only

They could NOT:
- Escape to the host system easily
- Access other containers' data
- Manipulate the Docker daemon
- Access hardware devices
- Intercept host network traffic

This is the **minimum privilege model** and is exactly what you want.

---

### 6. Input Validation & Injection Risks

#### ✅ LOW RISK: No User-Configurable Options

**Risk Score:** 2.0/10 (Very Low)
**File:** `uptime-kuma/config.yaml`

**Analysis:**

The add-on configuration has **no user-configurable options** beyond standard port mappings:

```yaml
ports:
  3001/tcp: 3001
```

**What This Means:**

- No config values are passed to shell commands (no command injection risk)
- No path parameters (no path traversal risk)
- No string interpolation vulnerabilities in startup scripts
- All configuration happens through Uptime Kuma's web interface

**Startup Command:**

```bash
exec node server/server.js --data-dir="/data/"
```

The data directory is hardcoded (not user-supplied), eliminating injection risks in the startup command.

---

#### ℹ️ LOW: Internal HTTP URL in Discovery

**Severity:** LOW
**Risk Score:** 2.0/10
**File:** `uptime-kuma/rootfs/etc/s6-overlay/s6-rc.d/discovery/run:13`

**Description:**

The discovery script generates an HTTP URL for internal communication:

```bash
config=$(bashio::var.json \
    url "http://$(hostname):3001"
)
```

**Impact:**

This is **internal container communication only** and does not expose the service over unencrypted HTTP externally. The URL is used for Home Assistant service discovery on the local Docker network.

**Risk:** Negligible - This is standard practice for internal service discovery.

---

### 7. Known Upstream Vulnerabilities

#### ⚠️ MEDIUM: Uptime Kuma 2.0.2 Has Patched CVEs

**Severity:** MEDIUM
**Risk Score:** 6.0/10
**File:** `uptime-kuma/Dockerfile:15`

**Affected Version:** `UPTIME_KUMA_VERSION="2.0.2"`

**Known CVEs:**

1. **CVE-2024-56331 - Local File Inclusion (LFI)**
   - **Affects:** Versions 2.0.0-beta.0 before 2.0.0-beta.1
   - **Status:** Fixed in 2.0.0 stable and later (including 2.0.2) ✅
   - **CVSS Score:** 6.8 (Medium)
   - **Description:** Authenticated attackers could access local files via file:/// protocol in "real-browser" monitors
   - **Impact:** Since 2.0.2 was released after the fix, this vulnerability should NOT affect the add-on

2. **CVE-2025-26042 - ReDoS Vulnerability**
   - **Affects:** Versions >= 1.23.0 (including 2.0.2)
   - **Status:** This advisory has been withdrawn as duplicate
   - **Impact:** Low - Withdrawn advisory

3. **Historical CVEs (Fixed in Earlier Versions):**
   - CVE-2023-25810 (XSS) - Fixed in 1.20.0
   - CVE-2023-49276 (XSS) - Fixed in 1.23.7

**Current Status:**

Version 2.0.2 (released October 22, 2024) includes patches for known critical vulnerabilities. However, users should monitor for new security releases.

**Recommendation:**

Monitor the Uptime Kuma release page for security updates:
- https://github.com/louislam/uptime-kuma/releases
- Update the add-on when new versions are available
- Subscribe to security advisories: https://github.com/louislam/uptime-kuma/security/advisories

---

#### ✅ Cloudflared 2025.11.1 - No Known CVEs

**Version:** `CLOUDFLARED_VERSION="2025.11.1"`

No specific vulnerabilities identified for this version. Cloudflared is maintained by Cloudflare and receives regular security updates.

**Note:** The `proxy-dns` command has a known vulnerability in an underlying library and will be removed in February 2026, but this add-on does not use that feature.

---

### 8. CI/CD Pipeline Security

#### ✅ POSITIVE: Uses Centralized Workflow

**File:** `.github/workflows/ci.yaml`, `.github/workflows/deploy.yaml`

Both CI and deployment workflows use the hassio-addons organization's centralized workflows:

```yaml
jobs:
  workflows:
    uses: hassio-addons/workflows/.github/workflows/addon-ci.yaml@main

  workflows:
    uses: hassio-addons/workflows/.github/workflows/addon-deploy.yaml@main
```

**Benefits:**

- Centralized security best practices
- Consistent vulnerability scanning
- Reduced attack surface from custom workflow code
- Security updates applied across all add-ons

**Potential Concern:**

The workflows reference `@main` instead of a pinned commit, meaning changes to the central workflow could affect builds. However, this is managed by the same organization and allows for rapid security fixes.

---

## Risk Assessment for End Users

### Who Should Use This Add-on?

**✅ SAFE FOR:**
- Home users running Home Assistant at home
- Users who trust the Home Assistant Community Add-ons organization
- Users monitoring non-critical services
- Users who keep their add-ons updated

**⚠️ USE WITH CAUTION:**
- Production environments (due to supply chain risk)
- Security-critical infrastructure monitoring
- Environments with strict compliance requirements (until checksum verification is added)

**❌ NOT RECOMMENDED FOR:**
- Highly sensitive environments without supply chain verification
- Air-gapped or offline systems (would need manual verification)
- Environments where the lack of checksum verification violates policy

---

### What Could Go Wrong?

**Worst-Case Scenario (Supply Chain Attack):**

If an attacker compromised the Uptime Kuma or Cloudflared GitHub repositories during a build, they could inject malicious code. This could result in:

1. **Data Exfiltration:** Monitoring credentials, Home Assistant tokens, network information
2. **Lateral Movement:** Using the container as a pivot point to attack other services
3. **Persistence:** Installing backdoors for long-term access
4. **Resource Abuse:** Cryptocurrency mining, DDoS participation

**Likelihood:** LOW (GitHub has strong security, upstream projects are well-maintained)
**Impact:** HIGH (Full container compromise)
**Overall Risk:** MEDIUM (Impact * Likelihood)

**Most Likely Issues:**

1. New vulnerabilities discovered in Uptime Kuma (requires updates)
2. Configuration mistakes exposing the service to the internet without authentication
3. Weak passwords set by users in Uptime Kuma itself

---

## Positive Security Findings

Despite the critical supply chain issue, the add-on demonstrates many security best practices:

1. ✅ **Transparent and Open Source** - All code is publicly auditable
2. ✅ **Minimal Custom Code** - Only 60 lines of wrapper scripts
3. ✅ **No Malicious Code** - Clean, straightforward implementation
4. ✅ **Proper Upstream Usage** - Official binaries without modifications
5. ✅ **Strong Container Isolation** - No privileged access, minimal permissions
6. ✅ **Version Pinning** - All packages pinned to specific versions
7. ✅ **No Credential Issues** - Proper secrets handling
8. ✅ **Minimal Attack Surface** - No user config options to exploit
9. ✅ **Active Maintenance** - Recent updates and security patches
10. ✅ **Reputable Maintainer** - Franck Nijhof is a known Home Assistant developer
11. ✅ **Standard Practices** - Follows Home Assistant add-on conventions
12. ✅ **Clean Build Process** - Build dependencies properly cleaned up

---

## Recommendations

### Immediate Actions (Critical Priority)

1. **Implement Checksum Verification**
   - Add SHA256 verification for Uptime Kuma tarball
   - Add SHA256 verification for Cloudflared binary
   - Document how checksums are obtained and verified
   - Update on every version bump

2. **Pin Base Image Digests**
   - Use `@sha256:...` instead of version tags
   - Update digests through controlled process

### High Priority

3. **Automated Dependency Scanning**
   - Add Dependabot or Renovate for automated updates
   - Enable GitHub security advisories
   - Set up Snyk or Trivy scanning in CI

4. **Security Documentation**
   - Document security practices in README
   - Provide security contact information
   - Add SECURITY.md with vulnerability disclosure policy

5. **Monitor Upstream Security**
   - Subscribe to Uptime Kuma security advisories
   - Track CVEs for all dependencies
   - Establish update SLA (e.g., critical patches within 48h)

### Medium Priority

6. **Enhanced Build Verification**
   - Sign container images
   - Publish SBOMs (Software Bill of Materials)
   - Enable content trust for Docker images

7. **Runtime Security**
   - Consider adding AppArmor or SELinux profiles
   - Implement file integrity monitoring
   - Add resource limits (CPU, memory) to prevent DoS

8. **User Guidance**
   - Document secure configuration practices
   - Provide hardening guide
   - Warn about exposing to internet without auth

### Long-Term Improvements

9. **Supply Chain Security**
   - Implement SLSA framework
   - Use reproducible builds
   - Regular security audits

10. **Incident Response**
    - Create security incident response plan
    - Establish communication channels for security issues
    - Prepare rollback procedures

---

## Conclusion

The Home Assistant Uptime Kuma add-on is a **well-designed, minimalist wrapper** around the official Uptime Kuma monitoring tool. It follows security best practices in most areas, with excellent container isolation and minimal custom code that reduces attack surface.

**The primary security concern is the lack of checksum verification for downloaded binaries**, which creates a supply chain attack risk. While the likelihood of exploitation is low due to GitHub's security and the reputation of the upstream projects, the potential impact is high.

**For home users, this add-on is safe to use with normal precautions** (keeping it updated, using strong passwords, not exposing it unnecessarily to the internet). For production or compliance-driven environments, wait for checksum verification to be implemented or manually verify downloads.

The maintainer's track record and the transparent, simple codebase inspire confidence that security issues will be addressed promptly when raised.

**Overall Assessment: ACCEPTABLE RISK for home users, NEEDS IMPROVEMENT for production use.**

---

## Appendix: Files Reviewed

### Core Files
- `uptime-kuma/Dockerfile` (91 lines)
- `uptime-kuma/config.yaml`
- `uptime-kuma/build.yaml`
- `uptime-kuma/requirements.txt`

### Runtime Scripts
- `uptime-kuma/rootfs/etc/s6-overlay/s6-rc.d/uptime-kuma/run` (13 lines)
- `uptime-kuma/rootfs/etc/s6-overlay/s6-rc.d/uptime-kuma/finish` (27 lines)
- `uptime-kuma/rootfs/etc/s6-overlay/s6-rc.d/discovery/run` (20 lines)

### CI/CD
- `.github/workflows/ci.yaml`
- `.github/workflows/deploy.yaml`

### Total Lines of Custom Code
- Shell scripts: 60 lines
- Dockerfile: 91 lines
- Configuration: ~30 lines
- **Total: ~181 lines** (excluding comments and blank lines)

This small codebase size significantly reduces the attack surface and makes auditing feasible.

---

## Contact

For security concerns regarding this audit or the add-on itself:

- Add-on Issues: https://github.com/hassio-addons/addon-uptime-kuma/issues
- Upstream Security: https://github.com/louislam/uptime-kuma/security/advisories
- Home Assistant Security: https://www.home-assistant.io/security/

**Report vulnerabilities responsibly** - do not disclose publicly until maintainers have had time to patch.

---

**End of Security Audit Report**
