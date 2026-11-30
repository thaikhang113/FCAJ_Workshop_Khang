---
title: "Validate and package the application"
date: 2026-11-30T00:00:00+07:00
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
---

### 1. Run local checks

From the application checkout root, run each command in order and stop on failure:

```powershell
npm.cmd ci
npm.cmd run check
npm.cmd run check:security
```

`check` runs ESLint, TypeScript, Node.js tests, and the Vite build. The security script checks selected source patterns, not complete application security. Record the actual date, commit, test count, and result rather than reusing the historical 77-test result.

> **Image 5.4.2-A — to be added:** Lint, type checks, tests, build results, and source revision.

### 2. Create the Lambda package

```powershell
npm.cmd run package:aws
sam validate --lint --template-file infra/template.yaml --region ap-southeast-1
```

`scripts/package-aws.mjs` assembles `.aws-build` from an explicit runtime module list, `dist`, and production dependencies. Follow this existing packaging flow rather than substituting a different `sam build` workflow without checking its output.

| Package component | Purpose |
| --- | --- |
| `dist/index.html`, `dist/assets` | Built React frontend |
| `backend/lambda.mjs` | API Lambda entry point |
| `backend/review-worker.mjs` | Worker entry point |
| Backend/shared runtime modules | API, authorization, storage, parsers, and business logic |
| Runtime dependencies | AWS SDK and document processing libraries |

Verify `CodeUri: ../.aws-build/`. Exclude `.local`, SQLite data, personal CVs, credentials, and demo access files. Do not open secret files for screenshots.

> **Image 5.4.2-B — to be added:** Package directory structure and successful SAM validation.

### 3. Record the build

Keep revision, build time, and the deployment package manifest/hash when available. Both functions use the same CodeUri with different handlers. Compare the new package hash with AWS after deployment; do not assume it matches W62.

**Acceptance:** passing commands, existing frontend output, correct entry points, and valid template. Local checks do not establish cloud IAM, trigger, or CV-flow correctness.

### References

- [Project packaging script](https://github.com/HauTrungThanh/JD-Match-Cv/blob/2390f6897a3f830c53497370ea0a9df41a280e0e/scripts/package-aws.mjs)
- [SAM validate](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-cli-command-reference-sam-validate.html)
