---
title: "Local implementation"
date: 2026-11-30T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Step 1 — Get the recorded source

Run in an empty parent directory. Clone creates a local folder; it does not deploy AWS.

```powershell
git clone https://github.com/HauTrungThanh/JD-Match-Cv.git
cd JD-Match-Cv
git checkout 2390f6897a3f830c53497370ea0a9df41a280e0e
node --version
npm.cmd ci --ignore-scripts
npm.cmd run check
npm.cmd run demo
```

Open [http://127.0.0.1:4175/](http://127.0.0.1:4175/). Demo generates fictional data and local accounts on the receiving machine. It does not copy the author's DB/CVs or prove cloud authorization. The recorded quality checks for this revision include 77 successful tests.

### Step 2 — Public browsing

Use search, location/experience filters, pagination and company details. Open the same JD from a card and verify publication/deadline consistency. Public payloads must omit private criteria and candidate data.

### Step 3 — Candidate workflow

Use the local demo candidate. View the profile before editing; check the separate CV library and recommendation opt-in (off by default). Submit a synthetic PDF to a JD, retain its application ID, and inspect the JD snapshot/status. No CV truthfulness or semantic-model accuracy is established by a successful upload.

### Step 4 — HR workflow

Switch to local HR demo. Filter the long demo job list, open an application, view authorized profile information and the CV for that application. Advance a status; attempting to return to a prior milestone must be rejected. A real HR account must remain company-scoped; demo breadth is not a production permission policy.

### Step 5 — Capture authentic evidence

Record the source revision, Node.js version, execution time, synthetic PDF size and step results. Save screenshots and check logs after running the workflow, removing personal data before sharing.

### Troubleshooting

| Symptom | Check |
|---|---|
| Node SQLite/module errors | Use Node >=22.13 and the pinned lockfile. |
| Port already used | Inspect the process before stopping it; use documented --port on npm start for another port. |
| No demo shortcut on cloud | Expected: cloud demo bypass is disabled; use an authorized account. |
| PDF has no usable text | A scanned/encrypted/malformed file may require manual review; OCR is not claimed. |
| Old cloud UI | R54/R55 are local-only in the recorded cloud version; do not assume sync. |

### References

- [Pinned README](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/README.md)
- [R55 UI record](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/docs/verification/2026-11-30-r55-ui.md)
