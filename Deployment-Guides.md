GitLFS‑S3 is stateless and lightweight, making it easy to deploy anywhere.

This page includes deployment instructions for:

- Render  
- Fly.io  
- Railway  
- Docker  
- Bare-metal / self-hosted

---

## Render Deployment

1. Create a new Web Service  
2. Select your GitHub repo  
3. Set environment variables  
4. Choose Node 18+  
5. Deploy

*Detailed Render deployment guide available [here](./Custom-Host---Render.com)*

---

## Fly.io Deployment

1. `fly launch`  
2. `fly secrets set S3_ACCESS_KEY=...  `
3. `fly deploy`

---

## Railway Deployment

1. Create a new project  
2. Add your repo  
3. Configure environment variables  
4. Deploy

---

## Docker Deployment

`docker build -t gitlfs-s3 .`
```
docker run -p 3000:3000 \
  -e S3_ENDPOINT=... \
  -e S3_BUCKET=... \
  gitlfs-s3
```