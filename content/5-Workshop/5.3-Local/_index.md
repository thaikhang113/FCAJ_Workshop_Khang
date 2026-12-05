---
title: "Clone, build and run locally"
date: 2026-12-01T00:00:00+07:00
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### 1. Create a folder and clone

In **PowerShell**, run each line separately. Replace **$HOME\workshops** with a writable directory such as **D:\FCJ** if preferred. The checkout below pins the public revision used throughout the workshop.

```powershell
New-Item -ItemType Directory -Path "$HOME\workshops" -Force
```

```powershell
Set-Location "$HOME\workshops"
```

```powershell
git clone https://github.com/HauTrungThanh/Match-JD-CV.git
```

```powershell
Set-Location Match-JD-CV
```

```powershell
git switch --detach 0dd11ef787d884475cca59b8dee3d38e0ce78331
```

```powershell
git rev-parse HEAD
```

### 2. Install dependencies and start the demo

From **Match-JD-CV**, next to **package.json**:

```powershell
npm.cmd ci --ignore-scripts
```

```powershell
npm.cmd run demo
```

Wait until PowerShell prints [http://127.0.0.1:4175/](http://127.0.0.1:4175/). Keep that window open and open the address in your browser. Choose **Việc làm** (Jobs) to browse sample listings.

### 3. Sign in to the local demo

On the local site, choose **Đăng nhập** (Sign in) in the top right. Below the form, find **Đăng nhập nhanh bản demo** (Quick demo sign-in), then choose **Ứng viên demo** (Demo candidate) or **Nhà tuyển dụng demo** (Demo recruiter). You do not need to open a file or type a password.

To use the sign-in form instead, open **File Explorer → your Match-JD-CV clone → .local → demo-ui**. For example, if you cloned into **D:\FCJ**, the path is **D:\FCJ\Match-JD-CV\.local\demo-ui**.

| File | Account |
| --- | --- |
| **candidate-access.txt** | Demo candidate |
| **admin-access.txt** | Demo recruiter |

The first line of either file is the email and the second is the password. **npm.cmd run demo** creates the directory and files on your own computer on first startup. They are not part of the Git clone, and you do not need ChatGPT installed. If the folder or quick sign-in buttons are missing, check that you ran the demo next to **package.json**, that it started successfully and that your browser is on port **4175**.

### 4. Move on to AWS

Press **Ctrl+C** to stop the demo. Stay in **Match-JD-CV**, then go to [5.4 — Deploy the website to AWS]({{< relref "5-Workshop/5.4-AWS" >}}). You will rebuild the same source and create separate sample data on AWS.
