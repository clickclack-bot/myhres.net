# Deployment Checklist for myhres.net

## Pre-Launch Checklist

### Content & SEO
- [ ] All placeholder content replaced with real content
- [ ] Meta descriptions set for all pages
- [ ] Open Graph images created and configured
- [ ] Favicon and apple-touch-icon configured
- [ ] robots.txt configured correctly
- [ ] sitemap.xml generating properly
- [ ] 404 page customized
- [ ] All internal links working

### Performance
- [ ] Images optimized (WebP format, appropriate sizes)
- [ ] CSS/JS minified (Hugo `--minify` flag)
- [ ] Lazy loading enabled for images below fold
- [ ] No render-blocking resources
- [ ] Lighthouse score > 90 for all categories

### Accessibility
- [ ] All images have alt text
- [ ] Color contrast meets WCAG AA standards
- [ ] Keyboard navigation works
- [ ] Skip-to-content link present
- [ ] ARIA labels where needed

### Security
- [ ] No sensitive data in repository
- [ ] External links use `rel="noopener noreferrer"`
- [ ] Forms (if any) have CSRF protection
- [ ] No mixed content warnings

---

## DNS Configuration

### Step 1: Verify Current DNS
```bash
# Check current A/CNAME records
dig myhres.net
dig www.myhres.net

# Check nameservers
dig NS myhres.net
```

### Step 2: Configure DNS Records

If using Cloudflare DNS (recommended):

| Type | Name | Content | Proxy | TTL |
|------|------|---------|-------|-----|
| CNAME | @ | myhres-net.pages.dev | Proxied | Auto |
| CNAME | www | myhres.net | Proxied | Auto |

If using external DNS:

| Type | Name | Content | TTL |
|------|------|---------|-----|
| CNAME | @ | myhres-net.pages.dev | 300 |
| CNAME | www | myhres.net | 300 |

### Step 3: Verify Propagation
```bash
# Check from multiple locations
curl -I https://myhres.net
nslookup myhres.net 8.8.8.8
nslookup myhres.net 1.1.1.1
```

Or use: https://dnschecker.org/#CNAME/myhres.net

---

## SSL Verification

### Cloudflare SSL Settings
- [ ] SSL/TLS encryption mode: **Full (strict)**
- [ ] Edge Certificates: Active
- [ ] Always Use HTTPS: **Enabled**
- [ ] Automatic HTTPS Rewrites: **Enabled**
- [ ] Minimum TLS Version: **TLS 1.2**

### Verify SSL Certificate
```bash
# Check certificate details
openssl s_client -connect myhres.net:443 -servername myhres.net </dev/null 2>/dev/null | openssl x509 -noout -dates -subject

# Check SSL grade
# Visit: https://www.ssllabs.com/ssltest/analyze.html?d=myhres.net
```

### Certificate Checklist
- [ ] Certificate is valid and not expired
- [ ] Certificate covers both `myhres.net` and `www.myhres.net`
- [ ] No mixed content warnings in browser
- [ ] HSTS header present

---

## Cache Configuration

### Cloudflare Caching Rules

**Page Rules (or Cache Rules):**

| URL Pattern | Setting |
|-------------|---------|
| `myhres.net/*.css` | Cache Level: Cache Everything, Edge TTL: 1 month |
| `myhres.net/*.js` | Cache Level: Cache Everything, Edge TTL: 1 month |
| `myhres.net/images/*` | Cache Level: Cache Everything, Edge TTL: 1 month |
| `myhres.net/*.woff2` | Cache Level: Cache Everything, Edge TTL: 1 year |

**Browser Cache TTL Settings:**
- HTML: 4 hours
- CSS/JS: 1 month (with cache busting via Hugo fingerprinting)
- Images: 1 month
- Fonts: 1 year

### Verify Caching
```bash
# Check cache headers
curl -I https://myhres.net/css/main.css

# Look for:
# Cache-Control: public, max-age=...
# CF-Cache-Status: HIT
```

### Cache Purge (when needed)
1. Cloudflare Dashboard → **Caching** → **Configuration**
2. **Purge Everything** or selective purge by URL
3. API method:
```bash
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/purge_cache" \
  -H "Authorization: Bearer {api_token}" \
  -H "Content-Type: application/json" \
  --data '{"purge_everything":true}'
```

---

## Security Headers

### Required Headers

Add via Cloudflare Transform Rules:

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=(), interest-cohort=()
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self'; connect-src 'self'; frame-ancestors 'none';
```

### Verify Headers
```bash
curl -I https://myhres.net

# Or use online tool:
# https://securityheaders.com/?q=myhres.net
```

### Security Grade Target
- [ ] SecurityHeaders.com: **A or A+**
- [ ] SSL Labs: **A or A+**

---

## Post-Launch Verification

### Functional Tests
- [ ] Homepage loads correctly
- [ ] All navigation links work
- [ ] Contact form works (if applicable)
- [ ] RSS feed validates
- [ ] Sitemap accessible at /sitemap.xml

### Cross-Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)

### Performance Validation
```bash
# Run Lighthouse audit
npx lighthouse https://myhres.net --output=html --output-path=./lighthouse-report.html

# PageSpeed Insights
# https://pagespeed.web.dev/report?url=https://myhres.net
```

### Submit to Search Engines
- [ ] Submit sitemap to Google Search Console
- [ ] Submit sitemap to Bing Webmaster Tools
- [ ] Verify site ownership in both

---

## Rollback Plan

If issues occur after deployment:

1. **Immediate:** Cloudflare Pages allows instant rollback
   - Go to **Deployments** → select previous working deployment → **Rollback**

2. **DNS Issues:**
   - Cloudflare has instant DNS updates
   - Can temporarily point to previous hosting if needed

3. **Cache Issues:**
   - Purge Cloudflare cache
   - Hard refresh browsers (Ctrl+Shift+R)

---

## Emergency Contacts

| Service | Dashboard | Status Page |
|---------|-----------|-------------|
| Cloudflare | dash.cloudflare.com | cloudflarestatus.com |
| GitHub | github.com | githubstatus.com |

---

## Sign-off

| Check | Date | Verified By |
|-------|------|-------------|
| Content complete | | |
| Performance validated | | |
| Security headers configured | | |
| DNS propagated | | |
| SSL verified | | |
| **LAUNCH APPROVED** | | |
