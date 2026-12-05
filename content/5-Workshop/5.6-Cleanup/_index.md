---
title: "Clean up the resources you created"
date: 2026-12-02T00:00:00+07:00
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

⚠️ **Confirm the account, region and names of the two stacks you created in 5.4.** Cross-check their **Outputs** before deleting. In a shared account, do not select resources created by other people.

### 1. Empty the lab CV bucket

Under **CloudFormation → application stack → Outputs**, note **CvBucketName**.

![Find the exact CV bucket name in the application stack Outputs](../../images/jd-match-cv/workshop/annotated/5-4-3-b-app-stack-outputs.png)

Open **S3 → Buckets**, open the bucket matching **CvBucketName**, and check the **Objects** tab. If you have not uploaded a CV to the lab, the bucket may already be empty. If you selected **Empty** and see **No objects found in bucket**, choose **Cancel** and continue to section 2.

If the CV bucket contains files, back up anything you want to keep and return to **Buckets**. Select the correct CV bucket, choose **Empty**, enter `permanently delete`, and choose **Empty** to confirm.

### 2. Delete the application stack

In **CloudFormation → Stacks**, select your application stack. In the top action bar choose **Delete** or **Delete stack**.

![Location of the delete button in the stack header](../../images/jd-match-cv/workshop/annotated/5-6-open-delete-guide.png)

In the confirmation box, verify the name again, type the stack name if AWS asks, then select **Delete stack** at the bottom right. Monitor **Events** until **DELETE_COMPLETE**. If you see **DELETE_FAILED**, read the reason in **Events**, resolve the blocker and retry. Do not retain resources if you intend to remove the entire lab.

![Location of the name field and Delete stack button](../../images/jd-match-cv/workshop/annotated/5-6-confirm-delete-guide.png)

After a successful deletion, CloudFormation removes the emptied CV bucket and the resources it manages, including Lambda, the DynamoDB table and any enabled CV processing resources.

### 3. Delete the artifact stack and retained bucket

In **CloudFormation → Stacks**, select your **jd-match-cv-artifacts** stack (1), then open the **Outputs** tab (2). Copy the bucket name from the **Value** column in the **ArtifactBucketName** row.

![Open the artifact stack Outputs and find the ArtifactBucketName value](../../images/jd-match-cv/workshop/annotated/5-6-artifact-stack-outputs.png)

In the stack toolbar, choose **Delete stack**, confirm and wait for **DELETE_COMPLETE**. The template sets **DeletionPolicy: Retain**, so the S3 bucket survives stack deletion.

To remove the entire lab, go to **S3 → Buckets** and open the bucket matching **ArtifactBucketName**. The **Objects** tab shows **jd-match-cv-lambda.zip**, the package uploaded in section 5.4.3. Download a copy first if you still need it.

![Artifact bucket containing jd-match-cv-lambda.zip](../../images/jd-match-cv/workshop/annotated/5-6-artifact-bucket-zip.png)

Return to **Buckets**, select the correct artifact bucket (1), and choose **Empty** in the toolbar (2).

![Select the artifact bucket and choose Empty](../../images/jd-match-cv/workshop/annotated/5-6-artifact-bucket-select-empty.png)

On the **Empty bucket** page, verify the bucket name, enter `permanently delete`, then choose **Empty** at the bottom right to delete all files. When the bucket is empty, return to **Buckets**, select the matching artifact bucket, choose **Delete** in the toolbar, and confirm the bucket name. Wait for S3 to finish.

### 4. Remove templates uploaded through CloudFormation

Open **S3 → Buckets → General purpose buckets**. The **All AWS Regions** label means this list includes the account's buckets across regions. Match the full bucket name you recorded from **Template URL**, then click the **name** of the `cf-templates-*` bucket that matches your lab.

![General purpose buckets list and the template bucket to open](../../images/jd-match-cv/workshop/annotated/5-6-template-bucket-open.png)

On the **Objects** tab, match the full object keys from **Template URL** and select each lab copy of **artifacts.yaml** and **template.console.yaml** (1). Choose **Delete** in the toolbar (2). If you uploaded several copies, check each one before selecting it.

![Select the individual lab template files, then choose Delete](../../images/jd-match-cv/workshop/annotated/5-6-template-objects-select.png)

On the **Delete objects** page, review the **Specified objects** list (1), enter `permanently delete` when AWS asks for confirmation (2), then choose **Delete objects** (3).

![Review the files, enter the confirmation phrase, and choose Delete objects](../../images/jd-match-cv/workshop/annotated/5-6-template-objects-confirm.png)

Wait for S3 to finish. If the bucket has **Versioning** enabled, use **Show versions** to inspect and delete the relevant versions and delete markers for those exact object keys. Keep the `cf-templates-*` bucket and templates used by other stacks.

### 5. Clean up CloudShell and local files

If you used CloudShell in section 5.4.5, open **CloudShell** in the same region. Run each command separately. Return to your home directory and verify the lab path before deleting it:

```bash
cd "$HOME"
```

```bash
ls -ld -- "$HOME/Match-JD-CV-lab"
```

If this is your dedicated lab clone and you have saved anything you need, delete it along with the temporary configuration in **.local** and the lab's `app-access.json`. Enter `y` only if the prompt refers to your lab folder:

```bash
rm -rI -- "$HOME/Match-JD-CV-lab"
```

Run `ls -ld -- "$HOME/Match-JD-CV-lab"` again. **No such file or directory** confirms the folder is gone. Keep the CloudShell environment and any other folders.

On Windows, open **File Explorer → Downloads** and delete the `app-access.json` downloaded for this lab.

### 6. Verify cleanup

In **CloudFormation → Stacks → Filter status**, select **Deleted**. Find both lab stacks by name and check the **Status** column: both should show **DELETE_COMPLETE**.

![Deleted filter and DELETE_COMPLETE status for both lab stacks](../../images/jd-match-cv/workshop/annotated/5-6-verify-stacks-deleted.png)

If you manually created resources outside the two stacks, such as log groups or backups, check them and remove only resources you can verify belong to this lab. Keep production and shared resources.
