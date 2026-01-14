# Protecting S3 media behind CloudFront (AWS China) — stop direct S3 access + mitigate request floods

This document describes a **practical, production setup** to protect media stored in **Amazon S3 (AWS China regions)** and served via **CloudFront**, to reduce cost impact from abusive traffic and to **block all direct requests to the S3 bucket**.

> Goal: **Only CloudFront can read from S3**, and **only your real users/app can use CloudFront** (rate-limited + optionally gated with signed URLs/cookies).

---

## 1) Block all direct access to the S3 bucket (required)

### 1.1 Enable S3 “Block Public Access” (account + bucket)

In the S3 console:

- **Block all public access** = ON (all 4 toggles)
- **Object Ownership** = “Bucket owner enforced” (disables ACLs)

Also remove any existing public bucket policy / ACLs.

### 1.2 Make CloudFront the *only* reader of your bucket

There are two common patterns:

- **Recommended (modern): Origin Access Control (OAC)**
- **Legacy: Origin Access Identity (OAI)**

Use one (not both). If you’re building fresh, use **OAC**.

---

## 2) Recommended: CloudFront OAC → S3 (best practice)

### 2.1 Create/attach an Origin Access Control (OAC) to the origin

In CloudFront:

- Create an **OAC** (Signing behavior: “Sign requests”).
- Attach it to your S3 origin.
- Ensure your origin uses the **S3 REST endpoint** (not the static website endpoint).

### 2.2 Apply a bucket policy that only allows reads from your distribution

Replace:

- `<ACCOUNT_ID>` with your AWS China account ID
- `<DISTRIBUTION_ID>` with your CloudFront distribution id (e.g. `E123ABC...`)
- `<BUCKET_NAME>` with your bucket

> Note on partitions: In AWS China, ARNs use `arn:aws-cn:...` (not `arn:aws:...`).

**Bucket policy (OAC)**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudFrontServicePrincipalReadOnly",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws-cn:s3:::<BUCKET_NAME>/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws-cn:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
        }
      }
    }
  ]
}
```

**Optional** (recommended if you list objects via CloudFront / need directory-style listing): allow `s3:ListBucket` only when needed:

```json
{
  "Sid": "AllowCloudFrontListBucketIfNeeded",
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:ListBucket",
  "Resource": "arn:aws-cn:s3:::<BUCKET_NAME>",
  "Condition": {
    "StringEquals": {
      "AWS:SourceArn": "arn:aws-cn:cloudfront::<ACCOUNT_ID>:distribution/<DISTRIBUTION_ID>"
    }
  }
}
```

### 2.3 Verify direct S3 access is blocked

Expected outcomes:

- `https://<bucket>.s3.cn-<region>.amazonaws.com/path/to/file.jpg` returns **403 AccessDenied**
- `https://<your-cloudfront-domain>/path/to/file.jpg` returns **200**

If you still can access via S3, you likely have one of:

- A public bucket policy still present
- Block Public Access not fully enabled
- You used S3 **website endpoint** (OAC does not work with it)

---

## 3) Legacy: CloudFront OAI → S3 (if you can’t use OAC)

If you have an old distribution using **OAI**, make sure:

- Bucket is private
- Bucket policy allows the OAI canonical user to read

AWS console can generate the policy for you. Prefer migrating to **OAC** when possible.

---

## 4) Protect CloudFront from “tons of requests” (cost + abuse controls)

Blocking S3 direct access prevents origin bypass, but it **does not stop CloudFront request floods**.
To reduce cost and impact, you need **edge controls**.

### 4.1 Put AWS WAF in front of CloudFront (best control if available)

If your AWS China CloudFront supports AWS WAF association in your setup, attach a Web ACL with:

- **Rate-based rule** (per IP) on your media paths (e.g. `/static/*`, `/media/*`)
  - Start with something like **200–1000 requests / 5 minutes / IP** depending on normal traffic
  - Action: **Block** (or **Challenge/CAPTCHA** if supported and UX is acceptable)
- **IP reputation / anonymous proxy / bad bot rules** (managed rule groups if available)
- **Geo restrictions** if your product only serves certain countries/regions
- **Allowlist** (optional) for your office/VPN/admin IPs, block everything else for admin endpoints

If WAF association to CloudFront is **not available in your AWS China configuration**, alternatives:

- Use your CDN/provider’s integrated WAF/bot features (CloudFront China is operated via local partners).
- Move “hot” endpoints behind **ALB + AWS WAF** (for dynamic), and keep only truly public static assets on CDN.
- Implement **signed URLs/cookies** (below) so attackers can’t just hammer arbitrary objects.

### 4.2 Require authentication for media (strongest: signed URLs / signed cookies)

If media should not be public, do **not** rely on “secret URLs” or `Referer` checks.
Use CloudFront **Signed URLs** or **Signed Cookies**:

- Users must obtain a short-lived signed URL/cookie from your Node.js app
- CloudFront rejects requests missing valid signature (even before hitting S3)

**When to use which**

- **Signed URL**: good when you generate a single file URL at a time (downloads, QR images).
- **Signed cookie**: good for many assets on a page (one cookie unlocks a path pattern).

**Node.js (AWS SDK v3 + CloudFront signer) example (Signed URL)**

```js
import { getSignedUrl } from "@aws-sdk/cloudfront-signer";

const cfDomain = "d111111abcdef8.cloudfront.net";
const keyPairId = process.env.CLOUDFRONT_KEY_PAIR_ID;
const privateKey = process.env.CLOUDFRONT_PRIVATE_KEY_PEM; // load from env/secret manager

export function signMediaUrl(path, ttlSeconds = 300) {
  const url = `https://${cfDomain}${path.startsWith("/") ? "" : "/"}${path}`;
  const dateLessThan = new Date(Date.now() + ttlSeconds * 1000);

  return getSignedUrl({
    url,
    keyPairId,
    privateKey,
    dateLessThan
  });
}
```

Operational tips:

- TTLs: 1–10 minutes for most media.
- Rotate keys periodically.
- Store the private key in a secret manager, not in code or plain env files.

### 4.3 Cache aggressively to reduce S3 origin load and cost

Even if attackers hit CloudFront, caching reduces:

- **S3 GET requests**
- Origin bandwidth

CloudFront settings to review:

- **Cache Policy**: avoid forwarding query strings/cookies/headers unless needed
- **Behavior TTLs**: raise TTL for immutable assets (use filename versioning, e.g. `file.abcd1234.png`)
- Enable **Origin Shield** (where supported) for better cache hit ratio

### 4.4 Block obvious scraping patterns

Common attacks against media:

- Randomized query strings to bypass cache (`?x=123`)
- High-frequency range requests
- Hotlinking from third-party sites

Mitigations:

- Do **not** include query strings in cache key unless required
- If you don’t need it, disallow/limit `Range` requests (or configure WAF rule on `Range` header)
- Consider **signed cookies/URLs** instead of referrer-based blocking

---

## 5) Immediate incident response (when the bill is already exploding)

In order:

- **Enable/attach WAF rate-limit** (or your CDN’s emergency rules) ASAP
- Temporarily **restrict access** (signed URLs only) if acceptable
- Consider lowering exposure by:
  - Blocking suspicious ASNs/countries temporarily
  - Blocking user agents with high request rate
- Increase cache TTLs for immutable assets to reduce origin load

If you are under heavy L7 attack and need help, evaluate:

- **AWS Shield Advanced** (service availability differs in China; check your account/region capabilities)

---

## 6) Monitoring + budget guardrails (so this doesn’t surprise you again)

- **CloudFront access logs / real-time logs**: identify top IPs, paths, UA, querystrings
- **S3 server access logs** (if enabled) to confirm origin patterns
- **CloudWatch alarms**:
  - CloudFront `Requests`, `BytesDownloaded`, `4xxErrorRate`, `5xxErrorRate`
  - S3 `NumberOfObjects`, `AllRequests`, `GetRequests` (if request metrics enabled)
- **AWS Budgets** with email/SNS alerts for both CloudFront and S3

---

## 7) Quick checklist (copy/paste)

- [ ] S3 Block Public Access = ON (bucket + account)
- [ ] Bucket ownership enforced (ACLs disabled)
- [ ] CloudFront uses S3 REST origin (not website endpoint)
- [ ] OAC attached to origin
- [ ] Bucket policy allows **only** `cloudfront.amazonaws.com` with `AWS:SourceArn` = your distribution
- [ ] CloudFront WAF rate-limit enabled (if available) / alternative edge protection enabled
- [ ] Signed URLs/cookies enabled for non-public media
- [ ] Cache policy optimized; query strings not used to bust cache
- [ ] Logs + alarms + budgets configured

