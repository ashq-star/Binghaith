# Travel Docs — Visa Section (Prototype)

Prototype static site with:
- Public UI (index.html): passport selector, country list, search, details, printable checklist
- Admin UI (admin.html): import/export JSON & CSV, preview
- Seed data: data/seed.json (IN, US, PK sample entries)
- CSV template: data/template.csv

How to run locally
1. Clone the repo and checkout a branch:
   git checkout -b visa-binghaith
2. Add the files (copy the provided files into the repo)
3. Commit and push:
   git add .
   git commit -m "feat: add travel-docs prototype"
   git push -u origin visa-binghaith
4. Serve locally (simple HTTP server required for fetch to work):
   python3 -m http.server 8000
   Open: http://localhost:8000

How to deploy
- GitHub Pages: push the branch and create a pull request into `main`, then merge. Configure GitHub Pages in repo settings (if serving from main / gh-pages).
- Netlify / Vercel: connect the repo and point to the desired branch.

Notes & next steps (recommended)
- This is a client-side prototype. For authoritative, full global coverage and to avoid stale or incorrect advice, integrate IATA Timatic in a server-side backend:
  - Add a server that queries Timatic using credentials stored in environment variables (do NOT commit keys).
  - Cache results server-side with configurable TTL (e.g., 24 hours) and show `last_verified_at` and `source_name` (e.g., "Timatic").
  - Implement required attribution and license compliance per IATA.
- Secure the admin page before production (authentication, IP allowlist, or VPN).
- Data schema: see fields used in `data/seed.json`. Expand fields as required by Timatic mapping.

If you want, I can:
- Integrate a minimal server for Timatic (Java Spring Boot) that reads TIMATIC_KEY from env and seeds the data (now included in `backend/`).
- Add authentication for admin.
- Perform a full global seed after you provide Timatic access and license details.

This prototype was generated to be easy to modify and extend. Enjoy!

---

Continuous integration

This repository now includes a GitHub Actions workflow that builds and tests the Java backend, performs static site smoke checks, and runs a minimal integration health check: `.github/workflows/ci.yml`.

Run the included script to create the same branch and files locally and push to your remote:

```bash
bash scripts/create-prototype.sh
```

If you prefer, create the branch manually and copy the files instead.