# Publish AERIS without revisiting development

## The authoritative source

The final live project is the author's corrected local Windows directory:

`E:\POWER BI WORKSPACE\AERIS_V5E_Complete_Six_Page_Intelligence_Studio\AERIS_V5E_Complete_Six_Page_Intelligence_Studio`

**Do not publish an earlier original V5-E ZIP in place of that folder.** The corrected Page 03 and Page 05 files, approved Page 01 alignment and revised baseline are not represented by the original ZIP in this chat. This package contains publication content, not a substitute PBIP.

## One short completion session

Use [FINAL_DESKTOP_SESSION.md](FINAL_DESKTOP_SESSION.md). If all four mandatory checks pass, save/close Power BI Desktop. Then copy the entire latest project into a separate personal **FINAL archive** on Windows. Keep a copy away from the public Git repo. A final archive is an archival act, not a design iteration.

## Public repository assembly

1. Create a new public GitHub repository named `aeris-airline-passenger-intelligence` (start empty; the README is already in this package). The connected GitHub integration available in this chat does not expose a **create repository** action, so it cannot independently create it here.
2. Extract this ZIP, open `AERIS_Publication_Package`, and use it as the repository worktree. Keep all `assets/` and `docs/` folders at their existing relative paths.
3. For a **source-complete** public repo, copy the final corrected `AERIS.pbip`, `AERIS.Report/`, and `AERIS.SemanticModel/` into `project/`. **Do not copy the raw CSV** or local `.pbi` caches, audit backups, machine-local settings, or older generator-produced files. Be aware the model may have an absolute `DataRoot` default; it is documented and must be reset by reproducers.
4. Commit `README.md`, assets, docs, `.gitignore`, and the approved `project/` source files if authorized for publication. Use `GITHUB_METADATA.md` to set the description, topics and website.
5. In the README, check that hero image, six screenshots and technical SVG render; the links are relative and do not rely on external image hosting.
6. Add the public GitHub repository URL to `portfolio/PORTFOLIO_ENTRY.md` and the deployed portfolio's project collection. The existing portfolio source of truth is `src/projects.js` in `anandhu-portfolio`, a connected **private** repository; this package includes a matching entry specification rather than modifying a live portfolio before the new public repository exists.
7. Publish the LinkedIn text after the repository URL resolves. A release tag is optional and should describe the final archived PBIP, not claim that full Desktop export or unsupported tests ran.

## Minimal PowerShell Git commands (run in the extracted publication directory)

```powershell
git init -b main
git remote add origin https://github.com/anandhusuresh04/aeris-airline-passenger-intelligence.git
git add README.md .gitignore .gitattributes assets docs project GITHUB_METADATA.md FINAL_DESKTOP_SESSION.md PUBLICATION_GUIDE.md portfolio
git commit -m "Publish AERIS airline passenger intelligence studio"
git push -u origin main
```

If `project/` is not yet populated, omit it from `git add` and publish documentation first. The raw CSV must not be committed. If GitHub's repository wizard creates an initial commit, clone that repository first or reconcile histories rather than force-pushing.
