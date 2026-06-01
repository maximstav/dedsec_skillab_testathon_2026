# 🏆 1st Place Winner: SKILLAB Testathon — Testing Artefact Package

This repository contains the complete testing artefact package submitted for the **SKILLAB Testathon**. It includes automated UI/E2E tests (Playwright), performance/load tests (k6), manual security testing scripts and evidence, manual functional test evidence, and consolidated bug reports.

---

## Achievement and Certificate

Our team engineered a testing suite that identified 39 distinct defects, including Critical Insecure Direct Object Reference (IDOR) and Mass Assignment vulnerabilities, leading to a **First Place** victory overall out of all competing teams. 

![SKILLAB Testathon First Place Certificate](./results_and_manual_testing/certificates.jpeg)

---

## Presentation

Canva presentation: [View the presentation here](https://canva.link/85hevqzin7ear15)

---

## Prerequisites

| Tool       | Minimum Version | Purpose                          |
|------------|-----------------|----------------------------------|
| **Docker** | 20.10+          | Running the SKILLAB platform     |
| **Node.js**| 18+             | Running Playwright tests         |
| **npm**    | 9+              | Installing Node dependencies     |
| **k6**     | 0.50+           | Running performance/load tests   |

---

## Directory Structure

```
archive_for_delivery/
│
├── automated_testing/                    # All automated test code and output
│   ├── end-to-end-tests/                 # Playwright test specifications
│   │   ├── api/
│   │   │   └── skills-api.spec.js        # API endpoint tests (Skills API)
│   │   ├── auth/
│   │   │   └── citizen-login.spec.js     # Authentication flow tests
│   │   └── rbac/
│   │       └── role-access.spec.js       # Role-Based Access Control tests
│   │
│   ├── pages/                            # Page Object Models
│   │   ├── LoginPage.js
│   │   └── DashboardPage.js
│   │
│   ├── k6_testing/                       # k6 performance/load test scripts
│   │   ├── login_load_test.js            # Load test against local Docker instance
│   │   ├── deployed_login_load_test.js   # Load test against deployed instance
│   │   ├── k6_summary.json              # Saved JSON results (local)
│   │   ├── deployed_k6_summary.json     # Saved JSON results (deployed)
│   │   └── k6 test output.txt           # Console output from a test run
│   │
│   ├── playwright.config.js              # Playwright configuration
│   ├── auth.config.js                    # Centralised user credentials (5 roles)
│   ├── global-setup.js                   # Global auth setup (authenticates all roles)
│   ├── package.json                      # Node project & npm scripts
│   ├── package-lock.json
│   ├── official_test_run.log             # Full console log of the official test run
│   ├── playwright-report/                # HTML report from the last test run
│   └── test-results/                     # Failure artefacts (traces, screenshots, videos)
│
└── results_and_manual_testing/           # Manual testing evidence and reports
    ├── SKILLAB_Master_Bug_Report.md      # Consolidated master bug report
    ├── individual_reports/               # Per-tester individual reports
    │   ├── cata_Raport.md
    │   ├── florin_manual_sec_testing.md
    │   └── max_Artifact3_Draft.md
    ├── manual_results/                   # Screenshots & screen recordings (functional bugs)
    │   └── (24 files: .mp4 recordings, .png screenshots)
    └── manual_security/                  # Security testing scripts and evidence
        ├── Scripts/                      # Reproduction steps (cURL / Burp Suite requests)
        │   ├── ATO_MASS_ASSIGN_001/
        │   ├── ATO_REGISTRATION_001/
        │   ├── ATO_TOKEN_THEFT_001/
        │   ├── BROKEN_AUTH_PASS_RESET_001/
        │   ├── BROKEN_AUTH_VALIDATION_001/
        │   ├── ENUM_INFO_LEAK_PASS_RESET_001/
        │   ├── IDOR_USER_API_001/
        │   ├── INFO_LEAK_ERROR_HANDLING_001/
        │   ├── INFO_LEAK_ERROR_HANDLING_002/
        │   └── RATE_LIMIT_PASS_RESET_001/
        └── Results/                      # Actual results & screenshots per test case
            └── (same 10 subdirectories as Scripts/)
```

---

## 1. Target Environment Setup (Running SKILLAB Locally)

Clone and start the SKILLAB platform using Docker:

```bash
git clone https://github.com/skillab-project/SKILLAB-platform.git
```

```bash
cd SKILLAB-platform
```

```bash
cd all-in-one
```

```bash
docker compose up -d
```

> **⚠️ Important:** Wait approximately **1–2 minutes** after running `docker compose up -d` for all containers (frontend, backend, database) to fully initialize. The frontend will be available at `http://localhost:3000` and the backend API at `http://localhost:8081`. Do not proceed to the next steps until the platform is fully operational.

---

## 2. Executing Automated UI/E2E Tests (Playwright)

### 2.1 Install Dependencies

Navigate to the `automated_testing/` directory and install all Node.js dependencies:

```bash
cd automated_testing
```

```bash
npm install
```

Install the required Playwright browsers:

```bash
npx playwright install
```

### 2.2 Run the Full Test Suite

Execute the complete Playwright test suite (authentication setup, API tests, auth flow tests, and RBAC tests):

```bash
npx playwright test
```

The test runner will:

1. **Global Setup** — Authenticate all 5 user roles (admin, citizen, education, industry, policy) via the real login UI and cache their session states.
2. **Run all spec files** — Execute all tests in `end-to-end-tests/` using Chromium at a 1920×1080 viewport.

### 2.3 Run Specific Test Suites (Optional)

```bash
# Authentication flow tests only
npx playwright test end-to-end-tests/auth/

# API endpoint tests only
npx playwright test end-to-end-tests/api/

# RBAC (Role-Based Access Control) tests only
npx playwright test end-to-end-tests/rbac/

# Run tests with a visible browser window
npx playwright test --headed
```

### 2.4 View the HTML Test Report

After a test run completes, open the interactive HTML report:

```bash
npx playwright show-report
```

This opens a local web server serving the report from `playwright-report/`.

### 2.5 Output Artefacts on Failure

When a test fails, Playwright automatically captures the following artefacts in the `test-results/` directory:

| Artefact     | Location                                              | Description                                    |
|-------------|-------------------------------------------------------|------------------------------------------------|
| **Traces**  | `test-results/<test-name>/trace.zip`                  | Full execution trace (viewable at [trace.playwright.dev](https://trace.playwright.dev)) |
| **Screenshots** | `test-results/<test-name>/<screenshot>.png`       | Screenshot captured at the point of failure    |
| **Videos**  | `test-results/<test-name>/video.webm`                 | Screen recording of the failed test execution  |

A pre-existing HTML report from our official test run is included at `playwright-report/index.html`.

---

## 3. Executing Performance Tests (k6)

### 3.1 Install k6

**Windows (winget):**

```bash
winget install Grafana.k6
```

**Windows (Chocolatey):**

```bash
choco install k6
```

**macOS (Homebrew):**

```bash
brew install k6
```

**Linux (Debian/Ubuntu):**

```bash
sudo gpg -k
sudo gpg --no-default-keyring --keyring /usr/share/keyrings/k6-archive-keyring.gpg --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] https://dl.k6.io/deb stable main" | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update
sudo apt-get install k6
```

Verify the installation:

```bash
k6 version
```

### 3.2 Run the Load Test (Local Docker Instance)

Ensure the SKILLAB platform is running locally (see [Section 1](#1-target-environment-setup-running-skillab-locally)), then:

```bash
cd automated_testing/k6_testing
```

```bash
k6 run login_load_test.js
```

This script sends POST requests to `http://localhost:8081/login` with the following load profile:

| Stage     | Duration | Virtual Users |
|-----------|----------|---------------|
| Ramp-up   | 10s      | 0 → 15        |
| Sustained | 30s      | 15             |
| Ramp-down | 10s      | 15 → 0        |

**Pass/fail thresholds:**

- 95th percentile response time < 500 ms
- HTTP error rate < 1%

### 3.3 Run the Load Test (Deployed Instance)

To test against the live deployed SKILLAB platform:

```bash
k6 run deployed_login_load_test.js
```

This targets `https://portal.skillab-project.eu/login` with the same load profile.

### 3.4 Output

k6 prints results directly to the terminal. Pre-captured results are available in:

- `k6_testing/k6_summary.json` — JSON summary (local run)
- `k6_testing/deployed_k6_summary.json` — JSON summary (deployed run)
- `k6_testing/k6 test output.txt` — Full console output from a local run

---

## 4. Manual Testing Evidence

All manual testing artefacts are located in `results_and_manual_testing/`:

- **`SKILLAB_Master_Bug_Report.md`** — The consolidated master bug report covering all discovered issues.
- **`individual_reports/`** — Individual testing reports from each team member.
- **`manual_results/`** — Screenshots (`.png`) and screen recordings (`.mp4`) that serve as evidence for manually discovered functional and UI/UX bugs.
- **`manual_security/`** — Security test cases, each with:
  - `Scripts/<TEST_ID>/readme.md` — Reproduction steps including cURL commands and raw Burp Suite requests.
  - `Results/<TEST_ID>/` — Actual result screenshots and a `readme.md` documenting the observed behaviour.

---

## Quick Reference — Common Commands

```bash
# Start the SKILLAB platform
cd SKILLAB-platform/all-in-one && docker compose up -d

# Run Playwright tests
cd automated_testing && npm install && npx playwright install && npx playwright test

# View Playwright report
npx playwright show-report

# Run k6 load test (local)
cd automated_testing/k6_testing && k6 run login_load_test.js

# Run k6 load test (deployed)
cd automated_testing/k6_testing && k6 run deployed_login_load_test.js
```
