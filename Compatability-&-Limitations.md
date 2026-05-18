## Compatibility Notes

GitLFS‑S3 is compatible with any S3-compatible provider.

### Fully Supported Providers
- Backblaze B2 (primary target)
- MinIO
- Wasabi
- AWS S3
- DigitalOcean Spaces
- Cloudflare R2

### NodeJS Version
> Requires Node.JS 18 LTS or newer

---

## Limitations
GitLFS‑S3 is intentionally simple and stateless, this comes with a few known limitations.


### 1. No Protection Against Concurrent Identical Uploads
Duplicate objects may occur if two clients upload the same file simultaneously.


### 2. No Cryptographic Validation
GitLFS‑S3 does not:
- Hash uploaded files
- Verify content integrity
- Detect mismatched OIDs
It trusts Git LFS metadata.


### 3. No Deduplication
The service does not track or index objects, it relies entirely on the S3 provider.


### 4. Basic Rate Limiting
Hosting platform controls rate limits, not GitLFS‑S3. The inbuilt rate limit simply controls how many OIDs will be batched together per request to the S3 server.