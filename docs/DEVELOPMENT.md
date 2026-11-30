# Development Guide

## Installation

Install dependencies:
```bash
npm ci
npx playwright install
```

Required:
- Node.js 18+ (npm 9+)
- Playwright browsers (for dom-evidence and overlay-observation tests)

## Running the Server

**Start development server:**
```bash
npm start
```

The server runs on `http://localhost:5000` (or `PORT` env var).

Output folders:
- Screenshots: `./screenshots/`
- Scans: `./scans/`
- Snapshots: `./snapshots/` (auto-created)

## Testing

**Run all tests:**
```bash
npm test
```

Runs 23 test suites (155 pass, 2 skip) with concurrency=3.

**Run component-specific tests:**

```bash
npm run test:e2-01    # Render contract (1 test)
npm run test:e2-02    # DOM evidence (2 tests)
npm run test:e2-03    # Server integration (1 test)
npm run test:e2-05    # State scripts (4 tests)
npm run test:e2-08    # State fingerprint (3 tests)
npm run test:e2-09    # Overlay observation (3 tests)
npm run test:e2-10    # Readiness (1 test)
npm run test:e2-11    # Context matrix (3 tests)
npm run test:e2-14    # Provenance (3 tests)
```

**Run guards tests:**
```bash
node --test tests/guards/authGuard_test/authGuard_test.js
node --test tests/guards/paymentGuard_test/paymentGuard_test.js
```

## Configuration

**Environment Variables:**
- `PORT` - Server port (default: 5000)

Create a `.env` file or export variables:
```bash
export PORT=3000
npm start
```

**Configuration Files:**
- `backend/src/config/paths.js` - Directory paths
- `backend/src/config/stabilizer.config.js` - Screenshot stabilization settings
- `backend/src/config/stateScript.config.js` - Script execution settings

## Project Structure

```
backend/
├── src/
│   ├── server.js              # Main server file
│   ├── config/                # Configuration
│   │   ├── paths.js
│   │   ├── stabilizer.config.js
│   │   └── stateScript.config.js
│   ├── capture/               # Screenshot and state capture
│   │   ├── screenshotModule.js
│   │   ├── screenshotStabilizer.js
│   │   ├── DOMcapture.js
│   │   └── stateScriptRunner.js
│   └── modules/               # Feature modules
│       ├── securityGuard/
│       ├── contextAnalyzer/
│       ├── overlayObservation/
│       ├── domEvidence/
│       ├── provenance/
│       ├── stateFingerprinter/
│       └── actionJournal/
tests/
├── render-contract/           # E2-01
├── dom-evidence/              # E2-02
├── server-integration/        # E2-03
├── state-scripts/             # E2-05
├── error-handling/            # E2-06
├── guards/                    # Security guard tests
├── state-fingerprint/         # E2-08
├── overlay-observation/       # E2-09
├── readiness/                 # E2-10
├── context-matrix/            # E2-11
└── provenance/                # E2-14
```

## Common Tasks

### Add a new test file
1. Create in appropriate component folder under `tests/`
2. Add import statement to main test suite
3. Run `npm test` to verify inclusion

### Modify route handlers
Edit `backend/src/server.js` around the relevant route (see `SERVER_SPLIT_PLAN.md` for line numbers).

### Configure screenshot capture
Edit `backend/src/config/stabilizer.config.js` for stabilization options.

### Configure script execution
Edit `backend/src/config/stateScript.config.js` for script runner settings.

## Debugging

**Enable detailed logging:**
```bash
NODE_DEBUG=express npm start
```

**Run a single test with output:**
```bash
node --test tests/dom-evidence/dom_evidence_unit_test/dom_evidence_unit_test.js
```

## Performance Notes

- Full test suite takes ~5 minutes (308 seconds)
- Screenshot-based tests use Playwright and are slower
- State fingerprint and overlay observation tests are longest (~50s each)
- Use component-specific test scripts for faster feedback during development
