# 🛠️ Fast Fixes: Common Security Findings

This page provides quick fixes for the most common security findings detected by our DevSecOps scanners and managed through DefectDojo.

If you see a finding under the `Found by` column in DefectDojo, use this guide to quickly find a solution based on the scanner name.

---

## 🧪 Anchore Grype (Outdated Dependencies)

**Common Finding:** Vulnerable packages due to known CVEs or GitHub Security Advisories (GHSA).

### ✅ Quick Fix
- Upgrade the vulnerable dependency to the **latest patched version**.
- Use your package manager (`npm`, `pip`, `go`, etc.) to update:

  ```bash
  npm install package@latest
  pip install --upgrade package
  go get -u module
  ```

- If the upgrade breaks your code or CI, contact the AppSec team.

---

## 🛡️ KICS Scan (Infrastructure as Code)

### 🔐 Last User is `root`  
**Target:** Dockerfile  
**Problem:** Running as root increases container attack surface.

**✅ Fix:**
```dockerfile
FROM alpine:2.6
USER root
RUN npm install
USER appuser  # Switch to non-root user after privileged commands
```

---

### 🔒 No New Privileges Not Set  
**Target:** Docker Compose or Kubernetes YAML

**✅ Fix:**
```yaml
security_opt:
  - no-new-privileges:true
```

---

### 👤 Missing USER Instruction  
**Target:** Dockerfile  
**Problem:** Containers should run as a non-root user.

**✅ Fix:**
```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
RUN chown -R appuser:appgroup /app
USER appuser
```

⚠️ Place this **after** commands needing elevated privileges (e.g., installs).

---

### ⛔ Privilege Escalation Allowed  
**Target:** Kubernetes Deployment YAML

**✅ Fix:**
```yaml
securityContext:
  allowPrivilegeEscalation: false
```

---

### 📂 Volume Mount with Write Access  
**Target:** Kubernetes Deployment YAML

**✅ Fix:**
```yaml
volumeMounts:
  - name: config
    mountPath: /etc/config
    readOnly: true
```

---

## 🔑 Gitleaks Scan (Secrets Detection)

### ❗ What Is a Secret?
Any hardcoded credential: password, API key, token, etc.

---

### ✅ Fix
- Remove the hardcoded secret from your code immediately.
- Use a **Vault** service for storing and accessing secrets securely.

[Learn more about Vault →](#) <!-- Update with actual link -->

---

### ⚠️ Skipping False Positives
If you're **sure** the secret is safe and unused in production:

Use **inline exclusion**:
```python
password = "dummy"  # gitleaks:allow
```

```go
const token = "ghp_fakeToken" // gitleaks:allow
```

```java
private static final String API_KEY = "sk_test_123"; // gitleaks:allow
```

⚠️ Only works for **inline** secrets — not full code blocks.

---

## 🧠 Semgrep Scan (Static Application Security Testing)

### 💥 SQL Injection (SQLi)
**✅ Fix:**
Use parameterized queries or prepared statements:

```go
db.Query("SELECT * FROM users WHERE id = ?", userID)
```

---

### 🛣️ Path Traversal  
**✅ Fix:**
- Sanitize user input paths.
- Use secure APIs to resolve paths safely.

---

### ⚙️ Remote Code Execution (RCE)  
**✅ Fix:**
- Never pass raw user input to `exec`, `eval`, or similar functions.
- Validate and sanitize all external input.

---

### 🔐 Principle of Least Privilege
Ensure apps use database or OS users with minimal permissions (e.g., no DROP, ALTER).

---

### 🛑 Skipping False Positives
Use inline `nosemgrep` comments if you're confident the finding is safe:

```go
exec.Command("date") // nosemgrep
```

```ts
paymentWindow.document.body.innerHTML = t('loading...') // nosemgrep
```

⚠️ Only works for **inline skipping** — avoid overuse.

---

## 📘 References

- [DefectDojo Documentation](https://defectdojo.github.io/)
- [KICS Docs](https://docs.kics.io)
- [GitLeaks GitHub](https://github.com/gitleaks/gitleaks)
- [Semgrep Rules](https://semgrep.dev/r)
