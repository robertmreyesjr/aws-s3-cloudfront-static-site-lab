# AWS S3 Static Website + CloudFront CDN Lab

## Overview
This project demonstrates how to host a static website securely using Amazon S3 and Amazon CloudFront.

Instead of making the S3 bucket public, I configured CloudFront with Origin Access Control (OAC) so the content is only accessible through CloudFront over HTTPS.

## Architecture
- Amazon S3 bucket stores static website content
- Amazon CloudFront serves the content globally
- Origin Access Control (OAC) allows CloudFront to read from the private S3 bucket
- S3 bucket policy restricts direct public access
<img width="1024" height="1536" alt="architecture-diagram" src="https://github.com/user-attachments/assets/1a01cccf-0a54-4f55-bc2b-34be0159e9fb" />

## AWS Services Used
- Amazon S3
- Amazon CloudFront
- Origin Access Control (OAC)

## Key Configuration Steps
1. Created a private S3 bucket
2. Uploaded a static `index.html` page
3. Created a CloudFront distribution
4. Configured Origin Access Control
5. Added a bucket policy allowing only CloudFront to read objects
6. Tested HTTPS delivery through CloudFront
7. Verified direct S3 access was blocked
8. Performed a CloudFront invalidation after updating content

## Validation
- Confirmed the website loads successfully using the CloudFront HTTPS URL
- Confirmed direct S3 object access returns AccessDenied
- Confirmed content update after invalidation

## Screenshots
See the `screenshots/` folder for build proof and validation steps.

## What I Learned
- How to securely serve static content from S3 through CloudFront
- Why private S3 bucket access is better than public bucket hosting
- How Origin Access Control works with bucket policies
- How CloudFront invalidations help resolve cached content issues
