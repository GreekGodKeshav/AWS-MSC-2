# AWS S3 Static Website Hosting

A static website hosted on Amazon S3 (`index.html`, `style.css`, `error.html`) demonstrating basic cloud object storage web hosting without a dedicated web server.

![alt text](<Screenshot 2026-11-29 160905.png>)
## Project Structure

- `index.html` — Main landing page
- `style.css` — Stylesheet for layout and styling
- `error.html` — Custom error page for missing or failed requests

## Deployment

- Create an Amazon S3 bucket with a globally unique name and configure public access settings as required for public website traffic.
- Enable **Static website hosting** under the bucket's **Properties** tab and set `index.html` as the index document and `error.html` as the error document.
- Add a bucket policy that allows public read access (`s3:GetObject`) to the files in the bucket.
- Upload `index.html`, `style.css`, and `error.html` to the bucket, then open the bucket's static website endpoint URL in a browser.

## Limitations

- S3 static website hosting only serves static assets and cannot execute server-side code (such as Node.js, Python, or PHP) or connect directly to a database.
- Standard S3 static website endpoints serve traffic over HTTP rather than HTTPS.
- Changes made locally are not automatically synced to S3 unless uploaded manually or via a deployment pipeline.

## Future Improvements

- Add Amazon CloudFront in front of the S3 bucket to enable HTTPS, custom domains, and edge caching.
- Set up GitHub Actions to automatically deploy updates to S3 when pushing to the main branch.
- Add automated HTML or broken-link checks before publishing changes.