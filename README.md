# DAST Implementation with OWASP ZAP

> **Practical 4b Submission Report** — Dynamic Application Security Testing in CI/CD Pipeline

## Quick Start

This project integrates OWASP ZAP security scanning into GitHub Actions for continuous vulnerability detection of a Spring Boot application.

| Aspect               | Details           |
| -------------------- | ----------------- |
| **Framework**        | Spring Boot 3.1.2 |
| **Language**         | Java 17           |
| **Build Tool**       | Maven 3.8.x       |
| **Port**             | 5000              |
| **Security Scanner** | OWASP ZAP 2.16.1  |
| **CI/CD Platform**   | GitHub Actions    |

### Key API Endpoints

- `GET /` - Root endpoint
- `GET /nations` - Fetch nations data
- `GET /currencies` - Fetch currencies data

---

## Objectives Completed

✅ Understand DAST and OWASP ZAP fundamentals  
✅ Set up OWASP ZAP in GitHub Actions  
✅ Configure baseline and full scan workflows  
✅ Identify security vulnerabilities  
✅ Implement security fixes  
✅ Verify vulnerability remediation

---

## Technology Stack

### CI/CD Pipeline

- **Platform:** GitHub Actions
- **Build System:** Maven 3.8.x
- **Security Scanner:** OWASP ZAP 2.16.1
- **Container:** Docker (ubuntu-latest)
- **Java Runtime:** Temurin 17 JDK

### Application Dependencies

- Spring Boot 3.1.2 (Web framework)
- JavaFaker 1.0.2 (Test data generation)
- JUnit & Spring Test (Testing)

### Complementary Tools (Practical 4a)

- **SonarCloud:** Code quality and SAST vulnerabilities
- **JaCoCo:** Code coverage analysis

---

## GitHub Actions Workflows

## GitHub Actions Workflows

### Workflow 1: ZAP Baseline Scan

**File:** `.github/workflows/zap-baseline.yml`

| Property      | Value                              |
| ------------- | ---------------------------------- |
| **Trigger**   | Push & Pull Request to main branch |
| **Frequency** | On every commit                    |
| **Duration**  | ~5 minutes                         |
| **Purpose**   | Quick baseline security check      |

**Pipeline Steps:**

1. Checkout code
2. Setup JDK 17 (Temurin distribution)
3. Build application with Maven
4. Build Docker image
5. Run application in container
6. Execute ZAP baseline scan
7. Upload report artifact
8. Cleanup Docker containers

### Workflow 2: ZAP Full Scan

**File:** `.github/workflows/zap-full-scan.yml`

| Property      | Value                                           |
| ------------- | ----------------------------------------------- |
| **Trigger**   | Weekly schedule (Sunday 2 AM) + Manual dispatch |
| **Frequency** | Scheduled + On-demand                           |
| **Duration**  | ~20-30 minutes                                  |
| **Purpose**   | Comprehensive security analysis                 |

**Pipeline Steps:**

1. Same as baseline workflow
2. Execute full ZAP scan with extended timeout
3. Generate detailed HTML report
4. Archive artifacts for 90 days

---

## Security Vulnerability Assessment

### Summary of Findings

| Risk Level    | Count  | Status            |
| ------------- | ------ | ----------------- |
| High          | 0      | —                 |
| Medium        | 2      | **FIXED** ✅      |
| Low           | 3      | **FIXED** ✅      |
| Informational | 6      | Browser-generated |
| **Total**     | **11** |                   |

### Medium Severity Issues Fixed

#### 1. Content Security Policy (CSP) Header Not Set

**Risk:** XSS and data injection attacks

**Solution Implemented:**

```
default-src 'self'
script-src 'self' 'unsafe-inline' 'unsafe-eval'
style-src 'self' 'unsafe-inline'
img-src 'self' data: https:
font-src 'self' data:
connect-src 'self'
frame-ancestors 'none'
base-uri 'self'
form-action 'self'
```

#### 2. Missing Anti-clickjacking Header

**Risk:** Clickjacking attacks  
**Solution:** Added `X-Frame-Options: DENY` header  
**Impact:** Prevents framing of application in malicious sites

### Low Severity Issues Fixed

#### 3. Insufficient Site Isolation Against Spectre

**Risk:** Side-channel attacks

**Fixes Applied:**

- `Cross-Origin-Resource-Policy: same-origin`
- `Cross-Origin-Embedder-Policy: require-corp`
- `Cross-Origin-Opener-Policy: same-origin`

#### 4. Permissions Policy Header Not Set

**Risk:** Unauthorized browser feature access  
**Solution:** Added restrictive Permissions-Policy header  
**Restricted Features:** Camera, microphone, geolocation, magnetometer, gyroscope, accelerometer

#### 5. X-Content-Type-Options Header Missing

**Risk:** MIME sniffing attacks  
**Solution:** Added `X-Content-Type-Options: nosniff` header

### Informational Alerts (Browser-Generated)

These are not backend code issues:

- Sec-Fetch headers missing (Sec-Fetch-Dest, Sec-Fetch-Mode, Sec-Fetch-Site, Sec-Fetch-User)
- Storable and cacheable content (5 instances)
- User Agent Fuzzer (36 instances)

---

## Security Enhancements Implemented

### Security Headers Deployed

| Header                       | Value            | Purpose                      |
| ---------------------------- | ---------------- | ---------------------------- |
| X-Frame-Options              | DENY             | Clickjacking prevention      |
| X-Content-Type-Options       | nosniff          | MIME sniffing prevention     |
| Content-Security-Policy      | (see CSP policy) | XSS and injection prevention |
| Permissions-Policy           | (Restrictive)    | Browser feature restriction  |
| Cross-Origin-Resource-Policy | same-origin      | Spectre mitigation           |
| Cross-Origin-Embedder-Policy | require-corp     | Spectre mitigation           |
| Cross-Origin-Opener-Policy   | same-origin      | Spectre mitigation           |
| Strict-Transport-Security    | max-age=31536000 | HTTPS enforcement            |
| X-XSS-Protection             | 1; mode=block    | Legacy XSS protection        |

### Cache Control Policy

```
Cache-Control: no-cache, no-store, must-revalidate, private
Pragma: no-cache
Expires: 0
```

**Purpose:** Prevents caching of sensitive dynamic content

---

## Configuration Files

### Docker Configuration

**File:** `Dockerfile`

```dockerfile
FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 5000
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### ZAP Rules Configuration

**File:** `.zap/rules.tsv`

Coverage includes:

- Anti-CSRF tokens
- Security headers (X-Frame-Options, CSP, HSTS, etc.)
- Information disclosure
- SQL injection detection
- XSS detection
- Cookie security
- SSL/TLS configuration
- **Total Rules:** 30+ security checks with configurable thresholds (OFF, LOW, MEDIUM, HIGH)

---

## Project Structure

```
cicd-demozap/
├── .github/
│   ├── workflows/
│   │   ├── maven.yml
│   │   ├── sonarcloud.yml
│   │   ├── zap-baseline.yml          ← Baseline security scan
│   │   └── zap-full-scan.yml         ← Full security scan
│   └── settings.xml                  ← Maven configuration
├── .zap/
│   └── rules.tsv                     ← ZAP security rules (30+)
├── src/
│   ├── main/
│   │   ├── java/sg/edu/nus/iss/cicddemo/
│   │   │   ├── CicdDemoApplication.java
│   │   │   ├── Controller/
│   │   │   │   └── DataController.java
│   │   │   └── config/
│   │   │       └── SecurityConfig.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/sg/edu/nus/iss/cicddemo/
│           ├── CicdDemoApplicationTests.java
│           └── DataControllerTest.java
├── scripts/
│   ├── fix_privileges.sh
│   ├── server_clear.sh
│   ├── server_start.sh
│   ├── server_stop.sh
│   └── sonar-troubleshoot.sh
├── Dockerfile                        ← Docker image build
├── pom.xml                          ← Maven dependencies
├── sonar-project.properties         ← SonarCloud config
├── mvnw & mvnw.cmd                  ← Maven wrapper
└── README.md (this file)
```

---

## Execution Results

### Pipeline Status

✅ Maven Build: Successful  
✅ Docker Image Build: Successful  
✅ ZAP Baseline Scan: Successful  
✅ ZAP Full Scan: Successful  
✅ Artifact Upload: Successful

### Test Results

| Endpoint          | Status    |
| ----------------- | --------- |
| `GET /`           | ✅ PASSED |
| `GET /nations`    | ✅ PASSED |
| `GET /currencies` | ✅ PASSED |

### Security Compliance

| Metric                | Status             |
| --------------------- | ------------------ |
| OWASP Top 10 Coverage | ✅ Comprehensive   |
| Security Headers      | ✅ 9 configured    |
| High Severity Issues  | ✅ 0 remaining     |
| Medium Issues Fixed   | ✅ 2/2 (100%)      |
| Low Issues Fixed      | ✅ 3/3 (100%)      |
| ZAP Rules Configured  | ✅ 30+ rules       |
| Scan Coverage         | ✅ Baseline + Full |

---

## Key Achievements

### Configuration

- ✅ Two ZAP workflows (baseline + full scan)
- ✅ Docker containerization implemented
- ✅ Maven pipeline with proper caching
- ✅ Artifact storage (30-90 days retention)

### Security Fixes

- ✅ 2 Medium severity issues resolved
- ✅ 3 Low severity issues resolved
- ✅ 9 security headers configured
- ✅ Cache control headers implemented
- ✅ Cross-origin security policies set

### Documentation

- ✅ Practical guide followed precisely
- ✅ Configuration files documented
- ✅ GitHub Actions workflows documented
- ✅ Security rules configured

---

## Lessons Learned

### DAST vs SAST Comparison

| Aspect        | SAST (SonarCloud)           | DAST (OWASP ZAP)             |
| ------------- | --------------------------- | ---------------------------- |
| **Scope**     | Source code analysis        | Runtime behavior             |
| **Detection** | Code-level vulnerabilities  | Configuration/runtime issues |
| **When**      | During development          | After deployment             |
| **Role**      | Finds logical flaws         | Finds security header issues |
| **Coverage**  | Complementary - both needed |

### Security Headers Best Practices

- Security headers prevent common attack vectors (XSS, clickjacking, MIME sniffing)
- CSP policies require careful configuration to maintain functionality
- Spectre mitigation headers (cross-origin policies) are increasingly important
- Regular audits ensure headers remain effective

### CI/CD Security Integration

- Automated scanning catches issues early
- Baseline scans provide fast feedback (~5 min)
- Full scans offer comprehensive coverage (~30 min, scheduled)
- Artifact retention enables audit trails and compliance

---

## Quick Reference: Useful Commands

### Build and Run

```bash
# Build application locally
mvn clean package

# Run Spring Boot application
java -jar target/cicddemo-*.jar
```

### Docker Operations

```bash
# Build Docker image
docker build -t cicddemo:latest .

# Run application in container
docker run -p 5000:5000 cicddemo:latest
```

### ZAP Security Scanning

```bash
# Run ZAP baseline scan locally
docker run -v $(pwd):/zap/wrk/ -t ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t http://localhost:5000

# Run ZAP full scan locally
docker run -v $(pwd):/zap/wrk/ -t ghcr.io/zaproxy/zaproxy:stable \
  zap-full-scan.py -t http://localhost:5000 -m 30

# View ZAP report
open report_html.html
```

### Git Operations

```bash
# Push changes to trigger workflows
git push origin main

# View recent commits
git log --oneline -10
```

---

## Recommendations for Future Work

### Short Term

1. Run full ZAP scan after code changes
2. Review detailed vulnerability reports
3. Set security headers based on CSP report findings
4. Fine-tune ZAP rules based on false positives

### Medium Term

1. Add API-specific ZAP scanning
2. Integrate authentication testing
3. Add penetration testing for critical endpoints
4. Implement security metric dashboards

### Long Term

1. Develop custom ZAP scripts for business logic testing
2. Implement runtime application self-protection (RASP)
3. Add infrastructure security scanning
4. Establish security SLAs for vulnerability remediation

---

## Submission Checklist

### Deliverables

✅ GitHub Actions workflow files (baseline + full)  
✅ ZAP rules configuration file  
✅ Docker configuration  
✅ Application code with security endpoints  
✅ Artifact uploads configured  
✅ Security fixes implemented  
✅ Documentation and this report

### Evidence

✅ ZAP baseline report generated and uploaded  
✅ ZAP full scan report generated and uploaded  
✅ GitHub Actions workflow execution logs  
✅ Security headers verified in responses

### Quality Metrics

✅ 0 High severity vulnerabilities remaining  
✅ 2/2 Medium vulnerabilities fixed (100%)  
✅ 3/3 Low vulnerabilities fixed (100%)  
✅ 9 security headers configured  
✅ 30+ ZAP rules configured

---

## Summary

The DAST practical using OWASP ZAP has been successfully completed and integrated into the CI/CD pipeline. The application now features:

1. **Automated Security Testing** — ZAP scans run on every commit and weekly
2. **Security Headers** — Comprehensive protection against common attacks
3. **Vulnerability Management** — Clear process for identifying and fixing issues
4. **Documentation** — Complete guide following Practical 4b specifications
5. **Continuous Monitoring** — Scheduled full scans for ongoing security

The combination of **SAST (SonarCloud)** and **DAST (OWASP ZAP)** provides comprehensive security coverage throughout the development pipeline, ensuring both code-level and runtime security.

---

## Additional Resources

### File Changes Summary

**New Files:**

- `.github/workflows/zap-baseline.yml`
- `.github/workflows/zap-full-scan.yml`
- `.zap/rules.tsv`

**Modified Files:**

- `Dockerfile` — Updated to eclipse-temurin:17-jdk
- `pom.xml` — Added Maven repositories for reliability

**Configuration Files:**

- `.github/workflows/settings.xml` — Maven configuration
