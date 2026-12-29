# Note de release — Gzeu/MetalInspect

Bump sugerat din mesajele de commit: **minor** (major = schimbări incompatibile, minor = funcționalități noi, patch = corecții).
Tag sugerat: verifică local cu `git tag --sort=-v:refname | head -5` și alege următoarea versiune; dacă e primul release, începe cu v1.0.0.

## ✨ Funcționalități noi
- Embed photos with compression/thumbnails and add UI test for export (Issue #10)
- Finish UI wiring — Safe Args args class, detail ViewModel with repo flow, bind export to live data (Issue #7)
- Polish UI/UX — Safe Args id, custom list item, dark theme, content descriptions, basic accessibility (Issue #7)
- Bind list and detail screens, add basic adapter and export hook; add component styles (Issue #7)
- Add detail/editor layouts, defect item, navigation graph, and fragments (Issue #7)

## 🔧 Altele
- Add DAO, use case, and ViewModel unit tests + docs (Issue #8) (#15)
- Merge pull request #13 from Gzeu/feature/security-hardening
- Merge pull request #14 from Gzeu/feature/pdf-export
- Merge pull request #12 from Gzeu/feature/ui-ux-resources
- Merge branch 'main' into feature/ui-ux-resources
- Merge pull request #5 from Gzeu/feature/di-wiring
- Merge pull request #4 from Gzeu/feature/domain-layer-implementation
- Merge pull request #3 from Gzeu/feature/data-layer-implementation
- Add Keystore-based DB key, disable cleartext, restrict backups, and secure DI (Issue #9)
- Add SECURITY.md and PRIVACY.md (Issue #9)

