<p align="center"><img src="architecture/banner.svg" alt="ClickPath AWS Cloud Edition" width="100%"></p>
<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge" alt="AWS">
  <img src="https://img.shields.io/badge/Amazon_S3-Storage-569A31?style=for-the-badge" alt="S3">
  <img src="https://img.shields.io/badge/CloudFront-CDN-8245CE?style=for-the-badge" alt="CloudFront">
  <img src="https://img.shields.io/badge/React-Frontend-087D98?style=for-the-badge" alt="React">
</p>
<p align="center"><a href="https://d3ish48zioyvz4.cloudfront.net"><img src="https://img.shields.io/badge/EXPLORE-LIVE_APPLICATION-C8FF00?style=for-the-badge" alt="Live application"></a></p>
<p align="center"><a href="#01--project-overview">Overview</a> • <a href="#02--system-architecture">Architecture</a> • <a href="#04--security-by-design">Security</a> • <a href="#06--implementation-gallery">Screenshots</a></p>

---

| HTTP response | CDN cache | Transport | S3 public access |
|:---:|:---:|:---:|:---:|
| **200 OK** | **HIT** | **HTTPS** | **Blocked** |

## 01 — Project Overview

ClickPath is a browser-based campaign URL builder deployed on AWS using a private S3 origin and CloudFront. This hands-on cloud project demonstrates static application delivery without managing an EC2 instance or traditional web server.

- **Security:** CloudFront-specific read permissions and S3 Block Public Access.
- **Performance:** Content delivery through CloudFront edge caches.
- **Scalability:** Managed storage and CDN infrastructure.
- **Application:** Build campaign URLs and organize them in the browser.

<p align="center"><img src="screenshots/live-website.png" width="420" alt="Actual deployed ClickPath website"></p>

## 02 — System Architecture

```mermaid
flowchart TD
    U[User / Browser] -->|HTTPS| C[Amazon CloudFront / Edge Cache]
    C -->|Cache hit: return content| U
    C -->|Cache miss: OAC signed request| S[(Private Amazon S3)]
    S -->|HTML, CSS, JS| C
    P[Distribution-specific bucket policy] -. authorizes read .-> S
    B[Block Public Access] -. protects .-> S
    classDef user fill:#dbeafe,color:#17365d,stroke:#2563eb
    classDef cdn fill:#ede9fe,color:#4c1d95,stroke:#8245ce
    classDef storage fill:#dcfce7,color:#14532d,stroke:#569a31
    class U user
    class C cdn
    class S,P,B storage
```

CloudFront checks its cache first. On a miss, it retrieves the requested objects from the S3 origin. OAC is the intended mechanism for authenticating those origin requests. A cache hit is served directly from the edge.

| Component | Responsibility |
|---|---|
| Amazon S3 | Store static assets in `us-east-1` |
| Amazon CloudFront | HTTPS delivery and global edge caching |
| Origin Access Control | Authenticate CloudFront origin requests |
| S3 bucket policy | Restrict read access to the designated distribution |
| React / HTML / CSS / JavaScript | Browser application |

## 03 — Deployment Workflow

1. Create a general-purpose S3 bucket and keep Block Public Access enabled.
2. Upload `index.html` at the root and the JavaScript/CSS files in `assets/`.
3. Create a CloudFront distribution with the regular S3 bucket endpoint as origin, not the S3 website endpoint.
4. Configure OAC and the distribution-specific bucket policy.
5. Set the default root object to `index.html` (without a leading slash).
6. Use HTTPS for viewer requests; redirect HTTP to HTTPS where appropriate.
7. Test the distribution URL and inspect the response headers.

## 04 — Security by Design

The implementation screenshots confirm Block Public Access is on and the bucket policy grants only `s3:GetObject` to the specified CloudFront distribution through the CloudFront service principal. The response headers also show AES256 encryption.

<details><summary><b>View reusable bucket policy example</b></summary>

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "cloudfront.amazonaws.com"},
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::YOUR_BUCKET/*",
    "Condition": {
      "StringEquals": {
        "AWS:SourceArn": "arn:aws:cloudfront::YOUR_ACCOUNT_ID:distribution/YOUR_DISTRIBUTION_ID"
      }
    }
  }]
}
```

This is a sanitized reusable equivalent, not a verbatim copy of the deployed policy. Replace placeholders with your own values.
</details>

## 05 — Performance Validation

```http
HTTP status: 200 OK
Content-Type: text/html
Server: AmazonS3
X-Cache: Hit from cloudfront
X-Amz-Cf-Pop: MAA51-P1
X-Amz-Server-Side-Encryption: AES256
Age: 21432
```

These observed headers confirm a successful HTTPS response and a CloudFront cache hit. They do not establish a measured latency improvement or cache-hit ratio across all traffic.

## 06 — Implementation Gallery

Actual AWS console and browser screenshots from the deployment, cropped or masked for privacy.

| CloudFront distribution | S3 access protection |
|:---:|:---:|
| <img src="screenshots/cloudfront-distribution.png" width="420" alt="Enabled CloudFront distribution"> | <img src="screenshots/block-public-access.png" width="420" alt="S3 Block Public Access enabled"> |

<details open><summary><b>Distribution-specific S3 bucket policy</b></summary>

<img src="screenshots/bucket-policy.png" width="100%" alt="Restricted CloudFront bucket policy">
</details>

<details open><summary><b>Live application and edge cache verification</b></summary>

<img src="screenshots/cloudfront-cache-hit.png" width="100%" alt="ClickPath and CloudFront cache hit in Chrome DevTools">
</details>

## 07 — Engineering Challenge: 403 Access Denied

The initial CloudFront root URL returned Access Denied, while `/index.html` opened successfully.

<img src="screenshots/initial-access-denied.png" width="100%" alt="Initial Access Denied response">

**Diagnosis:** Missing or incorrect default root object.  
**Resolution:** Set `index.html` as the default root object.  
**Result:** The root URL opened successfully without making the bucket public.

A missing favicon request was also observed; adding a favicon is optional and remains a minor improvement.

## 08 — Repository Structure

```text
.
├── README.md
├── index.html
├── assets/
│   ├── static-Bwis_oFS.js
│   └── static-dYEzBK9p.css
├── architecture/
│   └── banner.svg
└── screenshots/
    ├── live-website.png
    ├── cloudfront-distribution.png
    ├── block-public-access.png
    ├── bucket-policy.png
    ├── cloudfront-cache-hit.png
    └── initial-access-denied.png
```

## 09 — Validation & Roadmap

- [x] Website deployed via CloudFront HTTPS URL
- [x] S3 Block Public Access enabled
- [x] Distribution-specific bucket policy verified
- [x] CloudFront cache hit observed
- [ ] Record anonymous direct S3 object access denial
- [ ] Confirm OAC signing setting in the console
- [ ] Add favicon
- [ ] Automate deployment using GitHub Actions
- [ ] Provision infrastructure using Terraform
- [ ] Configure a custom domain and ACM certificate
- [ ] Add CloudWatch monitoring

AWS usage charges may apply. Disable and remove unused project resources when no longer needed. The live demo may become unavailable after cleanup.

## 10 — Author

**Piyush Kumar** — Cloud & DevOps Enthusiast  
B.Tech Computer Science & Engineering (Data Science)

[GitHub](https://github.com/piyushkr21) • [LinkedIn](https://www.linkedin.com/in/piyush-singh-354265356/)

---
<p align="center"><b>SECURE BY DESIGN • BUILT ON AWS • DELIVERED GLOBALLY</b></p>
<p align="center">⭐ Star the repository if you find this project useful.</p>
