# Architecture
GitLFS‑S3 acts as a stateless Git LFS “basic” transfer adapter.

---

## High-Level Flow

1. Git LFS client requests upload/download actions
2. GitLFS‑S3 receives the batch request
3. It queries the S3 server if a specified OID exists
4. It signs temporary S3 URLs if no matching OID is present
5. Git LFS client uploads/downloads directly to S3
6. GitLFS‑S3 stores no state or metadata

---

## Why Stateless?

- No database required
- Easy horizontal scaling
- Perfect for serverless or ephemeral hosting
- No cleanup or migrations needed

---

## S3 Compatibility
GitLFS‑S3 uses the AWS SDK v3 S3 client, which supports:

- Backblaze B2
- MinIO
- Wasabi
- AWS S3
- DigitalOcean Spaces
- Cloudflare R2 (with minor adjustments)