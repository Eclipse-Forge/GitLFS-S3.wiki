### Is this a full Git LFS server?
> No — it only implements the basic transfer adapter. It does not store metadata or manage repositories.

---

### Does it work with GitHub / GitLab?
> Yes — point `.lfsconfig` to your GitLFS‑S3 instance.

---

### Does it verify uploaded files?
> No — it trusts Git LFS metadata and does not hash content, it only requests the file name from the LFS server and checks it's the same as the provided verification request.

---

### Can I use it with any S3 provider?
> Yes — any S3-compatible API works.

---

### Does it store any state?
> No — it is fully stateless.