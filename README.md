# AWS S3 Static Website Hosting

## What I built
- An S3 bucket (`haseen-static-site-2026`) in ap-south-1 (Mumbai)
- Static website hosting enabled with `index.html` as the index document
- A bucket policy allowing public read (`s3:GetObject`) on all objects

## Steps
1. Created the bucket and turned off "Block all public access"
2. Uploaded `index.html`
3. Enabled static website hosting
4. Added a public-read bucket policy
5. Opened the website endpoint in the browser

## Issues faced
- The "Index document" field showed `index.html` only as a placeholder; I had to type the value before saving
- The bucket policy editor showed "not authorized to perform access-analyzer:ValidatePolicy". This was only the optional policy validator, and the policy still saved. It showed me that every IAM action needs its own permission

## What I learned
- How S3 buckets, bucket policies and public access settings work together
- S3 is object storage, not a server like EC2
- Public access is fine for a static website but sensitive data should never be public (least privilege)

## Screenshots
![Bucket objects](screenshots/01-bucket-objects.png)
![Public access and bucket policy](screenshots/02-public-access-and-policy.png)
![Static hosting](screenshots/03-static-hosting.png)
![Website in browser](screenshots/04-website-browser.png)
