---
title: "Create the artifact stack and bucket"
date: 2026-12-02T00:00:00+07:00
weight: 2
chapter: false
aliases: ["/5-workshop/5.4-aws/5.4.3-artifacts/"]
pre: " <b> 5.4.2. </b> "
---

### 1. Create the artifact stack in the CloudFormation console

The artifact stack creates the S3 bucket that holds the deployment ZIP. CloudFormation creates and names the bucket from **artifacts.yaml**.

Open the [AWS Management Console](https://console.aws.amazon.com/), choose **Asia Pacific (Singapore)** in the Region menu, then search for **CloudFormation** using the search box in the AWS toolbar.

![Select the CloudFormation service](../../../images/jd-match-cv/workshop/annotated/5-4-4-1-cloudformation-search.png)

In **CloudFormation**, choose **Stacks** in the left sidebar. Click **Create stack** in the top right and select **With new resources (standard)**.

![Create stack in the top right of the Stacks page](../../../images/jd-match-cv/workshop/annotated/5-4-1-open-create-stack.png)

Select **Choose an existing template (1) → Upload a template file (2)**.

![(1) Choose an existing template; (2) select Upload a template file](../../../images/jd-match-cv/workshop/annotated/5-4-1-choose-stack-template.png)

Click **Choose file (3)**. In the Windows file picker, go to the folder where you cloned the project, then open **Match-JD-CV → infra**, select **artifacts.yaml**, and click **Open**. If you already have **Match-JD-CV** open in the picker, you can paste this relative path into **File name**:

```text
infra\artifacts.yaml
```

![(3) Click Choose file to open the file picker](../../../images/jd-match-cv/workshop/annotated/5-4-1-upload-artifacts-template.png)

When CloudFormation shows **artifacts.yaml** as the selected file, click **Next (4)** in the bottom right.

![CloudFormation shows artifacts.yaml; click Next (4) to open stack details](../../../images/jd-match-cv/workshop/annotated/5-4-1-artifacts-template-selected.png)

On **Specify stack details**, under **Provide a stack name**, enter **jd-match-cv-artifacts** in **Stack name**:

```text
jd-match-cv-artifacts
```

If **jd-match-cv-artifacts** is already in use, add a unique suffix, such as **jd-match-cv-artifacts-practice01**, and use that name in the following steps.

There are no parameters to enter for **artifacts.yaml**. Click **Next** in the bottom right.

![Stack name field and Next button on Specify stack details](../../../images/jd-match-cv/workshop/annotated/5-4-1-specify-stack-name.png)

On **Configure stack options**, keep the default settings for the artifact stack.

![Configure stack options is active in the left sidebar](../../../images/jd-match-cv/workshop/annotated/5-4-1-configure-stack-options.png)

Scroll to the bottom of **Configure stack options** and click **Next** in the bottom right to open **Review and create**.

![Next in the bottom right of Configure stack options](../../../images/jd-match-cv/workshop/annotated/5-4-1-configure-stack-options-next.png)

On **Review and create**, check that **Template → Template URL** ends in **artifacts.yaml**. Under **Provide a stack name**, check that **Stack name** is **jd-match-cv-artifacts** or the suffixed name you entered.

Save the S3 bucket name and object key (the full path within the bucket) from **Template URL** privately so you can find the exact file during cleanup in section 5.6.

![Review and create: artifacts.yaml at the end of Template URL and the stack name under Provide a stack name](../../../images/jd-match-cv/workshop/annotated/5-4-2-review-artifact-stack.png)

Once both values match, scroll to the bottom of **Review and create** and click **Submit** in the bottom right to create the stack and bucket.

### 2. Read the bucket name from the stack

In **CloudFormation → Stacks**, find **jd-match-cv-artifacts** (or the suffixed name you chose), then click the stack name to open its details. Its status may initially show **CREATE_IN_PROGRESS**.

![jd-match-cv-artifacts being created in CloudFormation → Stacks](../../../images/jd-match-cv/workshop/annotated/5-4-2-artifact-stack-in-progress.png)

On the stack details page, select **Events**. Wait for the event whose **Logical ID** is the stack name to show **CREATE_COMPLETE**. The image below shows the tab and status to check.

![Events tab and CREATE_COMPLETE status for jd-match-cv-artifacts](../../../images/jd-match-cv/workshop/annotated/5-4-2-artifact-stack-events-complete.png)

If creation fails, open the first failed event and read **Status reason**.

Open **Outputs** for that stack. Find the row with the **ArtifactBucketName** key and copy its **Value** for the S3 upload in the next step.

![Outputs tab and ArtifactBucketName key](../../../images/jd-match-cv/workshop/annotated/5-4-3-artifact-output-key.png)

Next: [5.4.3 — Upload the package and create the website stack]({{< relref "5-Workshop/5.4-AWS/5.4.3-deploy" >}}).
