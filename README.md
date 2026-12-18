# DevSecOps Pipeline Template

A reusable GitHub Actions pipeline that adds security gates to a Python service: static analysis, secret scanning, dependency scanning, infrastructure-as-code scanning, container scanning, and dynamic application testing. Scanner findings appear in the GitHub Security tab, the ZAP report is saved as a build artifact, and a single required check blocks merges that fail. Every action is pinned to a commit hash, and Dependabot keeps actions, Python packages and the base image current through pull requests that must pass the same gate.

The repository also holds the security work around the pipeline: a STRIDE threat model, a secure code review with a custom Semgrep rule, and a Burp Suite test of a broken access control flaw.

> Demo project built on a sample app. It contains no employer code, configuration, or data.

## What it does

| Stage | Tool | Catches |
|---|---|---|
| SAST | CodeQL | Insecure code patterns |
| Secrets | Gitleaks | Credentials committed to the repo |
| SCA | pip-audit | Known-vulnerable Python dependencies |
| IaC | Checkov | Terraform misconfigurations |
| Container | Trivy | HIGH/CRITICAL image vulnerabilities |
| SBOM | Syft | Produces an SPDX inventory of every package in the image, saved as a build artifact |
| DAST | OWASP ZAP | Missing security headers and other runtime weaknesses in the running app |
| Gate | `security-gate` job | Blocks merging unless every stage passes |

```
push / pull request
   |
   +--> CodeQL -------+
   +--> Gitleaks -----+
   +--> pip-audit ----+--> Security gate --> merge allowed
   +--> Checkov ------+
   +--> Trivy --------+
   +--> Syft (SBOM) --+
   +--> OWASP ZAP ----+
```

## Repository layout

```
.github/workflows/security.yml   the pipeline (all actions pinned to commit SHAs)
.github/dependabot.yml           weekly updates for actions, pip packages and the base image
app/                             sample Flask app (with security headers), Dockerfile, requirements
terraform/main.tf                demo S3 + KMS infrastructure (scanned, never deployed)
semgrep/                         custom Semgrep rule for broken access control, with test cases
docs/THREAT_MODEL.md             STRIDE threat model of the app, pipeline and repository
docs/CODE_REVIEW.md              secure code review of a deliberate access control flaw
docs/BURP_FINDINGS.md            Burp Suite test of the same flaw, from discovery to retest
docs/DEMO.md                     steps to trigger failing checks on purpose
```

## Security work beyond the pipeline

| Document | What it covers | Result |
|---|---|---|
| [Threat model](docs/THREAT_MODEL.md) | Assets, actors, trust boundaries, a data flow diagram, and 16 STRIDE threats with mitigations and residual risk | A prioritized action list. The top item, pinning actions and adding Dependabot, is now done (see Results, section 6) |
| [Secure code review](docs/CODE_REVIEW.md) | An insecure direct object reference (CWE-639, OWASP A01) added on a practice branch, how to spot it in review, and the fix | A custom rule, [`semgrep/flask-authz.yaml`](semgrep/flask-authz.yaml), that flags the flaw. Its tests pass, and it reports 1 finding on the vulnerable app and 0 on the fixed one |
| [Burp Suite findings](docs/BURP_FINDINGS.md) | Manual testing of the same flaw with Burp Proxy and Repeater against the app running locally in Docker | Proved one user could read another's record (200), then retested the fix (403) |

The vulnerable endpoint lives only on a practice branch, [`demo/vulnerable-endpoint`](https://github.com/Kmorton0/devsecops-pipeline-template/tree/demo/vulnerable-endpoint), that is never merged, runs only on my machine and in CI, and uses fake data.

## Branch protection

`main` is protected by a repository ruleset that requires the **Security gate** status check. Changes go through pull requests, and the merge button stays disabled until every stage passes. Pull request #1 ran all checks (five scanner jobs, three code-scanning results, and the gate) before merging; the ZAP stage was added later in its own pull request.

## Results

Real findings the pipeline caught while I was building it, and what I did about each:

### 1. Vulnerable dependency (SCA)
pip-audit flagged **Flask 3.0.3** with a known vulnerability (fixed in 3.1.3). I upgraded the pin, and the Trivy report later confirmed every Python package in the image shows **0 vulnerabilities**.

### 2. Infrastructure misconfigurations (IaC)
Checkov reported **5 failed checks** on the first version of the S3 bucket. Triage:

| Check | Decision |
|---|---|
| Encryption with KMS | **Fixed:** added a KMS key with rotation and a key policy |
| Access logging | **Fixed:** added a log bucket and logging configuration |
| Lifecycle configuration | **Fixed:** added expiration and cleanup rules |
| Event notifications | **Skipped:** not needed for a demo bucket (reason documented in code) |
| Cross-region replication | **Skipped:** out of scope for a demo bucket (reason documented in code) |

Skips use `checkov:skip` comments with a written justification, so every exception is reviewable. The log bucket also skips self-logging to avoid a logging loop.

### 3. Container vulnerabilities (Trivy)
Trivy found **49 HIGH findings** in the Debian 13.7 base image, all in OS packages, none in Python code. Most were the same few CVEs repeated across packages (for example, util-linux issues listed under eight packages), and most had **no vendor fix available yet** (status `affected` or `fix_deferred`). Triage:

- Added `apt-get upgrade` to the Dockerfile to pick up available patches (the readable report still lists everything unfixed).
- Configured the gate with `ignore-unfixed: true`, so builds fail on vulnerabilities that **can** be patched rather than on ones nobody can fix yet.
- Kept a separate readable report step that prints **all** HIGH/CRITICAL findings, so nothing is hidden.

### 4. Code scanning dashboard
After the fixes, GitHub's Code scanning page showed **200 closed alerts** from earlier runs and **5 open** ones. The 5 open alerts were Checkov's reports of the checks I deliberately skipped (above). I dismissed each as **Won't fix** with a written reason, so the dashboard now records the same decision as the `checkov:skip` comments. CodeQL and Trivy had no open alerts.

### 5. Dynamic testing (DAST)
The pipeline builds the container, starts it on a private Docker network, and runs a **ZAP baseline scan** (ZAP 2.17.0) against it. The baseline scan is passive: it crawls the app and inspects responses without sending attack payloads. The first scan reported **6 warnings, 0 failures, 62 passes**, all missing HTTP security headers:

| ZAP finding | Resolution |
|---|---|
| Missing Anti-clickjacking Header | **Fixed:** `X-Frame-Options` and CSP `frame-ancestors` |
| X-Content-Type-Options Header Missing | **Fixed:** `X-Content-Type-Options: nosniff` |
| Content Security Policy (CSP) Header Not Set | **Fixed:** restrictive `Content-Security-Policy` |
| Permissions Policy Header Not Set | **Fixed:** `Permissions-Policy` |
| Cross-Origin-Embedder-Policy Missing or Invalid | **Fixed:** COEP, COOP, and CORP headers |
| Storable and Cacheable Content | **Fixed, then reclassified:** `Cache-Control: no-store` stops caching, but ZAP then reports the response as "Non-Storable Content" (informational). That is the intended behavior, so rule 10049 is set to INFO with a documented reason |

After the fixes the scan reports **0 warnings, 0 failures, 67 passes, and 1 informational note**. The headers are set for every response in one `after_request` hook in `app/app.py`, including 404 pages.

### 6. Supply chain hardening
The threat model rated *"a third-party action referenced by a version tag is moved to malicious code"* as an open risk, and this project had already met the problem: the `trivy-action` release notes describe a previously compromised release. I closed it in four steps:

- **Pinned every action to a full 40-character commit hash**, with the version kept in a comment. For actions that use annotated tags (CodeQL and Trivy), I used the commit the tag points to, not the tag object's own hash.
- **Added Dependabot** for GitHub Actions, pip and the Docker base image. Action updates are grouped into one pull request, and every update runs the full pipeline before it can merge.
- **Added an SBOM.** A Syft job builds the image and writes an SPDX JSON inventory of every OS and Python package in it, saved as the `sbom.spdx.json` build artifact on every run. When a new CVE is published, the SBOM answers "are we affected?" without rebuilding anything.
- **Upgraded the scanner itself.** The Trivy action shipped Trivy 0.70.0, so I set it to 0.76.2 for a current vulnerability database.

Dependabot's first pull request proposed moving the base image from Python 3.12 to 3.15, and the **gate blocked it**. Trivy found 5 fixable HIGH vulnerabilities that weren't in my dependencies at all. They were in copies of msgpack, urllib3 and setuptools that are bundled inside pip, which Trivy found by reading the SBOM that pip ships with. Upgrading those packages wouldn't help, because pip uses its own copies. pip is only needed at build time, so I **removed it from the runtime image**. That cleared all 5 findings and shrank the attack surface. The Python 3.15 upgrade then passed, and the SCA job moved to 3.15 so pip-audit checks the same Python version the image runs.

### Screenshots

![Passing pipeline run](docs/images/passing-run.png)
*A passing run from before the DAST stage was added: all five scanners finish green and the Security gate unlocks merging.*

![Failing pull request blocked by the gate](docs/images/failing-pr.png)
*A pull request with a deliberate misconfiguration: Checkov fails, the Security gate does not pass, and the merge button is disabled.*

![ZAP scan before the fix](docs/images/zap-before.png)
*First ZAP baseline scan: 6 warnings for missing security headers, 62 rules passed.*

![ZAP scan after the fix](docs/images/zap-after.png)
*After adding security headers: 0 warnings, 67 rules passed, and one informational note about non-cacheable responses.*

![Code scanning dashboard](docs/images/code-scanning.png)
*The Code scanning dashboard after the fixes: 200 earlier alerts closed, and the deliberately skipped checks dismissed with written reasons.*

![Dependabot monitoring three ecosystems](docs/images/dependabot.png)
*Dependabot watching the workflow's pinned actions, `app/requirements.txt`, and the base image in `app/Dockerfile`.*

![SBOM saved as a build artifact](docs/images/sbom-artifact.png)
*The Syft job's SPDX SBOM (`sbom.spdx.json`) saved as a build artifact on every run.*

## Using it in your own repo

1. Copy `.github/workflows/security.yml` into your repository.
2. Adjust the paths (`app/`, `terraform/`) and the CodeQL language.
3. Enable code scanning under *Settings > Advanced Security* so SARIF results appear in the Security tab.
4. Run the pipeline once so the **Security gate** check exists.
5. Under *Settings > Rules > Rulesets*, create a branch ruleset for the default branch that requires the **Security gate** check.
6. The `dast-zap` job assumes the app listens on port 8080 and answers `/health`. Change those in the job if yours differs.

## Design decisions

- **Fail closed, but on actionable findings.** Trivy blocks on fixable HIGH/CRITICAL vulnerabilities; unfixed ones stay visible in the report.
- **Pin by hash, update by pull request.** Tags can be moved, and hashes can't. Dependabot updates the hash and its version comment together, so pinning doesn't leave versions stale.
- **Least privilege.** Workflow permissions are read-only except `security-events: write` for uploading SARIF and `pull-requests: read`.
- **One required check.** A single gate job keeps branch protection simple as scanners are added or swapped.
- **Documented exceptions.** Every skipped check carries a written reason.
- **Strict DAST gate.** ZAP runs without `-I`, so any warning fails the build. The tradeoff is that a ZAP update adding new rules could fail the pipeline without a code change; if that becomes noisy, the gate can move to a rules file that fails only on chosen rules.

## Lessons learned

- Action versions need checking. A pinned `trivy-action` tag I started with no longer existed, and the project's release notes mention a previously compromised release. Tags can move, so I now pin every action to a commit SHA (Results, section 6).
- Know where a finding actually lives. Trivy's Python findings on the 3.15 image weren't in my dependencies but in libraries bundled inside pip. The fix was removing pip from the runtime image, not upgrading packages.
- Edit from the latest `main`. Replacing the whole workflow file with a copy prepared before a Dependabot merge quietly rolled back seven action upgrades. Each change should start from the current file, and the diff should be read before merging.
- Scanner output needs triage. 49 findings turned out to be about a dozen distinct CVEs, most without fixes.
- Some scanner rules alert no matter what you do. ZAP's cache rule reports a response as cacheable or as non-storable, so the right answer was to downgrade it with a written reason rather than weaken the header.
- SARIF output ignores severity filters unless told otherwise (`limit-severities-for-sarif`), which can make a gate fail on findings you never meant to block on.

## Roadmap

- [x] Pin all actions to commit SHAs
- [x] Add Dependabot for actions, pip and the base image
- [x] Add SBOM generation (Syft)
- [ ] Sign the container image (Cosign)
- [x] Add a DAST stage with OWASP ZAP against the running container
- [ ] Extend DAST to an authenticated or active scan against a richer app
- [ ] Move to a minimal or distroless base image to shrink the OS attack surface
- [ ] Run the custom Semgrep rule in CI
- [ ] Move workflow permissions to the job level
- [ ] Publish as a reusable workflow (`workflow_call`)
- [ ] Add a scheduled run to catch newly published CVEs
