<div align="center">
  <h1>⚡ NotebookLM Studio</h1>
  <p><strong>5x Faster NotebookLM Watermark Remover</strong></p>
  <p>Remove watermarks from NotebookLM exports in ~30 seconds — server-side processing, mobile-friendly, batch upload.</p>

  <a href="https://notebooklmstudio.com">🌐 Web App</a> •
  <a href="#api-reference">📖 API Docs</a> •
  <a href="#sdk">🛠 SDK</a> •
  <a href="https://notebooklmstudio.com/waitlist">📬 Waitlist</a>

  ![License](https://img.shields.io/badge/license-MIT-blue)
  ![API](https://img.shields.io/badge/API-REST-green)
  ![Formats](https://img.shields.io/badge/formats-MP4%20%7C%20PDF%20%7C%20PNG%20%7C%20JPG-orange)
</div>

---

## Why NotebookLM Studio?

Existing tools use browser-based WebAssembly (FFmpeg.wasm), which is slow and crashes on mobile.

We run native FFmpeg on **AWS Lambda ARM64** — same algorithms, 5-20x faster.

| | NotebookLM Studio | Browser Tools |
|--|:-----------------:|:-------------:|
| **Processing Time** | ⚡ ~30 seconds | 🐌 5-12 minutes |
| **Mobile** | ✅ Perfect | ❌ OOM Crash |
| **Batch Upload** | ✅ 50 files | ❌ 1 file |
| **Share Links** | ✅ Yes | ❌ No |
| **Developer API** | ✅ Pro+ | ❌ No |
| **Formats** | MP4 + PDF + PNG/JPG | PDF / MP4 only |

## Quick Start

### Web App (No Code)

Visit **[notebooklmstudio.com](https://notebooklmstudio.com)** — 50 free credits on sign-up, no card required.

### REST API (Pro+)

```bash
# Upload a file
curl -X POST https://api.notebooklmstudio.com/v1/jobs \
  -H "X-API-Key: YOUR_API_KEY" \
  -F "file=@notebooklm-export.mp4"

# Check status
curl https://api.notebooklmstudio.com/v1/jobs/JOB_ID \
  -H "X-API-Key: YOUR_API_KEY"

# Response
{
  "job_id": "job_abc123",
  "status": "completed",
  "download_url": "https://...",
  "share_url": "https://notebooklmstudio.com/share/xyz",
  "processing_time_ms": 28400
}
```

---

## API Reference

### Base URL
```
https://api.notebooklmstudio.com/v1
```

### Authentication
All API requests require an API key in the header:
```
X-API-Key: YOUR_API_KEY
```

Get your API key at [notebooklmstudio.com/dashboard](https://notebooklmstudio.com/dashboard) (Pro plan required).

---

### Endpoints

#### `POST /jobs` — Create a job

Upload a file for watermark removal.

**Request**
```
Content-Type: multipart/form-data

file        required  File to process (MP4, PDF, PNG, JPG)
webhook_url optional  URL to notify when job completes
```

**Response** `202 Accepted`
```json
{
  "job_id": "job_abc123def456",
  "status": "queued",
  "file_name": "notebooklm-export.mp4",
  "file_size_bytes": 52428800,
  "credits_used": 1,
  "credits_remaining": 499,
  "created_at": "2026-02-20T10:00:00Z"
}
```

---

#### `GET /jobs/{job_id}` — Get job status

**Response** `200 OK`
```json
{
  "job_id": "job_abc123def456",
  "status": "completed",
  "file_name": "notebooklm-export.mp4",
  "download_url": "https://cdn.notebooklmstudio.com/results/...",
  "share_url": "https://notebooklmstudio.com/share/abc123",
  "processing_time_ms": 28400,
  "expires_at": "2026-02-21T10:00:00Z",
  "created_at": "2026-02-20T10:00:00Z",
  "completed_at": "2026-02-20T10:00:28Z"
}
```

**Status values**: `queued` → `processing` → `completed` | `failed`

---

#### `GET /jobs` — List jobs

```bash
curl "https://api.notebooklmstudio.com/v1/jobs?limit=10&offset=0" \
  -H "X-API-Key: YOUR_API_KEY"
```

**Response** `200 OK`
```json
{
  "jobs": [...],
  "total": 42,
  "limit": 10,
  "offset": 0
}
```

---

#### `GET /credits` — Check credits balance

```bash
curl https://api.notebooklmstudio.com/v1/credits \
  -H "X-API-Key: YOUR_API_KEY"
```

**Response** `200 OK`
```json
{
  "plan": "pro",
  "credits_total": 500,
  "credits_used": 47,
  "credits_remaining": 453,
  "reset_date": "2026-03-20T00:00:00Z"
}
```

---

### File Limits

| Plan | File Size | Formats | Batch |
|------|-----------|---------|-------|
| Free | 500MB | MP4, PDF, PNG, JPG | 10 files |
| Pro | 2GB | MP4, PDF, PNG, JPG | 50 files |
| Business | 5GB | All formats | 100 files |

---

### Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 400 | `invalid_file_type` | Unsupported file format |
| 400 | `file_too_large` | Exceeds plan file size limit |
| 401 | `invalid_api_key` | Missing or invalid API key |
| 402 | `insufficient_credits` | Not enough credits |
| 429 | `rate_limit_exceeded` | Too many requests (100 req/min) |
| 500 | `processing_failed` | Server-side processing error |

---

## SDK

### TypeScript / JavaScript

```bash
npm install @notebooklm-studio/sdk
```

```typescript
import { NotebookLMStudio } from '@notebooklm-studio/sdk';

const client = new NotebookLMStudio({
  apiKey: process.env.NLMS_API_KEY,
});

// Simple: upload file, wait for result
const result = await client.removeWatermark('./export.mp4');
console.log(result.downloadUrl); // Direct download URL
console.log(result.shareUrl);    // Shareable link

// Advanced: async with webhook
const job = await client.createJob({
  file: './batch/file1.pdf',
  webhookUrl: 'https://yourapp.com/webhooks/nlms',
});

// Check status
const status = await client.getJob(job.jobId);

// Batch processing
const jobs = await client.batchRemoveWatermark([
  './file1.mp4',
  './file2.pdf',
  './file3.png',
]);
```

### Python

```python
from notebooklm_studio import NotebookLMStudio

client = NotebookLMStudio(api_key=os.environ["NLMS_API_KEY"])

# Simple usage
result = client.remove_watermark("export.mp4")
print(result.download_url)
print(result.share_url)

# Batch processing
results = client.batch_remove_watermark([
    "file1.mp4", 
    "file2.pdf",
    "file3.png"
])

for r in results:
    print(f"{r.file_name}: {r.download_url}")
```

### cURL Examples

```bash
# Video watermark removal
curl -X POST https://api.notebooklmstudio.com/v1/jobs \
  -H "X-API-Key: YOUR_KEY" \
  -F "file=@export.mp4" \
  | jq '.job_id'

# Poll until done
while true; do
  STATUS=$(curl -s "https://api.notebooklmstudio.com/v1/jobs/$JOB_ID" \
    -H "X-API-Key: YOUR_KEY" | jq -r '.status')
  echo "Status: $STATUS"
  [ "$STATUS" = "completed" ] && break
  sleep 3
done

# Download result
DOWNLOAD_URL=$(curl -s "https://api.notebooklmstudio.com/v1/jobs/$JOB_ID" \
  -H "X-API-Key: YOUR_KEY" | jq -r '.download_url')
curl -L "$DOWNLOAD_URL" -o output.mp4
```

---

## Architecture

```
User → CloudFront CDN → API Gateway
                              ↓
                    Lambda Authorizer (JWT/API Key)
                              ↓
                    Process Lambda (Next.js API)
                              ↓
                    SQS Queue → Worker Lambda
                                    ↓
                            S3 Upload ← FFmpeg/OpenCV
                                    ↓ (ARM64 Graviton2)
                            DynamoDB (job status)
                                    ↓
                            S3 Pre-signed URL
                                    ↓
                    ← Download URL + Share URL → User
```

**Key design decisions:**
- **ARM64 Graviton2**: 20% faster + 20% cheaper than x86
- **Lambda Container**: 4GB RAM, native FFmpeg binary (no WASM)
- **SQS Fan-out**: Batch jobs process in parallel
- **S3 Pre-signed URLs**: Secure, time-limited access (1 hour anonymous / 24h registered)

---

## Supported Formats

| Format | Extension | Max Size | Notes |
|--------|-----------|----------|-------|
| Video | `.mp4` | 2GB (Pro) | H.264/H.265, any resolution |
| PDF | `.pdf` | 500MB | All page sizes |
| Image | `.png`, `.jpg`, `.jpeg` | 50MB | RGB/RGBA |

### Watermark Coordinates

NotebookLM watermarks are positioned at:
- **1080p video**: `x=1104, y=656, w=770, h=62`
- **720p video**: `x=736, y=437, w=513, h=41`
- **PDF**: Bottom-right corner (auto-detected)

---

## Pricing

| Plan | Credits | Price | Features |
|------|---------|-------|---------|
| **Free** | 50 (one-time) | $0 | All formats, basic batch |
| **Pro** | 500/month | $9.99/mo | API access, 50-file batch |
| **Business** | 2,000/month | $29.99/mo | Priority processing, team API |

[View full pricing →](https://notebooklmstudio.com/pricing)

---

## FAQ

**Is it legal to remove NotebookLM watermarks?**  
NotebookLM watermarks are informational, not DRM or copyright protection. Removing them from your own exported content is generally acceptable for professional and educational use.

**Are my files stored permanently?**  
No. Anonymous files are deleted within 1 hour. Registered user files are retained for 24 hours, then automatically deleted.

**Does it work on mobile?**  
Yes. Since processing happens server-side (AWS Lambda), there's no memory limitation — unlike browser-based tools that crash on iOS due to memory limits.

**What's the rate limit?**  
100 API requests per minute per API key. Contact us for enterprise limits.

---

## Contributing

Issues and PRs welcome! This repository contains the public SDK and API documentation.

For bug reports: [open an issue](https://github.com/notebooklm-studio/notebooklm-studio/issues)  
For feature requests: [start a discussion](https://github.com/notebooklm-studio/notebooklm-studio/discussions)

---

## License

MIT License — see [LICENSE](LICENSE)

---

<div align="center">
  <p>Built with ❤️ by indie developers frustrated with slow tools</p>
  <a href="https://notebooklmstudio.com">notebooklmstudio.com</a> • 
  <a href="https://twitter.com/MorningInsight3">@MorningInsight3</a>
</div>
