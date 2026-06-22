# CST8921 – Cloud Industry Trends

## Lab 6 (Level 2): Code-First Static Web Delivery on Azure

**Student:** Sara Mirzaei 
**Course:** CST8921 – Cloud Industry Trends 
**Lab:** Lab 6 – Code-First Static Web Delivery on Azure 
**Date:** June 2026 

---

# Objective

The objective of this lab was to implement a modern cloud-native static website deployment using a code-first approach rather than manual portal configuration. The lab demonstrated how infrastructure can be provisioned programmatically using the Azure SDK for Python, how static website hosting can be configured through data-plane APIs, how static assets can be deployed with proper content types and caching policies, how dynamic functionality can be added through Azure Functions, and how content can be distributed globally using Azure Front Door. The lab also demonstrated infrastructure cleanup through idempotent automation scripts.

---

# Architecture Overview

The solution consisted of the following components:

* Azure Storage Account hosting a static website
* Azure Functions providing a dynamic API endpoint
* Azure Table Storage storing visit counts
* Azure Front Door providing global edge delivery
* Azure SDK for Python provisioning and deployment scripts

Architecture Flow:

Browser → Azure Front Door → Azure Static Website

Browser → Azure Function API → Azure Table Storage

---

# Part A – Authentication and RBAC

The lab used DefaultAzureCredential for authentication. DefaultAzureCredential automatically attempts multiple authentication methods and uses the first successful credential source.

Azure separates permissions into two categories:

**Control Plane**

Control plane permissions are used to create, update, and delete Azure resources. These permissions are typically granted through Contributor or Owner roles.

**Data Plane**

Data plane permissions are used to access data inside Azure resources. In this lab, Storage Blob Data Owner permissions were required to upload website files and configure static website hosting.

Although static website hosting appears to be a configuration setting, it is implemented through Blob Service properties and therefore requires data-plane permissions.

---

# Part B – Infrastructure Provisioning

The resource group and storage account were created programmatically using the Azure Management SDK.

The script provision.py performed the following tasks:

* Created the resource group
* Created a StorageV2 account
* Enabled HTTPS-only access
* Enforced TLS 1.2
* Disabled anonymous public blob access

The Azure SDK uses a Long Running Operation (LRO) model because storage account creation may take several minutes. Instead of blocking the request, Azure returns a poller object which can be monitored until completion.

Disabling anonymous blob access improves security by preventing direct public access to blob containers while still allowing access through the dedicated static website endpoint.

### Screenshot 1 – provision.py Output

<img width="975" height="144" alt="image" src="https://github.com/user-attachments/assets/2b0a410b-5905-47f2-89f8-c3b5d1f4082e" />

---

# Part C – Static Website Configuration

Static website hosting was enabled using the Azure Storage Blob SDK.

The configuration specified:

* index.html as the default document
* 404.html as the custom error page

A key issue identified during the lab involved the parameter:

error_document404_path

Using the incorrect parameter name:

error_document_404_path

does not generate an error but silently ignores the value. This issue can be detected by reading the configuration back using get_service_properties() and verifying the values.

### Screenshot 2 – Static Website Enabled

<img width="975" height="92" alt="image" src="https://github.com/user-attachments/assets/27f28495-bd1a-441d-a030-28f2f2416832" />

---

# Part D – Static Website Development

Three website files were created:

* index.html
* config.js
* 404.html

The website displays a visit counter that is populated through an API call to Azure Functions.

At this stage the API was not yet deployed, therefore the page displayed "API unavailable."

---

# Part E – Static Website Deployment

Website assets were uploaded programmatically using the Blob SDK.

The deployment script assigned proper MIME content types to uploaded files.

Examples:

* text/html for HTML files
* application/javascript for JavaScript files

Cache policies were configured as follows:

* HTML files: Cache-Control = no-cache
* Static assets: Cache-Control = public, max-age=31536000, immutable

HTML files use no-cache to ensure browsers always check for updated content. Static assets use aggressive caching to improve performance and reduce bandwidth consumption.

### Screenshot 3 – Website Hosted from Storage Endpoint

<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/2c614c2d-1fc6-496e-86c6-3d701e658517" />

### Screenshot 4 – Browser Network Tab Showing Failed API Call

<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/ebd8b58e-d2c5-4139-a8fd-3cd4828dc3e3" />

## Content-Type Experiment

The content_settings section was temporarily removed from deploy.py.

Without content settings, Azure uploaded files using the default MIME type application/octet-stream. As a result, browsers attempted to download the file.

After restoring content_settings, the browser correctly rendered the HTML page.

### Screenshot 5 – Broken Content-Type Deployment

<img width="975" height="587" alt="image" src="https://github.com/user-attachments/assets/4f7abc17-5bc5-49cb-b96c-f63b0f53873e" />

---

# Part F – Serverless API Integration

An Azure Function was created using the Python v2 programming model.

The function:

* Received HTTP GET requests
* Stored visit counts in Azure Table Storage
* Returned JSON responses
* Enabled browser access through CORS

Example response:

{
"count": 5
}

The front-end website called the function using JavaScript fetch().

## CORS Explanation

Browsers enforce the Same-Origin Policy, which blocks requests to different origins unless the server explicitly allows them. The Azure Function returned the Access-Control-Allow-Origin header, permitting browser access. CORS is enforced by browsers rather than the server itself.

### Screenshot 7 – Azure Function Running

<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/0ddeb622-28a6-4e29-b07c-2c6d1d1e409f" />

### Screenshot 8 – Working Visit Counter

<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/ceb9d361-491f-4a3e-a201-762cb93b5f7f" />

### Screenshot 9 – Successful API Call in Network Tab

<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/13dca13f-100a-4e2f-b3f9-b0dc0e469fbb" />

---

# Part G – Azure Front Door

Azure Front Door was configured to provide global edge delivery.

The origin was configured using the static website endpoint:

cst8921lab6sara26.z9.web.core.windows.net

During implementation, Azure Front Door creation was blocked on the student subscription. To complete the lab, Front Door was created in a second Azure subscription while continuing to use the original static website endpoint as the origin.

After configuration, the website was successfully accessible through the Azure Front Door endpoint.

### Screenshot 10 – Azure Front Door Endpoint

<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/b8cb1929-26ad-465b-b6cd-911866df9a41" />

### Screenshot 11 – Front Door Cache Purge

<img width="975" height="579" alt="image" src="https://github.com/user-attachments/assets/f37026e3-f9a5-40d7-8204-eda397475d5d" />

## Cache Discussion

Even though HTML files use Cache-Control: no-cache, edge services may still temporarily cache content. Purging forces Azure Front Door to immediately refresh cached content and retrieve the latest version from the origin.

---

# Part H – Cleanup

An idempotent cleanup script was created to remove Azure resources automatically.

The script first checks whether the resource group exists and only deletes it when necessary.

Running the script multiple times produces the same final state and therefore satisfies the definition of idempotency.

Provisioning is not fully idempotent because it performs create-or-update operations. Declarative Infrastructure as Code tools such as Terraform and Bicep provide improved drift detection, state management, and repeatable deployments.

### Screenshot 12 – Cleanup Execution

<img width="975" height="289" alt="image" src="https://github.com/user-attachments/assets/c6971b6c-76c5-4b8c-a0b5-5c0e59c1a4a6" />

---

# Analysis Questions

## 1. Failure Modes Eliminated by the Code-First Approach

The code-first approach eliminates several common issues associated with manual portal configuration:

1. Incorrect resource configuration caused by human error.
2. Missing deployment steps that are difficult to reproduce.
3. Lack of version control and deployment history.

Automated scripts provide repeatability and consistency across environments.

## 2. Control Plane vs Data Plane

Azure separates control-plane and data-plane permissions to enforce least privilege access. Users who can create resources should not automatically gain access to the data contained within those resources. This separation improves security and reduces the risk of accidental exposure.

## 3. Cache-Control Strategy Risks

A user could receive a new HTML file that references a new JavaScript file while their browser still caches the old JavaScript asset. This can result in broken functionality.

The recommended solution is asset fingerprinting, where assets include a unique content hash in the filename so updated versions are treated as new resources.

## 4. Benefits and Costs of the Serverless API

Benefits:

* Dynamic functionality
* Automatic scaling
* Reduced server management

Costs and Risks:

* Additional latency
* Increased complexity
* Dependency on additional services
* Additional operational costs

## 5. When Edge Caching Hurts Correctness

Edge caching can serve outdated content after a deployment.

This can be mitigated by:

* Appropriate cache-control headers
* Cache purges
* Asset fingerprinting
* Reduced cache lifetimes for dynamic content

---

# Issues Encountered

| Issue                                        | Resolution                               |
| -------------------------------------------- | ---------------------------------------- |
| Missing Azure SDK packages                   | Installed required Python dependencies   |
| Storage Blob Data Owner permissions required | Assigned data-plane RBAC role            |
| Git Bash path conversion issues              | Used MSYS_NO_PATHCONV=1                  |
| Front Door blocked on student subscription   | Used a secondary Azure subscription      |
| Incorrect Front Door routing configuration   | Recreated origin and route configuration |
| Azure Front Door cache propagation delays    | Used cache purge operations              |

---

# Conclusion

This lab demonstrated how modern cloud solutions are deployed using automation instead of manual configuration. Azure SDK automation improved repeatability, reduced human error, and enabled infrastructure provisioning, website deployment, serverless integration, global content delivery, and automated cleanup. The lab also highlighted important cloud concepts including RBAC separation, content-type management, caching strategies, CORS, edge delivery, and infrastructure idempotency.
