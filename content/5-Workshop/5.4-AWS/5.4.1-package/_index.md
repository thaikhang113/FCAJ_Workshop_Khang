---
title: "Build and package the application"
date: 2026-11-30T00:00:00+07:00
weight: 1
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.2-package/"]
pre: " <b> 5.4.1. </b> "
---

### 1. Build the frontend and prepare the Lambda code

Open **PowerShell** in the **Match-JD-CV** clone from [5.3]({{< relref "5-Workshop/5.3-Local" >}}). If you have not installed dependencies, run:

```powershell
npm.cmd ci --ignore-scripts
```

Build the frontend:

```powershell
npm.cmd run build
```

After the build succeeds, package the Lambda code:

```powershell
npm.cmd run package:aws
```

When you see **AWS artifact ready**, open **Match-JD-CV → .aws-build** in File Explorer.

### 2. Create the ZIP in File Explorer

1. Open the **.aws-build folder itself**. Select all its contents, including **backend**, **dist**, **node_modules**, **shared** and the JSON files.
2. Right-click and choose **Compress to ZIP file** in Windows 11. If absent, choose **Show more options → Send to → Compressed (zipped) folder**.
3. Name it **jd-match-cv-lambda.zip**. Open the ZIP in File Explorer: **backend** and **dist** must be at the root. If the ZIP contains an outer **.aws-build** directory, recreate it from the **contents** of that folder.

Keep the ZIP file. Create the artifact bucket in [section 5.4.2]({{< relref "5-Workshop/5.4-AWS/5.4.2-artifacts" >}}), then upload the ZIP to S3 as described in [section 5.4.3]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}).
