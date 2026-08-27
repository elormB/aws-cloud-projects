  # Static Website Hosting Using S3, CloudFront and Route 53
 
 _Author: Benny Elorm Mensah  
Date: 2026-09-15_

 ---

  ## 1. Overview

A static website is a web application that serves pre-built HTML, CSS, JavaScript, and other static assets to users without requiring server-side processing to dynamically generate web pages. Content-driven applications such as portfolios, business websites, landing pages, documentation sites, and blogs are well suited to static website architectures.

The purpose of this project is to demonstrate how to design and deploy a globally distributed static website using AWS managed services. The architecture is designed to provide high availability, security, scalability, low latency, and cost efficiency while minimizing operational overhead.

Amazon S3 provides durable and scalable object storage for the website's static assets. Amazon CloudFront acts as the global content delivery network (CDN), caching and delivering content to users with low latency while providing HTTPS encryption. Amazon Route 53 provides DNS resolution and domain management, allowing users to access the website through a custom domain.

The resulting architecture is serverless and highly scalable, with no web servers to provision or maintain. CloudFront is configured to use the S3 bucket as its origin, while AWS Certificate Manager (ACM) provides the SSL/TLS certificate required for secure HTTPS communication.

## 2. Aim
To design and deploy a secure, highly available, scalable, and cost-effective architecture for hosting a static website on AWS using Amazon S3, Amazon CloudFront, and Amazon Route 53, while applying AWS best practices for content delivery, DNS management, HTTPS encryption, and secure access to the S3 origin.

## 3. Objectives
1. Configure an Amazon S3 bucket to securely store the website's static assets.
2. Configure Amazon CloudFront to distribute website content globally with low latency.
3. Configure HTTPS using AWS Certificate Manager (ACM) and Amazon CloudFront.
4. Register and configure a custom domain using Amazon Route 53 for DNS management and website access.
5. Configure Amazon CloudFront with Amazon S3 as the website origin for content delivery.
6. Test and validate the architecture for website accessibility, DNS resolution, HTTPS connectivity, and content delivery.
7. Document the architecture, deployment process, security controls, testing procedures, and troubleshooting steps.


## 4. Architecture


![Architecture Diagram](./screenshots/architecture.jpg)

The architecture illustrates a scalable and globally distributed static website hosted on AWS. Users access the website through a custom domain managed by Amazon Route 53, which resolves DNS queries to the Amazon CloudFront distribution. CloudFront delivers cached website content from its global edge locations and retrieves content from the Amazon S3 bucket when it is not available in the cache.

AWS Certificate Manager (ACM) provides the SSL/TLS certificate used by CloudFront to secure HTTPS communication between users and the website.

This serverless architecture provides scalable, highly available, and low-latency content delivery without requiring the provisioning or management of web servers.

## Table of Contents

 1. [Overview](#1-overview)
 2. [Aim](#2-aim)
 3. [Objectives](#3-objectives)
 4. [Architecture](#4-architecture)
 5. [AWS Services Used](#5-aws-services-used)
 6. [Domain Configuraton](#6-domain-configuration)
 7. [Project Prerequisite](#7-project-prerequisite)
 8. [Setup and Deployment](#8-setup-and-deployment)
 9. [Troubleshooting](#9-troubleshooting)
 10. [Lessons Learnt](#10-lessons-learned)
 11. [Conclusion](#11-conclusion)
 12. [References](#12-references)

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

**Namecheap** handles the registration of the domain, while **Route 53** handles DNS resolution. The Route 53 DNS record points the domain to the CloudFront distribution, which securely delivers the static website content from the Amazon S3 origin.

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
This section describes the step-by-step process used to deploy the static website using Amazon S3, Amazon CloudFront, Amazon Route 53, and AWS Certificate Manager (ACM)

The implementation follows the architecture:

**User → Route 53 → CloudFront → Amazon S3 bucket**

### 8.1. Phase 1: Prepare the AWS Environment
---
#### 8.1.1. Create an AWS Account

An active AWS account is required to create and manage the resources used in this project.

1. Visit [AWS](https://aws.amazon.com/account/) to create an AWS account.
2. Click **Create Account**.
3. Follow the on-screen instructions to provide the required information, verify your identity, and configure billing.


![Account setup](./screenshots/1.jpg)

  > **Security recommendation**: Avoid using the AWS root user for routine resource management. Use an appropriately permissioned IAM identity and follow the principle of least privilege. For this project, an IAM user account with the appropriate permissions should be created and used, instead of relying on the AWS root account.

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

    ![s3](./screenshots/2.jpg)

3. Click **Create bucket**.
4. Select the AWS Region where the bucket will be hosted.

![s3Create](./screenshots/3.jpg)
   
   In this project, the bucket is located in **US East (N. Virginia) – `us-east-1`**.

5. Enter a globally unique bucket name. In this project, the bucket name is based on the project domain, for example: `elormstatic.site`   
6. Under **Object Ownership**, leave the recommended settings.
    
    ![s3ObjectOwnership](./screenshots/5.jpg)

7. Uncheck the option **Block all public access** for this bucket, and confirm your acknowledgement of this action.
8. **Confirm** that you understand that public access is being blocked.

![s3BlockPublicAccess](./screenshots/7.jpg)

9. Leave the remaining settings at their default values
10.  Click **Create bucket**.

#### 8.2.2 Upload the Website Files
1. Open the newly created **S3 bucket**.
2. Click **Upload**.
  ![s3Upload](./screenshots/8.jpg)
3. Select **Add files** or **Add folder**, depending on the structure of the website.
4. Select the website files from the local computer.
5. Ensure that **`index.html`** and all required **CSS**, **JavaScript**, image, and asset files are included.
6. Click **Upload**.
7. Verify that the website files appear in the bucket.
   ![s3ObjectsUploaaded](./screenshots/12.jpg)

   ![s3ObjectsUploaaded](./screenshots/13.jpg)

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
   
    ![bucketPolicy](./screenshots/13a.jpg)

5. Click **Save changes** at the bottom of the page to apply the bucket policy.

#### 8.2.4. Enable Static Website Hosting on the S3 bucket
1. Navigate to the **Properties tab**, scroll to the bottom, and click **Edit** under **Static website hosting**.

    ![s3Web](./screenshots/9.jpg)

2. Click **Enable** for **static website hosting**.
3. Click **Host a static website** for **Hosting type**.
4. Enter the **name of the index file** for your project, such as `index.html`. 
5. If you have an **error file**, specify its name under the **Error document** option.
6. Click **Save changes** at the bottom‑right corner to apply the configuration.
     ![s3Static](./screenshots/10.jpg)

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

     ![Route53Search](./screenshots/14.jpg)

3. In the left navigation pane, select **Hosted zones**.
4. Click **Create hosted zone**.
   
     ![route53Create](./screenshots/15.jpg)

5. Under **Domain name**, enter the **registered domain** for example: `elormstatic.site`
6. Select **Public hosted zone**
7. Click **Create hosted zone**.

     ![Route53HostedZone](./screenshots/17.jpg)

8. After the **hosted zone** is created, **Route 53** provides a set of authoritative name servers (about four name servers should be listed).

     ![Route53Hosted](./screenshots/18.jpg)

#### 8.3.3. Update Name Servers at Namecheap
The **Route 53** hosted zone must be connected to the domain registered with Namecheap or any domain provider.
1. Open the **Route 53** hosted zone created for the domain.
2. Locate the **NS (Name Server) record**.
3. Copy the four **Route 53 name server addresses**.

    ![Route53NScopy](./screenshots/18.jpg)

4. Sign in to **Namecheap**.
5. Open the **domain management** page.
6. Locate the **Nameservers** section.
7. Select **Custom DNS**.
8. Enter the four Route 53 name servers provided by AWS.

    ![NamecheapNS](./screenshots/19.jpg)

9.  Save the changes.

DNS propagation may take some time after changing the authoritative name servers.

#### 8.3.4. Create a Record to Point to the S3 Bucket

1. Go to **Amazon Route 53**, select **Hosted zones**, and open the hosted zone created earlier. In this example, the hosted zone is `elormstatic.com`.
2. Click **Create record**.
3. Leave the **Record name** blank if you want the root domain (`elormstatic.com`) to point to the S3 website.
4. Under **Record type**, select **A – IPv4 address**.
5. Enable **Alias**.
6. Under **Route traffic to**, select **Alias to S3 website endpoint**.
7. Under **Choose Region**, select the AWS Region where the S3 bucket is hosted. In this example, the bucket is located in **US East (N. Virginia)**.
8. Select **Simple routing** as the **Routing policy**.
9. Enable **Evaluate target health** if available.
10. Click **Create records** to save the configuration.

    ![ARecordForS3](./screenshots/19a.jpg)

11. Open a web browser and enter the domain name. In this example, use `elormstatic.site`.
12. Route 53 will resolve the domain name to the configured S3 website endpoint, allowing the static website to load through the custom domain.

  > **Note:** At this stage, the website is only accessible over **HTTP**, so the browser may display a **Not Secure** warning. HTTPS will be configured in the next stage using **AWS Certificate Manager (ACM)** and **Amazon CloudFront**.

   ![s3webHTTP](./screenshots/19b.jpg)

### 8.4. Phase 4: Configure HTTPS

#### 8.4.1. Request an SSL/TLS Certificate Using AWS Certificate Manager (ACM)
AWS Certificate Manager (ACM) provides the SSL/TLS certificate required to enable HTTPS on CloudFront.

To enable a secure HTTPS connection, you will need to integrate your site with Amazon CloudFront and use AWS Certificate Manager (ACM) to issue a free SSL/TLS certificate.

**Important:** ACM certificates used with Amazon CloudFront must be requested or imported in the US East (N. Virginia) – `us-east-1` Region.

1. Search for **Certificate Manager** in the **AWS Management Console**.
2. Open **AWS Certificate Manager** (ACM).

    ![ACMSearch](./screenshots/20.jpg)

3. Ensure the Region is US East (N. Virginia) – `us-east-1`, as CloudFront requires certificates from this region. This step is critical because CloudFront only accepts SSL/TLS certificates issued in `us‑east‑1`, even if your S3 bucket is in another region.

    ![ACMRegion](./screenshots/21.jpg)

4. Click **Request a certificate**.

    ![CreateCertificate](./screenshots/22.jpg)

5. Select **Request a public certificate**.
6. Click **Next**.

    ![PublicCertificate](./screenshots/23.jpg)

7. Enter the **domain name**, for example: `www.elormstatic.site`  in the **fully qualified domain name** section.
8. Select **DNS validation**.
9.  Leave the remaining settings as default, and click **Request**.

    ![ACMConfig](./screenshots/24.jpg)

#### 8.4.2. Validate the Certificate

The **certificate** initially appears with a **Pending validation** status until it is validated through **DNS**.

1. To proceed, click the **View certificate** button.

    ![ACMPending](./screenshots/25.jpg)

2. Select your domain and then click **Create records**.

    ![ACMDomainCreate](./screenshots/26.jpg)

3. You will notice a new **CNAME** record generated by **Certificate Manager** among the listings.

    ![ACM](./screenshots/27.jpg)

    ![ACM](./screenshots/28.jpg)

ACM uses the DNS validation record to verify ownership of the domain before issuing the certificate.

A CNAME record maps a subdomain (such as www.elormstatic.site) to another hostname. This is typically used when pointing to an external service’s hostname that is not an AWS resource, or when the target does not support Alias records. Note that CNAME records cannot be used at the root domain level (e.g., elormstatic.site).

An Alias record is the preferred option when pointing to AWS resources such as Amazon S3 buckets, CloudFront distributions, or Elastic Load Balancers. Alias records behave like A records, support root domain mapping, and do not incur additional DNS query charges when targeting AWS resources. AWS also automatically manages the underlying IP addresses, ensuring reliability and ease of maintenance


### 8.5. Phase 5: Configure CloudFront

#### 8.5.1. Create the CloudFront Distribution
Amazon CloudFront will provide global content delivery, caching, HTTPS, and the public access layer for the website.

1. Search for **CloudFront** in the **AWS Management Console**.
2. Open **Amazon CloudFront**.

    ![CloudFront1](./screenshots/29.jpg)


3. Click **Create distribution**. Choose a **free plan** for the purpose of this project.

    ![CloudFront1](./screenshots/30.jpg)


4. Click **next**.
5. Enter a **descriptive distribution name**.
6. Under **Distribution type** select **Single website or app**.
7. Click **next**.

    ![CloudFront1](./screenshots/31.jpg)


8. Under **Origin type**, select **Amazon S3**.
9.  Under **Origin**, select your **S3 bucket website endpoint**. Ensure Origin type is set to S3 website endpoint (not bucket domain name).

    ![CloudFront1](./screenshots/32.jpg)


#### 8.5.2. Configure Default Behavior

10. Under **Cache setting**, toggle **customize cache settings**.
11. Set **Viewer protocol policy** to **Redirect HTTP to HTTPS** to enforce secure connection.
12. You can equally choose **Use recommended cache setting tailored to serving S3 content under Cache setting**.
13. Click **next**.

    ![CloudFront1](./screenshots/33.jpg)


#### 8.5.3. Enable Web Application Firewall

AWS WAF is an optional security service that integrates with Amazon CloudFront to protect web applications from common threats such as SQL injection and cross-site scripting (XSS). It uses customizable and AWS Managed Rules to inspect, allow, block, or count incoming HTTP/HTTPS requests, providing an additional layer of security at the edge before traffic reaches the private S3 origin.

14. Under **Edit Security**, check **Use monitor mode for web application firewall**.

    ![CloudFront1](./screenshots/34.jpg)


15. Proceed to click **save changes**.
16. Wait for the **CloudFront distribution** to finish deploying, and once complete the **Last modified field** will display the current date and time.

    ![CloudFront1](./screenshots/35.jpg)


#### 8.5.4. Add the Custom Domain to CloudFront

1. Open the **Amazon CloudFront** console.
2. In the **left navigation pane**, click **Distributions**.
3. Select the **CloudFront distribution** created for the **S3 website**. For example: `elormstatic`
4. Open the distribution's **General settings**.
5. Click **Edit**.
6. Under **Alternate domain names (CNAMEs)**, add the **custom domain**. For example: `www.elormstatic.site`
7. Under **Custom SSL certificate**, select the **ACM certificate** created and validated in the US East (N. Virginia) – `us-east-1` Region.
8. Under **Default root object**, enter:
`index.html`

    ![CloudFront1](./screenshots/36.jpg)


9. Click **Save changes**.
10. Wait for CloudFront to finish deploying the configuration changes.
11. Once the **configuration update** has been successfully deployed, the **Last modified field** will display the **timestamp** indicating when the CloudFront distribution was last updated.
12. After deployment is complete, the **custom domain** can be used to access the website through CloudFront.
13. Copy the **CloudFront Distribution Domain Name** and enter it in a web browser. Verify that the website loads successfully and that the connection is established over HTTPS.

     ![CloudFront1](./screenshots/37.jpg)

14. Successful HTTPS access confirms that the **SSL/TLS certificate** issued by **AWS**.

 ![CloudFront1](./screenshots/httpsaccesscloudfront.jpg)

### 8.6. Phase 6: Connect Route 53 to CloudFront

The Route 53 DNS record must point the custom domain to the CloudFront distribution instead of the S3 website endpoint.

1. Open the **Amazon Route 53** console.
2. Click **Hosted zones**.
3. Select the **hosted zone** for your domain.
4. Locate the **A record** created for the website.
5. Select the record and click **Edit record**.
6. Under **Route traffic to**, enable **Alias**.
7. Select **Alias to CloudFront distribution**.
8. Select the **CloudFront distribution** created for the website.
9. Click **Save**.

     ![CloudFront1](./screenshots/39.jpg)

### 8.7. Phase 7: Test and Validate

#### 8.7.1. Test the Website

After updating the Route 53 record, test the website using the custom domain.

1. Open a web browser.
2. Enter your custom domain, for example: `https://www.elormstatic.site`
3. Verify that 
   - The website loads successfully.
   - The correct index.html page is displayed.
   - CSS styles load correctly.
   - JavaScript functions correctly.
   - Images and other assets load correctly.

#### 8.7.2. Verify HTTP Connection

1. Confirm that the website is accessible using: `https://elormstatic.site`

2. Verify that:

  - The browser displays the **HTTPS padlock**.
  - The **certificate** is **valid**.
  - The **certificate** matches the **configured** **domain**.
  - **HTTP** **requests** are redirected to **HTTPS** if **HTTP-to-HTTPS redirection** was enabled.

> [!NOTE]
> If the website does not load immediately after changing the DNS record, allow time for the DNS changes to propagate.
>
> DNS propagation time can vary depending on DNS caching and TTL settings. Avoid stating a fixed propagation period; changes may become visible at different times depending on the resolver being used.

The successful test confirms that the custom domain is resolving through Route 53 to CloudFront and that CloudFront is delivering the static website content from the S3 origin using HTTPS.

  ![CloudFront1](./screenshots/httpsdomainaccess.jpg)

## 9. Troubleshooting

During the deployment and configuration of the static website, several issues may occur across S3, CloudFront, Route 53, and AWS Certificate Manager. The following troubleshooting procedures can be used to identify and resolve common deployment issues.

### 9.1. Website Not Loading

If the website does not load through the custom domain:

* Verify that the **Route 53 DNS record** points to the correct CloudFront distribution.
* Confirm that the CloudFront distribution status is **Enabled** and has completed deployment.
* Verify that the custom domain is correctly configured under **Alternate domain names (CNAMEs)** in CloudFront.
* Confirm that the ACM certificate is associated with the CloudFront distribution and covers the requested domain.
* Verify that the S3 bucket contains the required website files, including `index.html`.

### 9.2. HTTPS Certificate Issues

If HTTPS is not working correctly:

* Confirm that the ACM certificate status is **Issued**.
* Verify that the certificate was requested in the **US East (N. Virginia) – `us-east-1`** Region, as required for CloudFront.
* Confirm that the certificate includes the domain being used.
* Verify that the certificate is correctly associated with the CloudFront distribution.
* Confirm that the CloudFront viewer protocol policy is configured to support HTTPS.

### 9.3. DNS Resolution Issues

If the custom domain does not resolve:

* Verify that the domain's nameservers at the domain registrar match the nameservers provided by the Route 53 hosted zone.
* Confirm that the Route 53 hosted zone is a **Public Hosted Zone**.
* Verify that the required DNS record exists and points to the correct CloudFront distribution.
* Allow sufficient time for DNS changes to propagate.

### 9.4. CloudFront Not Serving Updated Content

If changes made to the website do not appear immediately:

* Verify that the updated files were successfully uploaded to S3.
* Check whether the requested content is being served from the CloudFront cache.
* Create a **CloudFront invalidation** for the affected objects when necessary.
* Confirm that the updated content is available from the S3 origin.

### 9.5. S3 Access or Permission Errors

If CloudFront returns an access-denied or similar error:

* Verify that the required website objects exist in the S3 bucket.
* Check the S3 bucket policy and permissions.
* Confirm that the CloudFront origin is configured correctly.
* Verify that the CloudFront distribution is pointing to the intended S3 bucket.

---

## 10. Lessons Learned

This project provided practical experience in designing and deploying a serverless static website architecture using AWS managed services.

### 10.1. Understanding AWS Service Integration

The project demonstrated how **Amazon S3, CloudFront, Route 53, and AWS Certificate Manager** can work together to deliver a static website through a custom domain.

### 10.2. DNS and Domain Management

Configuring Route 53 and connecting it to a domain registered with a third-party registrar provided practical experience with **DNS records, hosted zones, and nameserver delegation**.

### 10.3. HTTPS Configuration

The project provided hands-on experience with **AWS Certificate Manager**, SSL/TLS certificates, DNS validation, and configuring HTTPS through CloudFront.

### 10.4. Content Delivery and Caching

Configuring CloudFront demonstrated how a CDN can distribute and cache static content at edge locations, improving website performance and reducing latency for users.

### 10.5. Importance of Correct Configuration

The project highlighted how configuration errors across services such as Route 53, CloudFront, ACM, and S3 can prevent a website from functioning correctly. Systematic testing and verification are therefore essential during deployment.

### 10.6. Security Considerations
The project reinforced the importance of securing AWS resources, using HTTPS for encrypted communication, and applying appropriate IAM permissions.

### 10.7. Serverless Architecture

The project demonstrated that a static website can be deployed without provisioning or managing traditional web servers, reducing operational overhead while providing scalability and reliable content delivery.


## 11. Conclusion

This project successfully demonstrated the deployment of a scalable and globally distributed static website using **Amazon** **S3**, **CloudFront**, **Route** **53**, and **AWS** **Certificate** **Manager** (**ACM**). It provided practical experience in cloud **architecture**, **DNS** **management**, **HTTPS** **configuration**, **content** **delivery**, and AWS service integration while minimizing server management overhead.

## 12. References

Amazon Web Services. (n.d.). Tutorial: Configuring a static website on Amazon S3. AWS Documentation. https://docs.aws.amazon.com/AmazonS3/latest/userguide/HostingWebsiteOnS3Setup.html

Amazon Web Services. (n.d.). Use Amazon S3 website hosting to host without a single web server. AWS Whitepapers. https://docs.aws.amazon.com/whitepapers/latest/build-static-websites-aws/use-amazon-s3-website-hosting-to-host-without-a-single-web-server.html

Asiedu, A. A. (2024). Hosting a static website on Amazon S3. Medium. https://medium.com/@amoaba.asiedu/hosting-a-static-website-on-amazon-s3-b7c39524bc60

NextWork. (2026). Host a website on Amazon S3. https://nextwork.ai/projects/aws-host-a-website-on-s3

Obeng, G. (2025). How to deploy a smart static website with AWS using S3, Route 53, CloudFront, AWS WAF and ACM. Medium. https://medium.com/@obenggideon258/how-to-deploy-a-smart-static-website-with-aws-using-s3-route-53-cloudfront-aws-waf-and-acm-b8442d28ae82
