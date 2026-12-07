# Portfolio Audit

Date: 2026-12-07

## Scope and source of truth

The repository, source components, public assets, Vite base configuration,
GitHub Pages workflow configuration, and supplied `public/Sanket_Khatkale_Resume.pdf`
were reviewed before implementation. The supplied PDF is the newer resume asset
already present in the working tree and was retained at the requested filename.

The PDF states Software Developer, `sanketkhatkale07@gmail.com`, expected 2027
graduation, 8.1/10 CGPA, SSC 96.40%, HSC 70.00%, and projects including
CropCare and ResolveAI.

## Findings, root causes, and resolutions

| Issue | Root cause | Resolution |
| --- | --- | --- |
| Resume buttons failed on GitHub Pages | Absolute-root PDF paths ignored the Vite base path | Both links use `import.meta.env.BASE_URL` and the exact existing PDF filename |
| Duplicate `about` IDs | Hero and About both used `id="about"` | Hero is now `home`; About remains `about`; footer and hash navigation now have a valid home target |
| SUVIDHA was stale | Project data had an outdated project and unverified generic GitHub URL | Replaced with ResolveAI and its supplied repository URL; no live demo invented |
| Project order and emphasis were stale | Array order and `featured` flags were outdated | Order is CropCare, ResolveAI, Library Management System; first two are featured |
| Desktop-only navigation | Navbar had no mobile interaction model | Added an accessible mobile menu below the `sm` breakpoint; desktop layout remains the existing horizontal pill |
| Contact details were stale | Form and CTAs used the previous email | Synchronized to `sanketkhatkale07@gmail.com`; validation now checks trimmed values, name length, and message length |
| Contact behavior was unclear | Form only redirected to `mailto:` without communicating behavior | Added visible status/help text explaining that the visitor’s default email app is opened and no server-side send occurs |
| Missing/stale skill coverage | AI, FastAPI, and SQLite were absent | Added AI & Generative AI category and placed FastAPI/SQLite in relevant categories |
| Missing favicon target | `favicon.png` was referenced but did not exist | Switched to the existing `public/favicon.svg` with a relative URL compatible with the base path |
| Case-sensitive deployment risk | App imported `./components/Resume` while the directory is `Components` | Corrected import casing for GitHub Pages/Linux builds |

## Link and asset audit

- Verified in source: GitHub profile, CropCare repository, ResolveAI repository,
  mailto links, section hashes, resume filename, profile image, and favicon.
- Library Management System has no verified repository or live URL, so its
  project buttons are hidden.
- ResolveAI has no live URL provided by the user, so no live-demo button is shown.
- The existing CropCare live URL is retained from the original project data.
- The available external checker resolved the GitHub profile and both GitHub
  repositories. It could not independently fetch LinkedIn or the GitHub Pages
  demo, so those are recorded as not independently verified, not silently
  replaced or marked as valid.

## Academic verification flag

The previous portfolio showed CGPA 8.5 while the supplied newer resume shows
8.1/10. The implementation uses 8.1 to match the supplied resume source of
truth, but the discrepancy remains flagged for Sanket’s final verification.
SSC 96.40%, HSC 70.00%, and expected graduation year 2027 match the supplied
resume.
