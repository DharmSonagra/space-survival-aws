<img width="1920" height="1112" alt="screencapture-rocket-gamed-" src="https://github.com/user-attachments/assets/c8882ebe-795d-4b49-ae9c-957236f12ce2" /># space-survival-aws
Space Survival Game hosted using AWS S3 Static Website Hosting.
# 🚀 Space Survival Game | AWS S3 Static Website Hosting

A browser-based **Space Survival Game** hosted on Amazon Web Services (AWS) using Amazon S3 Static Website Hosting.

This project demonstrates how to deploy a static web application on AWS without managing a physical server or launching an EC2 instance.

## Project Overview

The Space Survival Game is a simple interactive browser game where players control a spaceship, avoid obstacles, survive as long as possible, and increase their score.

I developed this project to gain practical experience with AWS cloud services and understand how static websites can be deployed and accessed through the internet.

## Technologies & AWS Services

**Frontend Technologies**
- HTML5
- CSS3
- JavaScript

**AWS Services**
- Amazon S3 – Stores website files.
- S3 Static Website Hosting – Hosts the game as a static website.
- S3 Bucket Policy – Configures public read access.
- AWS IAM Permissions – Helps manage access to AWS resources.

## Project Architecture

User → Web Browser → Amazon S3 Website Endpoint → HTML, CSS & JavaScript Files → Game Displayed in Browser.

## Implementation Steps

1. Created an Amazon S3 bucket named `rocket-gamed`.
2. Selected the Asia Pacific (Mumbai) region (`ap-south-1`).
3. Prepared the static website files using HTML, CSS and JavaScript.
4. Uploaded the website files to the S3 bucket.
5. Enabled Static Website Hosting.
6. Configured `index.html` as the default index document.
7. Configured Block Public Access settings for the public website.
8. Created an S3 bucket policy using `s3:GetObject` to allow public read access.
9. Accessed the application using the S3 website endpoint.

## Bucket Policy

The following policy allows public visitors to read objects stored in the website bucket.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::rocket-gamed/*"
    }
  ]
}
```

**Note:** This policy is intended only for a bucket containing public website assets. Never store sensitive information in this bucket.

## 📸 Project Screenshots

### 1. Space Survival Game

<img width="1920" height="1112" alt="aws" src="https://github.com/user-attachments/assets/38e3ebe8-3185-4324-a182-eda5b27ea462" />

### 2. Amazon S3 Bucket Configuration

<img width="1900" height="866" alt="s3" src="https://github.com/user-attachments/assets/77c3c2e1-1cca-4825-922d-30af12b73a3f" />

### 3. Troubleshooting AWS Access Denied Error

<img width="1917" height="871" alt="error" src="https://github.com/user-attachments/assets/073b690b-9bae-4dfb-8635-8764894971bf" />

## 📚 What I Learned

Through this hands-on project, I learned:

- How Amazon S3 works.
- How to create and configure S3 buckets.
- How to upload and manage website files.
- How to enable static website hosting.
- How to configure S3 bucket policies.
- How public access and permissions work in AWS.
- How to troubleshoot 403 Forbidden and AccessDenied errors.
- How to deploy a static website using cloud infrastructure.

## Future Improvements

- Integrate Amazon CloudFront for content delivery.
- Configure HTTPS using AWS Certificate Manager.
- Connect a custom domain using Amazon Route 53.
- Implement an automated deployment pipeline using GitHub and AWS.
- Improve the game with additional levels and features.

## Author

**Dharm Sonagra**

Aspiring AWS Cloud & DevOps Engineer

Interested in AWS, Linux, Docker, Kubernetes and Cloud Computing.


⭐ If you find this project useful, feel free to explore the repository and share your feedback!

#AWS #AmazonS3 #CloudComputing #StaticWebsiteHosting #HTML #CSS #JavaScript #DevOps #AWSProjects
