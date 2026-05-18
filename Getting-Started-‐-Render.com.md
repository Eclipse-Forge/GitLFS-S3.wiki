# 🚀 Deploying on Render.com

This section walks you through setting up Backblaze and deploying the proxy on Render.

---

## 1. Create a Backblaze B2 Bucket

1. Log in to Backblaze  
2. Go to **Buckets**  
3. Create a new bucket  
4. **IMPORTANT:**  
   - Bucket name must be **lowercase**, **DNS‑compatible**, and may include hyphens  
   - Example:  
     ```
     my-lfs-bucket
     project-lfs-storage
     ```

Backblaze S3 API **does not support uppercase or underscores** in bucket names.

---

## 2. Create an Application Key

1. Go to **App Keys**  
2. Click **Add a New Application Key**  
3. Choose:
   - **Permissions:** Read/Write  
   - **Bucket:** your new bucket  
4. Save the following values:

You will need:

- **KeyID** → `S3_ACCESS_KEY`  
- **Application Key** → `S3_SECRET_KEY`  
- **Bucket Name** → `S3_BUCKET`  
- **Region:** eg. `us-west-004`  
- **Endpoint:** eg. `s3.us-west-004.backblazeb2.com`

---

## 3. Deploy the Proxy on Render

1. Create a new **Web Service**  
2. Connect your GitHub repo  
3. Use these settings:

### **Build Command**
```npm install```

### **Start Command**
```npm start```

Click **Deploy**

---

## 4. Configure Your Git Repository

Inside your project:
```git lfs install```

```git config -f .lfsconfig lfs.url "https://your-service.onrender.com/"```

Test with:
```git add <large-file>```

```git commit -m "Test LFS"```

```git push```

You should see LFS uploading via your Render proxy.
