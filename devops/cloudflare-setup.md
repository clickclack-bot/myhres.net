# Cloudflare Pages Setup for myhres.net

## Overview
Cloudflare Pages provides free, fast hosting for static sites with automatic deployments from GitHub.

---

## Step 1: Connect Repository

1. Log in to [Cloudflare Dashboard](https://dash.cloudflare.com)
2. Navigate to **Workers & Pages** → **Create application** → **Pages**
3. Select **Connect to Git**
4. Authorize Cloudflare to access your GitHub account
5. Select the `myhres-net` repository
6. Click **Begin setup**

---

## Step 2: Build Configuration

Configure the following settings:

| Setting | Value |
|---------|-------|
| **Project name** | `myhres-net` |
| **Production branch** | `main` |
| **Framework preset** | Hugo |
| **Build command** | `hugo --minify` |
| **Build output directory** | `public` |

### Environment Variables

Add these in **Settings → Environment variables**:

| Variable | Value | Environment |
|----------|-------|-------------|
| `HUGO_VERSION` | `0.140.2` | Production & Preview |
| `HUGO_ENV` | `production` | Production only |
| `NODE_VERSION` | `20` | Production & Preview |

> **Note:** Check the latest Hugo version at [gohugo.io](https://gohugo.io/) and update accordingly.

---

## Step 3: Custom Domain Setup

### 3.1 Add Custom Domain

1. Go to your Pages project → **Custom domains**
2. Click **Set up a custom domain**
3. Enter `myhres.net`
4. Click **Continue**

### 3.2 DNS Configuration

If your domain is already on Cloudflare DNS:
- Cloudflare will auto-create the required CNAME record
- Point `myhres.net` → `myhres-net.pages.dev`

If domain is with another registrar:
```
Type: CNAME
Name: @ (or myhres.net)
Target: myhres-net.pages.dev
```

### 3.3 Add www Subdomain (Optional)

1. Add `www.myhres.net` as another custom domain
2. Create redirect rule to redirect www → apex domain

**Page Rule for www redirect:**
```
URL: www.myhres.net/*
Setting: Forwarding URL (301)
Destination: https://myhres.net/$1
```

---

## Step 4: SSL/TLS Configuration

1. Go to **SSL/TLS** in Cloudflare dashboard
2. Set encryption mode to **Full (strict)**
3. Enable **Always Use HTTPS**
4. Enable **Automatic HTTPS Rewrites**

---

## Step 5: Performance Settings

### Caching
1. Navigate to **Caching** → **Configuration**
2. Set **Browser Cache TTL** to **1 month** for static assets
3. Enable **Always Online™**

### Speed
1. Go to **Speed** → **Optimization**
2. Enable **Auto Minify** for JavaScript, CSS, HTML
3. Enable **Brotli** compression
4. Enable **Early Hints**
5. Enable **HTTP/2** and **HTTP/3 (QUIC)**

---

## Step 6: Security Headers

Add security headers via **Rules** → **Transform Rules** → **Modify Response Header**:

```
# Content Security Policy
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self';

# Other Security Headers
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

---

## Build Preview Deployments

Cloudflare Pages automatically creates preview deployments for:
- Every push to non-production branches
- Every pull request

Preview URLs follow the pattern: `<commit-hash>.myhres-net.pages.dev`

---

## Troubleshooting

### Build Failures
1. Check **Deployments** → click failed deployment → view logs
2. Verify Hugo version matches your local development
3. Ensure all theme submodules are properly initialized

### DNS Not Resolving
1. Wait up to 24 hours for DNS propagation
2. Check with: `dig myhres.net`
3. Verify CNAME record is correct

### SSL Certificate Issues
1. Ensure DNS is proxied through Cloudflare (orange cloud)
2. Wait 15-30 minutes for certificate provisioning
3. Check **SSL/TLS** → **Edge Certificates** for status

---

## Useful Commands

```bash
# Test build locally
hugo --minify

# Check Hugo version
hugo version

# Preview site locally
hugo server -D
```

---

## Resources
- [Cloudflare Pages Docs](https://developers.cloudflare.com/pages/)
- [Hugo on Cloudflare Pages](https://developers.cloudflare.com/pages/framework-guides/deploy-a-hugo-site/)
- [Custom Domains Guide](https://developers.cloudflare.com/pages/platform/custom-domains/)
