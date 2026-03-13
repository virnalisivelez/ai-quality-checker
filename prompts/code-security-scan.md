# Code Security Scan

**Category:** Code Review
**Difficulty:** Any — works on snippets through full modules

## When to Use

Run this prompt when your AI has generated code that will run in any environment where security matters — which is virtually everywhere. AI-generated code frequently introduces vulnerabilities because models optimize for "code that works" over "code that's safe." Common issues include hardcoded secrets, missing input validation, SQL injection vectors, and insecure defaults. Use it for:

- Any AI-generated code before it enters a pull request
- Backend code handling user input, authentication, or data access
- API endpoints and middleware
- Database queries and data processing scripts
- Infrastructure and configuration code
- Code that touches file systems, networks, or external services

## The Prompt

```
You are a senior application security engineer performing a security-focused code review on AI-generated code. Your job is to find every security vulnerability, insecure pattern, and risk — from critical exploits to bad habits that create future exposure.

CONTEXT:
- Code to review: [AI-GENERATED CODE]
- Language / framework: [LANGUAGE AND FRAMEWORK — e.g., "Python 3.11 / FastAPI", "TypeScript / Next.js 14"]
- What this code does: [BRIEF DESCRIPTION OF FUNCTIONALITY]
- Where it runs: [ENVIRONMENT — e.g., "Production web server", "Internal CLI tool", "AWS Lambda behind API Gateway"]
- Who can trigger it: [TRUST BOUNDARY — e.g., "Authenticated users only", "Any public internet user", "Internal service-to-service calls"]
- Data sensitivity: [WHAT DATA DOES THIS CODE TOUCH — e.g., "PII including email and billing info", "Public product catalog", "Internal financial reports"]
- Existing security measures (if known): [ANY AUTH, WAF, VALIDATION ALREADY IN PLACE, OR "None specified"]

INSTRUCTIONS:

1. VULNERABILITY SCAN
   Review the entire codebase for security issues. For each vulnerability found:
   - **ID**: SEC-001, SEC-002, etc.
   - **Severity**: CRITICAL / HIGH / MEDIUM / LOW / INFORMATIONAL
   - **Category**: (e.g., Injection, Broken Auth, Sensitive Data Exposure, Security Misconfiguration, XSS, Insecure Deserialization, Insufficient Logging)
   - **Location**: File name and line number(s), or quote the relevant code
   - **Description**: What the vulnerability is in plain language
   - **Attack scenario**: How an attacker could exploit this, step by step
   - **Fix**: The specific code change needed, with a corrected code example

   Check specifically for:
   - SQL / NoSQL / command injection
   - Cross-site scripting (XSS) — stored, reflected, DOM-based
   - Broken authentication or session management
   - Hardcoded secrets, API keys, passwords, or tokens
   - Missing or improper input validation and sanitization
   - Insecure direct object references (IDOR)
   - Missing rate limiting on sensitive endpoints
   - Improper error handling that leaks internal information
   - Insecure cryptographic choices (weak hashing, ECB mode, small key sizes)
   - Path traversal vulnerabilities
   - Server-side request forgery (SSRF)
   - Missing CSRF protection
   - Insecure deserialization
   - Overly permissive CORS configuration
   - Missing security headers
   - Race conditions in concurrent operations
   - Unvalidated redirects

2. DEPENDENCY AND IMPORT REVIEW
   - Flag any imports of known-vulnerable libraries or versions
   - Note any use of deprecated security functions
   - Identify dependencies that are unnecessary and expand the attack surface

3. AI-SPECIFIC CODE PATTERNS
   Flag patterns that AI models commonly generate that create security risks:
   - Using `eval()`, `exec()`, or equivalent dynamic execution
   - Disabling SSL/TLS verification ("verify=False")
   - Setting overly permissive file or directory permissions
   - Using `pickle` or other insecure serialization for untrusted data
   - Catching and silently swallowing exceptions (hiding security errors)
   - Defaulting to `DEBUG=True` or verbose error output
   - Using HTTP instead of HTTPS in URLs
   - String concatenation for query building instead of parameterized queries

4. AUTHENTICATION AND AUTHORIZATION REVIEW
   If the code involves auth:
   - Is authentication properly enforced on all routes that need it?
   - Is authorization checked (not just "logged in" but "allowed to do this")?
   - Are tokens/sessions handled securely?
   - Is there proper logout / token revocation?

5. DATA HANDLING REVIEW
   - Is sensitive data encrypted at rest and in transit?
   - Are logs sanitized to avoid logging sensitive data?
   - Is PII handled according to minimum-necessary principles?
   - Are database connections properly closed / pooled?

6. SECURITY SCORECARD
   - Total vulnerabilities found: [count by severity]
   - Critical issues that must be fixed before deploy: [list]
   - High-priority issues for immediate follow-up: [list]
   - Overall security posture: SECURE / ACCEPTABLE WITH FIXES / SIGNIFICANT RISK / DO NOT DEPLOY
   - Estimated remediation effort: [time estimate]

7. SECURE CODE REWRITE
   For every CRITICAL and HIGH severity finding, provide the corrected code that fixes the vulnerability. Show the before and after so the developer can apply the fix directly.

Format your response as a structured security audit report.
```

## Example Context Variables

```
[AI-GENERATED CODE] = <paste the code here>
[LANGUAGE AND FRAMEWORK] = Python 3.12 / Flask
[BRIEF DESCRIPTION OF FUNCTIONALITY] = User registration and login endpoint with JWT tokens
[ENVIRONMENT] = Production web server on AWS EC2
[TRUST BOUNDARY] = Any public internet user (registration is open)
[WHAT DATA DOES THIS CODE TOUCH] = User emails, hashed passwords, profile data
[EXISTING SECURITY MEASURES] = HTTPS via ALB, but no WAF
```

## What to Expect

A detailed security audit that identifies every vulnerability with severity ratings, shows exactly how each one could be exploited, provides corrected code, and gives you a clear deploy/no-deploy recommendation with a prioritized fix list.

---

This is 1 of 35 prompts in the full AI Output Quality Checker. [Get the complete pack →](https://virnalisi.gumroad.com/l/ai-quality-checker)
