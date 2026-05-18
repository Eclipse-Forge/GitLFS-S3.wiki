GitLFS‑S3 is configured entirely through environment variables.  
This keeps the service stateless and easy to deploy.

---

## Required Variables
- S3_ENDPOINT — URL of your S3-compatible provider  
- S3_REGION — Region name (Backblaze uses `us-west-002`)  
- S3_BUCKET — Bucket name for storing LFS objects  
- S3_ACCESS_KEY — Access key ID  
- S3_SECRET_KEY — Secret key  

---

## Optional Variables
- S3_FORCE_PATH_STYLE — true/false (default: false)  
- S3_USE_SSL — true/false (default: true)  
- S3_AUTH_EXPIRATION — Signed URL lifetime in seconds (default: 3600)  
- UPLOAD_RATELIMIT — Max uploads per minute per client (default: 30)  
- PORT — Server port (default: 3000 for local dev)