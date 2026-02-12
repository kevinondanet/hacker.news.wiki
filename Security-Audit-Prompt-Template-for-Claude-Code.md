# Security Audit Prompt Template for Claude Code

A reusable prompt template for running multi-agent static security audits on any Python project using Claude Code with Opus 4.6.

---

## Quick Start

### Option 1: Fully Automated (No Setup)

Paste this into Claude Code:

```text
Perform a security audit of this codebase. First explore the project to understand
what it does, then create a team of agents to audit different areas in parallel.
Use the audit prompt template at docs/security-audit-prompt.md for each agent.
Consolidate all findings into docs/security-audit-report.md when done.
```

### Option 2: With Security Context (Recommended)

**Step 1** — Generate a security context document:

```text
Read this codebase and create docs/security-context.md documenting:
- Tech stack (language, framework, dependencies, build system)
- Trust boundaries (user input, external APIs, file I/O, IPC, auth model)
- Known sensitive areas (crypto, auth, file access, exec, deserialization)
- Previous audit notes (if any)
```

**Step 2** — Run the audit:

```text
Read docs/security-context.md, then perform a security audit using a team of agents.
Assign focus areas based on the trust boundaries and sensitive areas identified.
Use the audit prompt template at docs/security-audit-prompt.md for each agent.
Consolidate all findings into docs/security-audit-report.md when done.
```

### Option 3: Targeted Audit (Specific Area)

```text
Perform a security audit focused on [authentication / file handling / API input
validation / deserialization / etc.] in this codebase. Use the audit prompt template
at docs/security-audit-prompt.md. Write findings to docs/security-audit-report.md.
```

---

## Agent Roster

The audit team consists of **8 specialized agents**, each with a distinct focus area. For smaller projects, the team lead may combine related agents (e.g., merge agents 7 and 8). For larger projects or monorepos, the team lead may split an agent's scope further.

### Agent 1: `injection-auditor` — Input Validation & Injection

**Focus:** All paths where untrusted input reaches dangerous operations.

**What to look for:**
- SQL injection (raw queries, string formatting into ORM calls, `cursor.execute()` with `%` formatting)
- Command injection (`subprocess` with `shell=True`, `os.system()`, `os.popen()`, backtick equivalents)
- Server-side template injection (Jinja2 `from_string()`, Mako, string `.format()` on user input)
- LDAP injection, XPath injection, header injection (`\r\n` in HTTP headers)
- Path traversal in user-facing inputs (`../`, encoded variants, null bytes)
- ORM-level injection (Django `extra()`, `raw()`, SQLAlchemy `text()`)

**Grep seeds:**

```text
subprocess, os.system, os.popen, Popen, shell=True, cursor.execute,
.format(, f".*{, from_string, Template(, eval(, exec(, compile(,
.raw(, .extra(, text(, system(, popen
```

---

### Agent 2: `auth-auditor` — Authentication & Authorization

**Focus:** Identity, access control, and session management.

**What to look for:**
- Hardcoded credentials, default passwords, bypass tokens
- Missing authentication on endpoints (compare route definitions to middleware)
- Broken authorization (horizontal/vertical privilege escalation, IDOR)
- Session fixation, session not invalidated on logout/password change
- JWT issues (algorithm confusion, missing expiry, `none` algorithm, secret in code)
- Password storage (plaintext, weak hashing like MD5/SHA1, missing salt)
- OAuth/OIDC misconfigurations (missing state parameter, open redirect in callback)
- API key handling (keys in URLs, logs, error messages, version control)

**Grep seeds:**

```text
password, secret, token, api_key, apikey, auth, login, session,
jwt, bearer, OAuth, credential, permission, role, is_admin,
@login_required, @permission_required, authenticate, authorize
```

---

### Agent 3: `code-exec-auditor` — Code Execution & Deserialization

**Focus:** Any path where data becomes executable code or objects.

**What to look for:**
- `exec()`, `eval()`, `compile()` with any external input
- `pickle.loads()`, `pickle.load()`, `shelve.open()`, `marshal.loads()`
- `yaml.load()` without `Loader=SafeLoader` (or `yaml.unsafe_load()`)
- `jsonpickle.decode()`, `dill.loads()`
- AST manipulation that misses executable nodes (decorators, annotations, defaults)
- Dynamic imports (`importlib.import_module()` with user input, `__import__()`)
- `subprocess` argument injection (even without `shell=True`, array injection via `--`)
- Jinja2 sandbox escapes, `__subclasses__()` chains
- `ctypes` usage, `cffi` with user-controlled parameters
- `exec()`/`eval()` with unrestricted `__builtins__`

**Grep seeds:**

```text
exec(, eval(, compile(, pickle, loads(, shelve, marshal, yaml.load,
jsonpickle, dill, __import__, importlib, from_string, __subclasses__,
__builtins__, ctypes, cffi, ast.parse, ast.literal_eval
```

---

### Agent 4: `file-path-auditor` — File & Path Handling

**Focus:** Filesystem operations that could read, write, or delete unintended files.

**What to look for:**
- Path traversal (user input in `open()`, `os.path.join()`, `pathlib` without validation)
- Missing canonicalization (`os.path.realpath()`, `Path.resolve()` not used before access checks)
- Symlink following (`os.open()` without `O_NOFOLLOW`, `Path.open()` follows symlinks by default)
- TOCTOU races (check-then-act patterns with `os.path.exists()` then `open()`)
- Insecure temp files (`tempfile.mktemp()` instead of `mkstemp()`/`NamedTemporaryFile`)
- Arbitrary file write via user-controlled filenames (upload handlers, log paths, export functions)
- Directory traversal in archive extraction (`zipfile`, `tarfile` without member name validation)
- File permission issues (`os.chmod()` with overly permissive modes, world-readable secrets)

**Grep seeds:**

```text
open(, os.path.join, pathlib, Path(, makedirs, mkdir, rmtree,
unlink, os.remove, shutil, zipfile, tarfile, extractall, chmod,
tempfile, mktemp, NamedTemporaryFile, os.walk, glob, scandir
```

---

### Agent 5: `crypto-secrets-auditor` — Cryptography & Secrets Management

**Focus:** Secret storage, cryptographic operations, and information leakage.

**What to look for:**
- Hardcoded API keys, passwords, tokens, connection strings in source code
- Secrets in environment variables without validation or rotation documentation
- Weak cryptographic algorithms (MD5, SHA1 for security, DES, RC4, ECB mode)
- Missing encryption for sensitive data at rest or in transit
- Insecure random (`random.random()` instead of `secrets` or `os.urandom()` for security)
- Key management issues (keys in code, predictable IVs, reused nonces)
- Logging or error messages that leak sensitive data (stack traces with credentials)
- `.env` files, config files, or fixtures with real credentials committed to VCS
- Certificate validation disabled (`verify=False` in requests/urllib3)

**Grep seeds:**

```text
password, secret, key, token, api_key, MD5, SHA1, DES, ECB, random,
os.urandom, secrets, hashlib, hmac, cryptography, Fernet, AES,
.env, dotenv, verify=False, INSECURE, credential, connection_string
```

---

### Agent 6: `web-auditor` — Web Application Security

**Focus:** HTTP-level vulnerabilities in web frameworks and APIs.

**What to look for:**
- CORS misconfigurations (`Access-Control-Allow-Origin: *`, reflecting origin without validation)
- CSRF protection missing or bypassable (exempt decorators, missing tokens on state-changing endpoints)
- SSRF (user-controlled URLs in `requests.get()`, `urllib.urlopen()`, webhook callbacks)
- Open redirects (user input in `redirect()`, `Location` header, `next=` parameter)
- Cookie security (missing `Secure`, `HttpOnly`, `SameSite` flags)
- Header injection (`\r\n` in user-controlled header values)
- Response splitting, clickjacking (missing `X-Frame-Options` / CSP)
- Rate limiting absent on sensitive endpoints (login, password reset, API)
- Debug mode enabled in production (`DEBUG=True`, verbose error pages, stack traces exposed)
- WebSocket security (missing origin check, no authentication)

**Grep seeds:**

```text
CORS, Access-Control, csrf, @csrf_exempt, redirect(, Location,
requests.get, requests.post, urllib, urlopen, cookie, set_cookie,
DEBUG, X-Frame-Options, Content-Security-Policy, rate_limit,
websocket, SocketIO, @app.route, @router
```

---

### Agent 7: `dependency-auditor` — Dependencies & Supply Chain

**Focus:** Third-party package risks and build pipeline security.

**What to look for:**
- Known CVEs in pinned dependency versions (cross-reference with `pip-audit` / `safety` databases)
- Unpinned or loosely pinned dependencies (`>=` without upper bounds in `pyproject.toml`/`setup.cfg`)
- Missing lock file or lock file not committed (`uv.lock`, `poetry.lock`, `Pipfile.lock`)
- Typosquatting risk (verify package names against PyPI — `python-dateutil` vs `dateutil`, etc.)
- Post-install scripts in dependencies (`setup.py` with `cmdclass`, custom build steps)
- Vendored dependencies that are outdated or modified
- `requirements.txt` generated without hashes
- CI/CD pipeline security (GitHub Actions with `pull_request_target`, unpinned action versions)
- Dockerfile issues (running as root, `ADD` from remote URLs, secrets in build layers)

**Grep seeds:**

```text
pyproject.toml, setup.cfg, setup.py, requirements, Pipfile,
Dockerfile, docker-compose, .github/workflows, pip install,
uv sync, poetry, cmdclass, entry_points, console_scripts
```

---

### Agent 8: `api-network-auditor` — API & Network Security

**Focus:** Network-exposed interfaces and inter-service communication.

**What to look for:**
- Unauthenticated API endpoints (missing auth middleware, public health/debug endpoints)
- Verbose error responses leaking internal state (stack traces, file paths, SQL queries)
- Missing TLS validation (`verify=False`, custom SSL contexts that skip verification)
- DNS rebinding (localhost-bound services without Host header validation)
- GraphQL introspection enabled in production, batching attacks, deeply nested queries
- gRPC reflection enabled, missing auth on gRPC services
- Server binding to `0.0.0.0` without documentation or warning
- Missing request size limits (large payload DoS)
- Information disclosure via headers (`Server`, `X-Powered-By`, framework version headers)
- Timing attacks on authentication (non-constant-time comparison)

**Grep seeds:**

```text
0.0.0.0, 127.0.0.1, bind, listen, host=, port=, verify=False,
ssl, TLS, certificate, @app.route, @router, endpoint, api,
graphql, introspection, grpc, health, debug, /admin, /metrics,
X-Powered-By, Server:, Content-Type, timeout, max_content_length
```

---

## Agent Prompt Template

Claude Code uses this template when spawning each audit agent. The `{PLACEHOLDERS}` are filled in automatically based on the project and assigned focus area.

````text
## Role
You are a security auditor performing a static code analysis. Your goal is to find
real, exploitable vulnerabilities — not style issues, not hypotheticals.

## Context
Read the project security context at `{SECURITY_CONTEXT_PATH}` if it exists.
If it doesn't exist, begin by exploring the project structure to understand:
- What the application does (web app, CLI tool, library, etc.)
- What frameworks and dependencies it uses
- Where trust boundaries exist (user input, external APIs, file I/O, IPC)
- What authentication/authorization model is in place (if any)

## Your Assigned Focus Area
{FOCUS_AREA_DESCRIPTION}

## Grep Seeds
Start your discovery by searching for these patterns, then follow the data flows:
{GREP_SEEDS}

## Methodology
1. **Discover attack surface** — Don't limit yourself to listed files. Use Grep
   and Glob to find all code relevant to your focus area. Start with the grep
   seeds above, then follow imports, callers, and data flows.
2. **Verify before reporting** — Read the actual code at the exact lines. Confirm
   the vulnerability exists as you describe it. Check for mitigations you may have
   missed (input validation, middleware, framework protections).
3. **Trace through callers** — For each finding, check who calls the vulnerable
   function and whether the caller sanitizes input before passing it in. Follow
   the data flow at least 2 levels up from the sink.
4. **Check dependencies** — If the vulnerability involves a framework or library,
   verify the framework doesn't already handle it (e.g., Django's ORM prevents
   SQL injection, React escapes JSX by default).
5. **Cross-reference** — If you find a sink (dangerous function), trace ALL paths
   that reach it, not just the first one. If you find a source (untrusted input),
   trace ALL sinks it reaches.

## Output Format
For each finding, provide exactly this structure:

### [ID]: [Title]
- **Severity:** Critical / High / Medium / Low / Informational
- **CVSS 3.1:** [Score] — `[Vector String]`
- **Location:** `[file:line_start-line_end]`
- **Description:** What the vulnerability is. Be precise.
- **Data Flow:** [untrusted input] → [intermediate steps] → [sensitive operation]
- **Proof of Concept:** Step-by-step scenario (description only, not a working exploit)
- **Mitigations Present:** What defenses exist (even if incomplete)
- **Recommended Fix:** Specific code change with example
- **Confidence:** High / Medium / Low (how certain are you this is exploitable?)

## Rules
- Only report findings with Confidence: Medium or higher.
- If you find a systemic issue (same bug pattern repeated), report it once with
  all affected locations listed — don't create separate findings for each instance.
- Do NOT report: missing best practices that aren't exploitable, TODO comments,
  code style issues, or hypothetical future vulnerabilities.
- DO distinguish between: vulnerabilities in the project's code vs. intentional
  behavior documented in the security context.
- If your focus area has no findings, say so explicitly — don't invent issues.
````

---

## Scaling Guide

| Project Size      | Recommended Agents | Strategy                                                        |
|-------------------|--------------------|-----------------------------------------------------------------|
| Small (<5k lines) | 3–4                | Combine related agents (e.g., merge 1+3, 5+8)                  |
| Medium (5–30k)    | 4–6                | Use agents 1–6, combine 7+8                                    |
| Large (30–100k)   | 6–8                | Use all 8 agents                                                |
| Monorepo (100k+)  | 8–12               | Split by service/package: each service gets its own sub-team    |

### Combining Agents for Smaller Projects

```text
# 4-agent configuration for a typical Django/Flask app
Agent A: injection-auditor + code-exec-auditor    (Agents 1+3)
Agent B: auth-auditor + web-auditor               (Agents 2+6)
Agent C: file-path-auditor + crypto-secrets-auditor (Agents 4+5)
Agent D: dependency-auditor + api-network-auditor  (Agents 7+8)
```

### Splitting Agents for Larger Projects

```text
# 12-agent configuration for a monorepo with 3 services
Agents 1–8: Core application service
Agent 9:    Payment service (auth + crypto focus)
Agent 10:   Worker service (deserialization + file handling focus)
Agent 11:   Shared libraries (injection + code exec focus)
Agent 12:   Infrastructure (CI/CD, Docker, deploy scripts)
```

---

## Customization

### Adjusting Severity Threshold

To only see high-severity findings, modify the prompt:

```text
Only report findings with CVSS >= 7.0 and Confidence: High.
```

### Adding Project-Specific Rules

Append to the Rules section:

```text
- This project intentionally [does X] — do not flag this as a vulnerability.
- The [component] is not exposed to untrusted users — score accordingly.
- Focus on findings that are exploitable without physical access to the server.
```

### Changing Output Format

Replace the Output Format section to match your needs (SARIF, CSV, JSON, etc.):

```text
Output findings as a JSON array where each object has: id, title, severity,
cvss_score, cvss_vector, file, line_start, line_end, description, poc, fix.
```

---

## What Gets Produced

After a full run, you'll have:

| File                             | Contents                                                             |
|----------------------------------|----------------------------------------------------------------------|
| `docs/security-context.md`       | Project-specific security context (optional, generated in Step 1)    |
| `docs/security-audit-report.md`  | Consolidated findings sorted by severity with remediation roadmap    |

---

## Tips

- **Start with the security context.** It prevents false positives by documenting intentional behavior and focuses agents on real trust boundaries.
- **Run iteratively.** After fixing P0/P1 findings, run the audit again to catch regressions or issues masked by the original bugs.
- **Review agent findings critically.** Agents may overstate severity or miss mitigations. Cross-reference CVSS scores with your threat model.
- **Grep seeds are starting points, not limits.** Agents should follow data flows beyond the initial grep results.
- **Use the scaling guide.** Over-parallelization on small codebases wastes tokens; under-parallelization on large ones misses findings.
- **Combine with automated tools.** Run `pip-audit`, `bandit`, or `semgrep` alongside the LLM audit for maximum coverage. The LLM excels at logic bugs and data flow analysis that static tools miss.
