# Static Website Hosting on AWS S3

A static website hosted on Amazon S3, my first AWS project.

## Live Demo##
http://rafi-my-first-website-2026-716084142755-ap-southeast-2-an.s3-website-ap-southeast-2.amazonaws.com/

## Architecture
Browser → S3 Static Website Endpoint → index.html in S3 bucket

## What I Built
- Created an S3 bucket in ap-southeast-2
- Disabled Block Public Access for the website bucket
- Wrote a bucket policy allowing public s3:GetObject (read-only)
- Enabled static website hosting with index.html

## What I Learned
- Block Public Access is a safety lock; a bucket policy grants the access
- Policies follow Who (Principal), What (Action), Which things (Resource)
- Least privilege: only s3:GetObject, never s3:*
- 404 NoSuchKey = missing file, 403 = permission problem

## Next Steps
Add CloudFront for HTTPS and faster delivery.