## Watch me do the lab HERE

https://www.loom.com/share/23828f6901ce4a2583f16273927dbffc

# Lab 01 — Hosting Your First Static Website in Azure

Azure Blob Storage · Static Website Hosting · Serverless Web Hosting · Beginner Cloud Deployment

**Author:** Nabil Ibrahim
**Difficulty:** Beginner
**Estimated Time:** 30 Minutes
**Platform:** Microsoft Azure
**Service Model:** PaaS / Serverless
**Primary Service:** Azure Storage Account

---

## Overview

In this lab, I deployed my first public-facing website in Microsoft Azure using **Azure Blob Storage Static Website Hosting**.

Instead of creating and managing a traditional web server, I used an Azure Storage Account to host a simple static HTML page. This introduced the concept of **Platform as a Service** and **serverless hosting**, where Azure manages the infrastructure and I focus on the website content.

The final result was a working public website hosted from the `$web` container inside an Azure Storage Account.

---

## Architecture Diagram

```text
                         INTERNET USER
                              │
                              ▼
                    Public Website Endpoint
        https://<storage-account>.web.core.windows.net
                              │
                              ▼
                    Azure Storage Account
                              │
                              ▼
                       $web Container
                              │
                              ▼
                         index.html
```

### Architecture Flow

```text
User Browser → Azure Static Website Endpoint → Storage Account → $web Container → index.html
```

> Key Concept: Azure Blob Storage can host static website files without requiring a virtual machine, web server, or application server.

---

## Objectives

By completing this lab, I was able to:

* Create an Azure Resource Group
* Deploy an Azure Storage Account
* Enable Static Website Hosting
* Upload an `index.html` file to the `$web` container
* Access the website through the Azure-generated public endpoint
* Understand basic serverless web hosting in Azure
* Practice cloud resource cleanup after lab completion

---

## Why This Lab Matters

| Area                | Real-World Relevance                                                           |
| ------------------- | ------------------------------------------------------------------------------ |
| Cloud Fundamentals  | Demonstrates how Azure resources are created and organized                     |
| Web Hosting         | Shows how static websites can be hosted without managing servers               |
| Serverless Concepts | Introduces Azure-managed infrastructure                                        |
| Cost Awareness      | Uses a lightweight service instead of a full virtual machine                   |
| Security Awareness  | Shows that public endpoints must be handled carefully                          |
| Portfolio Value     | Provides a beginner-friendly Azure project that can be explained in interviews |

---

## Prerequisites

Before starting this lab, I needed:

* An active Azure subscription
* Access to the Azure Portal
* A basic text editor such as Notepad, TextEdit, or VS Code
* Basic familiarity with HTML
* Completed Week 1 Azure video modules

---

## Lab Variables and Naming Conventions

| Resource            | Value                 |
| ------------------- | --------------------- |
| Resource Group      | `rg-lab01-[yourname]` |
| Location            | `East US`             |
| Storage Account     | `stlab01[yourname]`   |
| Website Container   | `$web`                |
| Homepage File       | `index.html`          |
| Optional Error Page | `404.html`            |

> Storage Account names must be globally unique, lowercase, and contain only letters and numbers.

---

## Step 1 — Create the Resource Group

The first step was creating a dedicated resource group for the lab.

A resource group helps organize related Azure resources in one place. It also makes cleanup easier because deleting the resource group removes all resources inside it.

### Configuration

| Setting             | Value                 |
| ------------------- | --------------------- |
| Resource Group Name | `rg-lab01-[yourname]` |
| Region              | `East US`             |

### Steps

1. Sign in to the Azure Portal.
2. Search for **Resource Groups**.
3. Select **Create**.
4. Enter the resource group name.
5. Select **East US** as the region.
6. Click **Review + create**.
7. Click **Create**.

---

## Step 2 — Create the Storage Account

Next, I created an Azure Storage Account to host the static website files.

### Configuration

| Setting              | Value                             |
| -------------------- | --------------------------------- |
| Resource Group       | `rg-lab01-[yourname]`             |
| Storage Account Name | `stlab01[yourname]`               |
| Region               | `East US`                         |
| Performance          | `Standard`                        |
| Redundancy           | `Locally-redundant storage (LRS)` |

### Why LRS?

Locally-redundant storage was selected because it is the lowest-cost redundancy option and is appropriate for a beginner lab environment.

---

## Step 3 — Enable Static Website Hosting

After the Storage Account was created, I enabled the Static Website feature.

### Configuration

| Setting             | Value        |
| ------------------- | ------------ |
| Static Website      | `Enabled`    |
| Index Document Name | `index.html` |
| Error Document Path | `404.html`   |

After saving the configuration, Azure generated a **Primary endpoint URL**.

This URL became the public address of the website.

Example format:

```text
https://stlab01yourname.z13.web.core.windows.net/
```

---

## Step 4 — Create the Website File

I created a simple HTML file named `index.html`.

```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Cloud Site</title>
    <style>
        body {
            font-family: sans-serif;
            text-align: center;
            margin-top: 50px;
            background-color: #f0f0f0;
        }

        h1 {
            color: #0078d4;
        }
    </style>
</head>
<body>
    <h1>Hello from the Cloud!</h1>
    <p>This site is hosted on Azure Blob Storage.</p>
    <p>Deployed by: Nabil Ibrahim</p>
</body>
</html>
```

The file was saved locally as:

```text
index.html
```

> Important: Azure is case-sensitive. The file must be named exactly `index.html`.

---

## Step 5 — Upload Content to the `$web` Container

When Static Website Hosting was enabled, Azure automatically created a special container named `$web`.

This container stores the website files.

### Upload Steps

1. Open the Storage Account.
2. Go to **Containers**.
3. Open the `$web` container.
4. Click **Upload**.
5. Select the `index.html` file.
6. Click **Upload**.

Once uploaded, the file became available through the public static website endpoint.

---

## Step 6 — Validate the Website

To validate the deployment, I opened a browser and pasted the Primary endpoint URL.

Expected result:

```text
Hello from the Cloud!
This site is hosted on Azure Blob Storage.
Deployed by: Nabil Ibrahim
```

Seeing the page load successfully confirmed that the static website was deployed and accessible from the internet.

---

## Security Notes

Although this is a beginner lab, there are still important cloud security takeaways.

### Public Endpoint Awareness

Static website hosting creates a public endpoint.

Anything uploaded to the `$web` container is intended to be publicly accessible.

Do not upload:

* Passwords
* Secrets
* Private keys
* Internal documents
* Sensitive business files

---

### Least Privilege Access

Only users who need to manage the Storage Account should have access.

Recommended practice:

* Avoid unnecessary Owner access
* Use role-based access control
* Separate lab resources from production resources
* Delete unused resources after testing

---

### Cost and Cleanup Awareness

Even small cloud labs should be cleaned up when finished.

This helps prevent:

* Unnecessary charges
* Forgotten public endpoints
* Unused cloud resources
* Poor cloud hygiene

---

## Troubleshooting

### Issue: 404 — The Requested Content Does Not Exist

Possible causes:

* The file was not named exactly `index.html`
* The file was uploaded to the wrong container
* Static Website Hosting was not enabled
* The wrong endpoint URL was used

Fix:

* Confirm the file name is exactly `index.html`
* Confirm it is uploaded to the `$web` container
* Confirm Static Website Hosting is enabled
* Recopy the Primary endpoint URL

---

### Issue: Storage Account Name Is Already Taken

Azure Storage Account names must be globally unique across all of Azure.

Fix:

Add numbers or initials to make the name unique.

Example:

```text
stlab01nabil99
```

---

## Cleanup

After completing the lab, I deleted the resource group to remove all resources created for this project.

### Cleanup Steps

1. Go to **Resource Groups**.
2. Select `rg-lab01-[yourname]`.
3. Click **Delete resource group**.
4. Type the resource group name to confirm.
5. Click **Delete**.

Deleting the resource group removes the Storage Account, `$web` container, uploaded files, and the public website endpoint.

---

## Skills Demonstrated

This lab demonstrates hands-on experience with:

* Azure Portal navigation
* Azure Resource Groups
* Azure Storage Accounts
* Azure Blob Storage
* Static Website Hosting
* Serverless web hosting
* HTML file deployment
* Public endpoint validation
* Basic Azure security awareness
* Cloud resource cleanup

---

## What I Learned

This lab helped me understand how Azure can host static websites without traditional servers.

Key takeaways:

* Static websites can be hosted directly from Azure Blob Storage
* Azure automatically creates a `$web` container for static website hosting
* The `index.html` file is used as the default homepage
* The Primary endpoint URL is the public website address
* Public cloud resources must be handled carefully
* Cleaning up resources is part of good cloud security and cost management

---

## Portfolio Summary

Deployed a public static website in Microsoft Azure using Azure Blob Storage Static Website Hosting. Created a resource group, provisioned a storage account, enabled static website hosting, uploaded an `index.html` file to the `$web` container, validated the public website endpoint, and cleaned up the lab resources after completion.

---

## Resume Bullet

* Deployed and documented a serverless static website in Microsoft Azure using Azure Blob Storage, configured Static Website Hosting, uploaded HTML content to the `$web` container, validated public endpoint access, and performed resource cleanup to demonstrate foundational Azure cloud hosting skills.

---

## Recommended Repository Structure

```text
azure-static-website-lab/
│
├── README.md
│
├── website/
│   └── index.html
│
├── diagrams/
│   └── architecture-diagram.md
│
└── screenshots/
    ├── 01-resource-group.png
    ├── 02-storage-account.png
    ├── 03-static-website-enabled.png
    ├── 04-web-container.png
    ├── 05-index-html-uploaded.png
    └── 06-website-validation.png
```

---

## Screenshots to Include

To make this project stronger on GitHub, I would include screenshots of:

1. Resource group created
2. Storage Account overview
3. Static Website Hosting enabled
4. `$web` container
5. Uploaded `index.html` file
6. Working website in browser
7. Resource group cleanup screen

---

## Disclaimer

This lab was completed for educational and portfolio purposes. It demonstrates beginner-level Azure hosting concepts and should be further reviewed before being used in a production environment.
