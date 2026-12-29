# FastFree ERP Web

Public GitHub Pages host for the **FastFree ERP** web frontend:
**https://erp.fastfree.cloud/**

- The ERP Studio frontend is built from the private source repo
  (`FastFreeCloud/fastfree`, app `apps/fastfree_erp`) by
  [`.github/workflows/fastfree_erp_web.yml`](.github/workflows/fastfree_erp_web.yml)
  as a static Flet web app (Pyodide, no server) and deployed to GitHub Pages.
- No application source code lives in this repo — only the Pages workflow
  and repo docs. The private source is checked out read-only during the
  build with `SOURCE_READ_TOKEN`.
- Architecture: one public frontend, many independent backends. Every PC
  runs its own local Dox backend (`http://127.0.0.1:8081`) with its own
  database; the user opens the same `https://erp.fastfree.cloud` URL and
  points it at the local backend in the connection settings screen.
- The backend answers browser CORS preflights, including
  `Access-Control-Allow-Private-Network` (Private Network Access), so the
  public page may call the loopback backend.

## Re-publish

The site rebuilds on every push to `master` that changes the workflow
file, or manually:

```bash
gh workflow run fastfree_erp_web.yml -R FastFreeCloud/fastfree_erp
```
