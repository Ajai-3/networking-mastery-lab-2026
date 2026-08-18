# Compression & Archives

## Covered Topics

- [Quick-Start (The 3 Ws)](#quick-start-the-3-ws)
- [tar — Tape Archive (.tar / .tar.gz)](#tar--tape-archive-tar--targz)
- [zip & unzip — Standard ZIP Archives](#zip--unzip--standard-zip-archives)

---

## Quick-Start (The 3 Ws)

- **What is it?** Command-line archiving and compression utilities (`tar`, `zip`, `unzip`) used to bundle multiple files into a single compressed file.
- **Why do we use it?** Reduces file transfer size, preserves directory structures, and simplifies software distribution.
- **When do we use it?** Deploying code packages, downloading release assets, or creating directory backups.

---

## tar — Tape Archive (.tar / .tar.gz)

- **What it does:** Bundles files and folders into an archive (`.tar`) and optionally compresses it using gzip (`.tar.gz` or `.tgz`).
- **Why we use it:** `.tar.gz` is the **universal standard archive format** in the Linux, Docker, and DevOps ecosystem.
- **When to use it:** Extracting downloaded software binaries or compressing a directory before uploading to S3 or transferring over SCP.

### Mnemonic for Flags:
- **`c`:** **C**reate an archive.
- **`x`:** **E**xtract an archive.
- **`z`:** Filter through g**Z**ip compression.
- **`v`:** **V**erbose mode (list files being processed).
- **`f`:** **F**ile name (must be the last flag before filename!).

```bash
# Extract a .tar.gz archive (-xzvf)
tar -xzvf release.tar.gz

# Create a compressed .tar.gz archive (-czvf)
tar -czvf app_backup.tar.gz /var/www/app

# Extract to a specific directory (-C)
tar -xzvf release.tar.gz -C /opt/myapp/
```

---

## zip & unzip — Standard ZIP Archives

- **What it does:** Creates and extracts standard `.zip` compressed archives.
- **Why we use it:** Handles cross-platform zip archives sent from Windows or macOS systems.
- **When to use it:** Unpacking zipped AWS Lambda functions or cross-platform data exports.

```bash
# Unzip an archive
unzip bundle.zip

# Create a zip archive recursively (-r)
zip -r myproject.zip /var/www/html
```
