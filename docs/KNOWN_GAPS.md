# Known Gaps and Missing Tests

## Missing E2-03 Tests

**Previous location:** `tests/E2-03_tests/`  
**Status:** Test files moved to component-based organization

The following test files were originally in `tests/E2-03_tests/` but have been reorganized:

- `element_crop_test/element_crop_test.js` → `tests/screenshot-capture/element_crop_test/element_crop_test.js` (directory not found, test removed from scripts)
- `full_page/full_page_test.js` → `tests/screenshot-capture/full_page/full_page_test.js` (directory not found, test removed from scripts)
- `lazy_loaded_content_test/lazy_loaded_content_test.js` → `tests/screenshot-capture/lazy_loaded_content_test/lazy_loaded_content_test.js` (directory not found, test removed from scripts)
- `scan_metrics_test/scan_metrices_test.js` → `tests/screenshot-capture/scan_metrics_test/scan_metrices_test.js` (directory not found, test removed from scripts)

**Impact:** `test` and `test:e2-03` npm scripts no longer reference these paths.

**Action Taken:** Removed references from `package.json`:
- `test` script: Removed 4 screenshot-capture test files
- `test:e2-03` script: Removed 4 screenshot-capture test files, now runs only `tests/server-integration/ac4-server-integration.test.js`

## Workaround Notes

During refactoring, several temporary git worktrees were created for development and testing:
- `delivery-e2-03-tests`, `e7-02-validation`, `e7-06-recovery`, etc. (13 total)

These have been removed from git tracking (see `cleanup-real.md` Phase 1a).

## Future Work

To restore E2-03 tests:
1. Locate test files in the actual component directories
2. Update `package.json` with correct paths
3. Verify test imports reference correct module locations
