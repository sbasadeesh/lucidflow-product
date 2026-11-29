# Server Refactoring Plan

## Current State

**File:** `backend/src/server.js`  
**Size:** 2,817 lines  
**Entry Point:** Line 198 (Root index handler)

## HTTP Routes (9 routes)

| Line | Method | Path | Purpose |
|------|--------|------|---------|
| 194 | use | `/` (cors) | CORS middleware |
| 195 | use | `/` (json) | JSON body parser |
| 196 | use | `/screenshots` | Static file serving |
| 198 | get | `/` | HTML index page |
| 2102 | post | `/api/screenshot` | Screenshot capture endpoint |
| 2586 | post | `/api/script` | Script execution endpoint |
| 2767 | get | `/api/compare` | Image comparison endpoint |
| 2799 | get | `/api/scans` | List scans |
| 2809 | get | `/api/scans/:id` | Get single scan |

## Module Dependencies

**Captured (18 require() statements):**
- `express`, `cors`, `playwright` (npm packages)
- `path`, `fs` (Node.js built-in)
- `config/paths` - Directory configuration
- `capture/screenshotModule` - Screenshot capture functions
- `capture/screenshotStabilizer` - Screenshot stability/comparison
- `config/stabilizer.config` - Stabilizer configuration
- `capture/stateScriptRunner` - Script execution engine
- `config/stateScript.config` - Script configuration
- `modules/securityGuard/securityGuard` - Security guard validation
- `modules/overlayObservation/overlayObservation.config` - Overlay observation config
- `modules/overlayObservation/overlayObserver` - Overlay observer
- `modules/overlayObservation/overlaySnapshot` - Overlay snapshot utilities
- `modules/contextAnalyzer/contextAnalyzer` - Context matrix analysis
- `modules/domEvidence/domEvidence` - DOM evidence (optional, errors caught)

## Proposed Split

### Controllers (new: `backend/src/controllers/`)
- `screenshotController.js` - POST /api/screenshot
- `scriptController.js` - POST /api/script
- `compareController.js` - GET /api/compare
- `scanController.js` - GET /api/scans, /api/scans/:id
- `indexController.js` - GET /

### Services (new: `backend/src/services/`)
- `captureService.js` - Coordinate screenshot/script capture
- `comparisonService.js` - Image and state comparison
- `scanService.js` - Scan persistence and retrieval

### Middleware (new: `backend/src/middleware/`)
- `errorHandler.js` - Error response handling
- `requestLogger.js` - Request/response logging
- `security.js` - Apply securityGuard checks

### Utility (new: `backend/src/util/`)
- `domTools.js` - DOM capture functions
- `stabilityTools.js` - Stabilization utilities
- `overlayTools.js` - Overlay observation utilities

### Configuration (reorganize)
- Move all configs to `backend/src/config/`
- Existing: `stabilizer.config`, `stateScript.config`, `paths.js`

## Notes

- Server initialization will remain in `backend/src/server.js` (~100 lines)
- All database/file I/O logic is currently embedded in route handlers
- Playwright browser instance is long-lived; refactor to service singleton
- Port configuration via `process.env.PORT` (default 5000)
