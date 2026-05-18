Common issues and solutions.

---

## Git LFS Upload Fails

Check:
- S3 credentials
- Server reachability
- Correct endpoint and region
- Correct `.lfsconfig` URL

---

## 403 or 401 Errors

Usually caused by:
- Incorrect S3 keys
- Wrong region
- Wrong endpoint URL

---

## Objects Not Found

Ensure:
- Bucket name is correct
- Signed URL expiry is long enough
- Git LFS client is using the correct `.lfsconfig`