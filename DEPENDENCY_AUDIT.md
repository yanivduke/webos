# Dependency Audit Report

**Date:** 2026-01-20
**Project:** WebOS (Amiga Workbench-style OS Interface)

---

## Executive Summary

This audit identified **9 security vulnerabilities** (1 critical, 6 high, 1 moderate) across client and server dependencies. The most concerning issue is `xlsx` which has **no available fix** for its prototype pollution and ReDoS vulnerabilities.

---

## Security Vulnerabilities

### Critical Severity

| Package | Location | Vulnerability | Fix Available |
|---------|----------|--------------|---------------|
| `jspdf` v3.0.3 | Client | [GHSA-f8cm-6447-x5h2](https://github.com/advisories/GHSA-f8cm-6447-x5h2) - Local File Inclusion/Path Traversal | Yes - upgrade to v4.0.0 (breaking change) |

### High Severity

| Package | Location | Vulnerability | Fix Available |
|---------|----------|--------------|---------------|
| `xlsx` v0.18.5 | Client + Server | [GHSA-4r6h-8v6p-xvw6](https://github.com/advisories/GHSA-4r6h-8v6p-xvw6) - Prototype Pollution | **NO** |
| `xlsx` v0.18.5 | Client + Server | [GHSA-5pgg-2g8v-p4x9](https://github.com/advisories/GHSA-5pgg-2g8v-p4x9) - ReDoS | **NO** |
| `glob` v10.x | Client + Server | [GHSA-5j98-mcp5-4vw2](https://github.com/advisories/GHSA-5j98-mcp5-4vw2) - Command Injection via CLI | Yes - `npm audit fix` |
| `qs` (via express) | Server | [GHSA-6rw7-vpxm-498p](https://github.com/advisories/GHSA-6rw7-vpxm-498p) - DoS via memory exhaustion | Yes - update express to 4.22.1+ |
| `express` v4.18.2 | Server | Depends on vulnerable `body-parser` and `qs` | Yes - update to 4.22.1+ |

### Moderate Severity

| Package | Location | Vulnerability | Fix Available |
|---------|----------|--------------|---------------|
| `js-yaml` (transitive) | Server | [GHSA-mh29-5h37-fv8m](https://github.com/advisories/GHSA-mh29-5h37-fv8m) - Prototype Pollution | Yes - `npm audit fix` |

---

## Outdated Packages

### Client (src/client)

| Package | Current | Latest | Notes |
|---------|---------|--------|-------|
| `vue` | ^3.4.0 | 3.5.27 | Minor update - recommended |
| `vuetify` | ^3.10.10 | 3.11.7 | Minor update |
| `jspdf` | ^3.0.3 | 4.0.0 | **Major update required for security fix** |

### Server (src/server)

| Package | Current | Latest | Notes |
|---------|---------|--------|-------|
| `express` | ^4.18.2 | 5.2.1 | Major update available (v5) |
| `express` | ^4.18.2 | 4.22.1 | **Patch update fixes security issues** |
| `multer` | ^1.4.5-lts.1 | 2.0.2 | Major update available |
| `ws` | ^8.14.2 | 8.19.0 | Minor update |
| `canvas` | ^3.2.0 | 3.2.1 | Patch update |

---

## Bloat & Redundancy Analysis

### Duplicated Dependencies

| Package | Locations | Recommendation |
|---------|-----------|----------------|
| `docx` v9.5.1 | Client + Server | Consider server-only usage. Client can call server API for document generation. |
| `xlsx` v0.18.5 | Client + Server | Same as above - centralize to server |
| `typescript` v5.3.3 | Client + Server | Server has TypeScript as devDep but uses CommonJS. Consider removing from server. |

### Potentially Unnecessary Dependencies

| Package | Size | Location | Analysis |
|---------|------|----------|----------|
| `@mdi/font` | ~7MB | Client | Large icon font. Project uses custom Amiga styling - evaluate if MDI icons are actually needed. |
| `vuetify` | ~2MB | Client | **CONTRADICTION**: CLAUDE.md states "No External UI Frameworks" but Vuetify is installed and used in `MobileNavigation.vue` and `main.ts`. |
| `html2canvas` | ~200KB | Client | Verify if screenshot functionality is actively used. |

### Architecture Concern: Vuetify Usage

The project documentation explicitly states:
> "No External UI Frameworks: Intentionally avoids Vuetify/Bootstrap/Tailwind to maintain authentic retro styling."

However, Vuetify IS installed and actively used:
- `src/client/main.ts` - imports Vuetify plugin
- `src/client/plugins/vuetify.ts` - configures Vuetify
- `src/client/components/responsive/MobileNavigation.vue` - uses `useDisplay()`

**Recommendation:** Either:
1. Remove Vuetify and implement mobile navigation with custom CSS (aligns with documented principles)
2. Update CLAUDE.md to reflect actual architecture

---

## Recommended Actions

### Immediate (Security Critical)

1. **Replace `xlsx`** - No security fix available
   ```bash
   # Alternative: Use 'exceljs' which is actively maintained
   npm uninstall xlsx
   npm install exceljs
   ```
   - ExcelJS: MIT licensed, actively maintained, no known vulnerabilities
   - Requires code changes in `src/client/utils/export-manager.ts` and `src/server/routes/export.route.js`

2. **Update `jspdf`** to v4.0.0
   ```bash
   cd src/client && npm install jspdf@^4.0.0
   ```
   - Review [migration guide](https://github.com/parallax/jsPDF) for breaking changes

3. **Update `express`** to 4.22.1+
   ```bash
   cd src/server && npm install express@^4.22.1
   ```

4. **Run `npm audit fix`** in both directories
   ```bash
   cd src/client && npm audit fix
   cd src/server && npm audit fix
   ```

### Short-term (Optimization)

5. **Consolidate document generation** - Move `docx` and `xlsx` usage to server-only
   - Client calls server API for exports
   - Reduces client bundle size
   - Single source for document generation logic

6. **Remove unused TypeScript from server**
   ```bash
   cd src/server && npm uninstall typescript
   ```
   - Server uses CommonJS, TypeScript is not configured or used

### Medium-term (Architecture)

7. **Resolve Vuetify contradiction**
   - Option A: Remove Vuetify, implement mobile nav with custom CSS
   - Option B: Embrace Vuetify, update documentation

8. **Evaluate `@mdi/font` necessity**
   - If only a few icons are used, consider inline SVGs instead
   - Saves ~7MB from the bundle

---

## Dependency Tree Summary

### Client (11 production deps)
```
Production:
  @mdi/font      - Icon font (potential bloat)
  docx           - Word document generation (duplicated)
  file-saver     - Download functionality
  html2canvas    - Screenshot capability
  jspdf          - PDF generation (VULNERABLE)
  jszip          - Archive handling
  prismjs        - Code highlighting
  vue            - Framework
  vuetify        - UI framework (contradicts docs)
  xlsx           - Spreadsheet (VULNERABLE, NO FIX)

DevDependencies: 9 packages (standard tooling)
```

### Server (8 production deps)
```
Production:
  canvas         - Image processing
  cors           - CORS middleware
  docx           - Word document generation (duplicated)
  express        - Web framework (OUTDATED)
  multer         - File uploads
  pdfkit         - PDF generation
  ws             - WebSocket support
  xlsx           - Spreadsheet (VULNERABLE, NO FIX)

DevDependencies: 5 packages (testing/dev tooling)
```

---

## Risk Assessment

| Risk | Severity | Likelihood | Impact |
|------|----------|------------|--------|
| xlsx prototype pollution exploitation | High | Medium | Data corruption, potential RCE |
| xlsx ReDoS attack | High | Medium | Service denial |
| jspdf path traversal | Critical | Low | Local file disclosure |
| Outdated express vulnerabilities | High | Medium | DoS attacks |

---

## Conclusion

The most urgent action is replacing `xlsx` with a secure alternative like `exceljs`, as there is no fix available for the current vulnerabilities. The `jspdf` and `express` updates should follow immediately after.

The project also has architectural debt with Vuetify contradicting documented principles, and unnecessary dependency duplication between client and server that increases bundle size and maintenance burden.
