This guide walks you through setting up GitLFS‑S3 for the first time on custom infrastructure.

---

## Prerequisites

- Node.js 18 or newer  
- An S3‑compatible storage provider (Backblaze B2 recommended)  
- A Git repository with Git LFS enabled

---

## Installation

Clone the repository and install dependencies:
```
git clone https://github.com/Eclipse-Forge/GitLFS-S3.git  
cd GitLFS-S3  
npm install
```
---

## Environment Variables
Configure your environment variables according to your deployment. Read more about what is needed in [Configuration & .env](./Configuration & .env)

## Running the Server

`npm start`

---

## Configure Git LFS

Add or edit `.lfsconfig` in your repository:
```
[lfs]  
    url = "http://your-server.com/lfs"
```
Then track and push files:
```
git lfs track "*.bin"
git add .gitattributes
git add file.bin
git commit -m "Add LFS file"
git push
```

Your Git LFS client will now upload and download objects through GitLFS‑S3.