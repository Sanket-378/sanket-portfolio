# Final Test Report

Date: 2026-12-07

## Executed checks

| Test | Result | Evidence / notes |
| --- | --- | --- |
| `npm ci` | Passed with workaround | `npm.cmd ci --cache .npm-cache` completed and installed 148 packages. The first plain PowerShell invocation was blocked by execution policy; the machine npm cache also returned EPERM. Temporary cache was removed afterward. npm reported 8 dependency vulnerabilities (3 moderate, 4 high, 1 critical); no audit fix was applied. |
| `npm run lint` | Passed | `npm.cmd run lint --cache .eslintcache` exited 0 after fixing unused legacy helpers and the initial effect state update. |
| `npm run build` | Passed | Vite production build completed; output included `dist/Sanket_Khatkale_Resume.pdf`, `dist/images/Photo.png`, and `dist/favicon.svg`. |
| Production preview root | Passed | `http://127.0.0.1:4173/sanket-portfolio/` returned HTTP 200. |
| Production preview PDF | Passed | `/sanket-portfolio/Sanket_Khatkale_Resume.pdf` returned HTTP 200, `application/pdf`, 167051 bytes. |
| Production preview image | Passed | `/sanket-portfolio/images/Photo.png` returned HTTP 200, `image/png`, 491802 bytes. |
| Production preview favicon | Passed | `/sanket-portfolio/favicon.svg` returned HTTP 200, `image/svg+xml`. |
| Static duplicate-ID/stale-reference review | Passed | Hero now owns `home`; About owns `about`; no SUVIDHA, old email, 8.5, or old `96%` strings remain in the application content. |
| External URL resolution | Partial | GitHub profile, CropCare repository, and ResolveAI repository resolved with the web checker. LinkedIn and CropCare GitHub Pages demo were not fetchable by that checker. |

## Requested browser test matrix

The following tests were not executed because the computer-use browser host was
unavailable in this environment, so they are intentionally not claimed as
passed:

- Production preview visual checks at 320, 375, 390, 768, 1024, 1440, and
  1920px.
- Mobile menu open/close, keyboard focus order, and desktop visual comparison.
- All navigation clicks, hash-based deep links, and back/forward behavior.
- View Resume new-tab behavior and Download Resume browser behavior.
- Project button click-through behavior.
- Contact invalid/valid submission interaction and mail client handoff.
- Runtime console-error inspection, text overflow inspection, image rendering,
  and full accessibility-tree inspection.
- Playwright test execution; Playwright is not listed as a project dependency
  and the available browser automation host was unavailable.

## Remaining limitations / review items

1. Verify the 8.5 versus 8.1 CGPA discrepancy before publishing the portfolio.
   The current UI follows the supplied newer PDF and shows 8.1.
2. Confirm the LinkedIn URL and CropCare live URL manually in a browser before
   deployment; neither was independently fetchable by the available checker.
3. The contact form remains intentionally client-side `mailto:` behavior and
   requires a configured email client; it does not provide server-side delivery
   or submission confirmation.
4. No push or deployment was performed.
