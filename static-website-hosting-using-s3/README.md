  # Static Website Hosting Using S3, CloudFront and Route 53
 
 _Author: Benny Elorm Mensah  
Date: 2026-09-15_

 ---

  ## 1. Overview

A static website is a web application that serves pre-built HTML, CSS, JavaScript, and other static assets to users without requiring server-side processing to dynamically generate web pages. Content-driven applications such as portfolios, business websites, landing pages, documentation sites, and blogs are well suited to static website architectures.

The purpose of this project is to demonstrate how to design and deploy a globally distributed static website using AWS managed services. The architecture is designed to provide high availability, security, scalability, low latency, and cost efficiency while minimizing operational overhead.

Amazon S3 provides durable and scalable object storage for the website's static assets. Amazon CloudFront acts as the global content delivery network (CDN), caching and delivering content to users with low latency while providing HTTPS encryption. Amazon Route 53 provides DNS resolution and domain management, allowing users to access the website through a custom domain.

The resulting architecture is serverless and highly scalable, with no web servers to provision or maintain. The S3 origin is kept private, while CloudFront Origin Access Control (OAC) provides controlled access to the S3 bucket, preventing direct public access to the stored website assets.

## 2. Aim
To design and deploy a secure, highly available, scalable, and cost-effective architecture for hosting a static website on AWS using Amazon S3, Amazon CloudFront, and Amazon Route 53, while applying AWS best practices for content delivery, DNS management, HTTPS encryption, and secure access to the S3 origin.

## 3. Objectives
1. Configure an Amazon S3 bucket to securely store the website's static assets.
2. Configure Amazon CloudFront to distribute website content globally with low latency.
3. Configure HTTPS using AWS Certificate Manager (ACM) and Amazon CloudFront.
4. Register and configure a custom domain using Amazon Route 53 for DNS management and website access.
5. Implement CloudFront Origin Access Control (OAC) to prevent direct public access to the S3 origin.
6. Test and validate the architecture for website accessibility, DNS resolution, HTTPS connectivity, and content delivery.
7. Document the architecture, deployment process, security controls, testing procedures, and troubleshooting steps.

## 4. Architecture

The architecture illustrates a secure, scalable, and globally distributed static website hosted on AWS. Users access the website through a custom domain managed by Amazon Route 53, which routes DNS queries to Amazon CloudFront. CloudFront delivers cached content from its global edge locations and retrieves uncached content from the private Amazon S3 bucket.

AWS Certificate Manager (ACM) provides the SSL/TLS certificate used to secure HTTPS communication between users and CloudFront. CloudFront Origin Access Control (OAC) restricts direct public access to the S3 origin, ensuring that website content is accessed through CloudFront.

This serverless architecture provides secure, highly available, scalable, and low-latency content delivery without requiring the provisioning or management of web servers.

## 5. AWS Services Used
The following AWS services are utilized in this project to provide a secure, scalable, highly available, and globally distributed static website hosting solution.

---
| AWS Service | Purpose in the Project |
|---|---|
| **Amazon S3** | Stores the static website files, including HTML, CSS, JavaScript, images, and other assets. The S3 bucket serves as the origin for the CloudFront distribution. |
| **Amazon CloudFront** | Acts as the Content Delivery Network (CDN), distributing website content through AWS edge locations to reduce latency and improve global performance. It also provides HTTPS access to the website. |
| **Amazon Route 53** | Provides DNS management for the custom domain and routes DNS queries to the CloudFront distribution. |
| **AWS Certificate Manager (ACM)** | Provides and manages the SSL/TLS certificate used by CloudFront to enable secure HTTPS communication with users. |
| **AWS Identity and Access Management (IAM)** | Controls access to AWS resources and supports the implementation of least-privilege permissions for managing the infrastructure. |

### Service Interaction

---

The AWS services used in this project work together as follows:

**User → Route 53 → CloudFront → S3**

1. A user enters the custom domain in a web browser.
2. Amazon Route 53 resolves the domain name to the CloudFront distribution.
3. Amazon CloudFront receives the request and serves cached content from an edge location or retrieves uncached content from the S3 origin.
4. Amazon S3 stores the website's static assets and provides the requested content to CloudFront.
5. AWS Certificate Manager (ACM) provides the SSL/TLS certificate used by CloudFront to establish secure HTTPS connections.
6. IAM controls access to AWS resources and provides the permissions required to manage the infrastructure.


## 6. Domain Configuration

A registered domain name is used to provide a user-friendly and publicly accessible address for the static website. The domain used in this project, **elormstatic.site**, was registered through **Namecheap**.

**Namecheap** is responsible for domain registration, while **Amazon Route 53** manages the DNS records for the domain. The Route 53 DNS record directs users to the **Amazon CloudFront** distribution, which securely delivers the static website content stored in **Amazon S3**.

### Domain Configuration

| Component | Configuration |
|---|---|
| **Domain Provider** | Namecheap |
| **Domain Name** | `elormstatic.site` |
| **DNS Service** | Amazon Route 53 |
| **DNS Record** | Alias A |
| **Protocol** | HTTPS |
| **Target** | Amazon CloudFront Distribution |

### DNS Flow

The domain follows this request path:

**User → Domain → Route 53 → CloudFront → S3**

**Namecheap** handles the registration of the domain, while **Route 53** handles DNS resolution. The Route 53 DNS record points the domain to the CloudFront distribution, which securely delivers the static website content from the private Amazon S3 origin.

## 7. Project Prerequisite

Before starting the project, the following prerequisites should be available:

**1. AWS Account**

An active AWS account with sufficient permissions to create and manage the required AWS resources, including Amazon S3, Amazon CloudFront, Amazon Route 53, AWS Certificate Manager (ACM), and IAM.

**2. Registered Domain Name**

A registered domain name that will be configured in Amazon Route 53 and associated with the CloudFront distribution.

**3. Static Website Files**

A completed static website containing the required HTML, CSS, JavaScript, and other assets such as images and icons.

**4. AWS Management Console Access**

Access to the AWS Management Console is required to create, configure, and manage the AWS resources used in this project.

**5. Basic AWS Knowledge**

A basic understanding of the following AWS services and concepts is recommended:

  - Amazon S3 and bucket policies
  - Amazon CloudFront and distributions
  - CloudFront Origin Access Control (OAC)
  - Amazon Route 53 and DNS
  - AWS Certificate Manager (ACM)
  - IAM permissions and policies
  - HTTPS and SSL/TLS certificates
  
**6. Basic Web Development Knowledge**

Basic knowledge of HTML, CSS, and JavaScript is useful for creating and modifying the static website.

**7. Required Tools**

| Tool | Purpose |
|---|---|
| **AWS Management Console** | Create and configure AWS resources. |
| **Web Browser** | Access the AWS Management Console and test the deployed website. |
| **Code/Text Editor** | Create and modify website files. |
| **Git & GitHub** | Version control and project documentation. |

**8. Required Permissions**

The AWS account or IAM user/role used for the project must have the appropriate permissions to create and configure the required resources.

For security, the AWS account root user should not be used for routine project operations. An appropriate IAM identity should be used with permissions based on the principle of least privilege, granting only the access required to perform the necessary tasks.

Note: If you're using a personal AWS account, you may initially use the root account to perform account-level tasks such as certain billing or security configuration, but routine resource management should be performed using an appropriately privileged IAM identity.


## 8. Setup and Deployment
This section describes the step-by-step process used to deploy the static website using Amazon S3, Amazon CloudFront, Amazon Route 53, AWS Certificate Manager (ACM), and CloudFront Origin Access Control (OAC).

The implementation follows the architecture:

**User → Route 53 → CloudFront → Private S3**

### 8.1. Phase 1: Prepare the AWS Environment
---
#### 8.1.1. Create an AWS Account

An active AWS account is required to create and manage the resources used in this project.

1. Visit [AWS](https://aws.amazon.com/account/) to create an AWS account.
2. Click **Create Account**.
3. Follow the on-screen instructions to provide the required information, verify your identity, and configure billing.

<Insert picture>

Security recommendation: Avoid using the AWS root user for routine resource management. Use an appropriately permissioned IAM identity and follow the principle of least privilege.

#### 8.1.2. Prepare the Static Website Files

Prepare the static website before uploading it to Amazon S3.
The website should contain the required files and folders, such as:

- index.html
- CSS files
- JavaScript files
- Images
- Icons
- Other static assets
  
Verify that the website works correctly locally before uploading the files to AWS.

### 8.2. Phase 2: Configure Amazon S3

#### 8.2.1. Create the S3 Bucket
The S3 bucket will store the static website files and serve as the origin for the CloudFront distribution.

1. Sign in to the [AWS Management Console](https://console.aws.amazon.com/console/home?nc2=h_si&src=header-signin).
2. Search for **S3** and select **Amazon S3**.
3. Click **Create bucket**.
4. Select the AWS Region where the bucket will be hosted.
   
   In this project, the bucket is located in **US East (N. Virginia) – `us-east-1`**.
5. Enter a globally unique bucket name.
   
   In this project, the bucket name is based on the project domain, for example: `elormstatic.site`
   
  6. Under **Object Ownership**, leave the recommended settings.
  7. Uncheck the option **Block all public access** for this bucket, and confirm your acknowledgement of this action.
  8. **Confirm** that you understand that public access is being blocked.
  9. Leave the remaining settings at their default values
  10. Click **Create bucket**.

#### 8.2.2 Upload the Website Files
1. Open the newly created **S3 bucket**.
2. Click **Upload**.
3. Select **Add files** or **Add folder**, depending on the structure of the website.
4. Select the website files from the local computer.
5. Ensure that **`index.html`** and all required **CSS**, **JavaScript**, image, and asset files are included.
6. Click **Upload**.
7. Verify that the website files appear in the bucket.

#### 8.2.3. Configure S3 Bucket Policy
1. Go to the **Permissions tab**. 
2. Under **Bucket Policy**, click **Edit**.
3. Paste the following JSON policy into the json file.
   
   ```json
   {
   "Version": "2012-10-17",
   "Statement": [
       {
           "Sid": "PublicReadGetObject",
           "Effect": "Allow",
           "Principal": "*",
           "Action": "s3:GetObject",
           "Resource": "arn:aws:s3:::your-bucket-name/*"
       }
   ]
    } 
4. Replace **"your-bucket-name”** with **your actual S3 bucket name**.
5. Click **Save changes** at the bottom of the page to apply the bucket policy.

#### 8.2.4. Enable Static Website Hosting on the S3 bucket
1. Navigate to the **Properties tab**, scroll to the bottom, and click **Edit** under **Static website hosting**.
2. Click **Enable** for **static website hosting**.
3. Click **Host a static website** for **Hosting type**.
4. Enter the **name of the index file** for your project, such as `index.html`. 
5. If you have an **error file**, specify its name under the **Error document** option.
6. Click **Save changes** at the bottom‑right corner to apply the configuration.
#### 8.2.5. Testing the S3 Bucket for Reachability
1. Navigate to the **Properties tab**
2. Scroll to the bottom of the page, and under **Static website hosting**, and click the provided link to verify that your site is accessible via the **S3 website endpoint URL**.
3. Congratulations! You have successfully hosted a **static website** on **Amazon S3**.

### 8.3. Phase 3: Configure the Domain

#### 8.3.1. Register the Domain
A custom domain provides a user-friendly address through which users can access the website.

For this project, the domain was registered through [**Namecheap**](https://www.namecheap.com/).

The domain used in this project is: `elormstatic.site`

#### 8.3.2. Create a Route 53 Public Hosted Zone
Amazon Route 53 will manage the DNS records for the custom domain.

1. Search for **Route 53** in the **AWS Management Console**.
2. Select **Route 53**.
3. In the left navigation pane, select **Hosted zones**.
4. Click **Create hosted zone**.
5. Under **Domain name**, enter the **registered domain** for example: `elormstatic.site`
6. Select **Public hosted zone**
7. Click **Create hosted zone**.
8. After the **hosted zone** is created, **Route 53** provides a set of authoritative name servers (about four name servers should be listed).

#### 8.3.3. Update Name Servers at Namecheap
The **Route 53** hosted zone must be connected to the domain registered with Namecheap or any domain provider.
1. Open the **Route 53** hosted zone for the domain.
2. Locate the **NS (Name Server) record**.
3. Copy the four **Route 53 name server addresses**.
4. Sign in to **Namecheap**.
5. Open the **domain management** page.
6. Locate the **Nameservers** section.
7. Select **Custom DNS**.
8. Enter the four Route 53 name servers provided by AWS.
9. Save the changes.

DNS propagation may take some time after changing the authoritative name servers.

### 8.4. Phase 4: Configure HTTPS

#### 8.4.1. Request an SSL/TLS Certificate Using AWS Certificate Manager (ACM)
AWS Certificate Manager (ACM) provides the SSL/TLS certificate required to enable HTTPS on CloudFront.

To enable a secure HTTPS connection, you will need to integrate your site with Amazon CloudFront and use AWS Certificate Manager (ACM) to issue a free SSL/TLS certificate.

**Important:** ACM certificates used with Amazon CloudFront must be requested or imported in the US East (N. Virginia) – `us-east-1` Region.

1. Search for **Certificate Manager** in the **AWS Management Console**.
2. Open **AWS Certificate Manager** (ACM).
3. Ensure the Region is US East (N. Virginia) – `us-east-1`, as CloudFront requires certificates from this region. This step is critical because CloudFront only accepts SSL/TLS certificates issued in `us‑east‑1`, even if your S3 bucket is in another region.
4. Click **Request**.
5. Select **Request a public certificate**.
6. Click **Next**.
7. Enter the **domain name**, for example: `www.elormstatic.site`  in the **fully qualified domain name** section.
8. Select **DNS validation**.
9. Leave the remaining settings as default, and click **Request**.

#### 8.4.2. Validate the Certificate

The **certificate** initially appears with a **Pending validation** status until it is validated through **DNS**.

1. To proceed, click the **View certificate** button.
2. Select your domain and then click **Create records**.
3. You will notice a new **CNAME** record generated by **Certificate Manager** among the listings.

ACM uses the DNS validation record to verify ownership of the domain before issuing the certificate.

A CNAME record maps a subdomain (such as www.elormstatic.site) to another hostname. This is typically used when pointing to an external service’s hostname that is not an AWS resource, or when the target does not support Alias records. Note that CNAME records cannot be used at the root domain level (e.g., elormstatic.site).

An Alias record is the preferred option when pointing to AWS resources such as Amazon S3 buckets, CloudFront distributions, or Elastic Load Balancers. Alias records behave like A records, support root domain mapping, and do not incur additional DNS query charges when targeting AWS resources. AWS also automatically manages the underlying IP addresses, ensuring reliability and ease of maintenance


### 8.5. Phase 5: Configure CloudFront

#### 8.5.1. Create the CloudFront Distribution
Amazon CloudFront will provide global content delivery, caching, HTTPS, and the public access layer for the website.

1. Search for **CloudFront** in the **AWS Management Console**.
2. Open **Amazon CloudFront**.
3. Click **Create distribution**. Choose a **free plan** for the purpose of this project.
4. Click **next**.
5. Enter a **descriptive distribution name**.
6. Under **Distribution type** select **Single website or app**.
7. Click **next**.
8. Under **Origin type**, select **Amazon S3**.
9. Under **Origin**, select your **S3 bucket website endpoint**. Ensure Origin type is set to S3 website endpoint (not bucket domain name).

#### 8.5.2. Configure Default Behavior

10. Under **Cache setting**, toggle **customize cache settings**.
11. Set **Viewer protocol policy** to **Redirect HTTP to HTTPS** to enforce secure connection.
12. You can equally choose **Use recommended cache setting tailored to serving S3 content under Cache setting**.
13. Click **next**.

#### 8.5.3. Enable Web Application Firewall

AWS WAF is an optional security service that integrates with Amazon CloudFront to protect web applications from common threats such as SQL injection and cross-site scripting (XSS). It uses customizable and AWS Managed Rules to inspect, allow, block, or count incoming HTTP/HTTPS requests, providing an additional layer of security at the edge before traffic reaches the private S3 origin.

14. Under **Edit Security**, check **Use monitor mode for web application firewall**.
15. Proceed to click **save changes**.
16. Wait for the **CloudFront distribution** to finish deploying, and once complete the **Last modified field** will display the current date and time.


#### 12. Configure the S3 Origin

#### 13. Configure Origin Access Control (OAC)

#### 14. Configure HTTPS and the Default Root Object

#### 15. Add the Custom Domain to CloudFront

### Phase 6: Connect Route 53 to CloudFront

#### 16. Create an Alias Record

### Phase 7: Test and Validate

#### 17. Test the Website

#### 18. Verify HTTPS

#### 19. Verify CloudFront Delivery

#### 20. Verify S3 Direct Access Is Blocked


## Troubleshooting


## Lessons Leanrt

## Conlcusion

