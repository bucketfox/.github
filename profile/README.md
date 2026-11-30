# 🦊 BucketFox

**A friendly, open-source browser for your cloud storage.**

Browse, upload, preview and share files in a bucket you already own, right from your browser. No server in the middle: your keys stay in your browser, and files go straight between you and your storage.

## What works today

- **AWS S3**, plus S3-compatible storage (Cloudflare R2, MinIO, Wasabi) through a custom endpoint
- Browse folders, filter, and page through very large folders
- Upload files and whole folders, with multipart for large files and drag and drop
- Preview images, video, audio, PDF and text or code
- Download, rename, create folders, delete
- Share links that expire after 1 hour to 7 days
- A CORS setup helper that writes the exact rule your bucket needs

## Coming next

- **Azure Blob Storage** and **Google Cloud Storage**
- Encrypted key storage protected by a passphrase
- Storage cost insights: size and estimated monthly cost per folder and storage class
- An optional self-hosted server mode with SSO and team permissions

## Repositories

| Repo | What it is |
|---|---|
| [bucketfox](https://github.com/bucketfox/bucketfox) | The BucketFox web app (Next.js, runs entirely in the browser) |

## Status

Early preview (v0.1). Feedback and issues are very welcome.

Made by [CK Giri](https://github.com/ckgiri).
