# Monitoring Setup for myhres.net

## Uptime Monitoring

### Recommended: Uptime Robot (Free Tier)
**Website:** https://uptimerobot.com

**Setup:**
1. Create free account
2. Add new monitor:
   - Monitor Type: **HTTP(s)**
   - Friendly Name: `myhres.net`
   - URL: `https://myhres.net`
   - Monitoring Interval: **5 minutes**
3. Configure alerts:
   - Email notifications
   - Optional: Telegram, Slack, Discord webhooks

**Free Tier Includes:**
- 50 monitors
- 5-minute intervals
- Email alerts
- Status page

### Alternative: Better Stack (Formerly Better Uptime)
**Website:** https://betterstack.com/better-uptime

**Why Consider:**
- Beautiful status pages
- Incident management
- 30-second check intervals on paid plans
- Free tier available

### Cloudflare Health Checks (If Using Pro+)
Built-in monitoring for Cloudflare customers:
- Navigate to **Traffic** → **Health Checks**
- Configure endpoint monitoring
- Integrates with Cloudflare notifications

---

## Analytics (Privacy-Respecting)

### Option 1: Cloudflare Web Analytics (Recommended)
**Cost:** Free (with Cloudflare)

**Why Choose This:**
- No cookies, no tracking
- Privacy-first by design
- No impact on performance (edge-based)
- GDPR compliant out of the box
- Core Web Vitals included

**Setup:**
1. Cloudflare Dashboard → **Analytics** → **Web Analytics**
2. Add your site
3. Either:
   - Use automatic setup (if proxied through Cloudflare)
   - Or add JS snippet to site

**Snippet (if needed):**
```html
<!-- Add before </body> -->
<script defer src='https://static.cloudflareinsights.com/beacon.min.js' 
  data-cf-beacon='{"token": "YOUR_TOKEN"}'></script>
```

### Option 2: Plausible Analytics
**Website:** https://plausible.io
**Cost:** €9/month or self-hosted (free)

**Why Choose This:**
- Lightweight (~1KB script)
- Privacy-focused, GDPR compliant
- No cookies
- Open source
- Beautiful dashboard

**Self-Hosted Setup:**
```bash
# Using Docker
git clone https://github.com/plausible/hosting
cd hosting
docker-compose up -d
```

### Option 3: Umami
**Website:** https://umami.is
**Cost:** Free (self-hosted) or hosted plans

**Why Choose This:**
- Open source
- Very lightweight
- Self-hosted option
- Simple, clean interface

### Option 4: GoatCounter
**Website:** https://www.goatcounter.com
**Cost:** Free for non-commercial

**Why Choose This:**
- Extremely simple
- No JavaScript required (pixel tracking available)
- Open source
- Free for personal sites

---

## Performance Monitoring

### Core Web Vitals Monitoring

**Cloudflare Web Analytics** includes:
- Largest Contentful Paint (LCP)
- First Input Delay (FID)
- Cumulative Layout Shift (CLS)

**Google Search Console:**
1. Verify site ownership
2. Navigate to **Experience** → **Core Web Vitals**
3. Monitor mobile and desktop metrics

### Lighthouse CI (Automated)
Already configured in `github-actions.yml`:
- Runs on every push/PR
- Reports performance regression
- Stores results for comparison

### Manual Performance Checks

**Monthly Check Routine:**
```bash
# Run Lighthouse
npx lighthouse https://myhres.net \
  --output=json \
  --output-path=./lighthouse-$(date +%Y%m%d).json

# PageSpeed Insights API
curl "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://myhres.net&strategy=mobile"
```

**Tools to Bookmark:**
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [WebPageTest](https://www.webpagetest.org/)
- [GTmetrix](https://gtmetrix.com/)

---

## Error Monitoring

### Browser Errors
For a static site, most errors will be:
- 404s (broken links)
- Asset loading failures

**Monitor via Cloudflare:**
- **Analytics** → **Traffic** shows 4xx/5xx errors
- Set up notifications for error spikes

### Broken Link Detection
**Automated (GitHub Actions):**
Already configured - runs on every PR

**Manual Check:**
```bash
# Using lychee (fast link checker)
lychee https://myhres.net --verbose

# Using wget
wget --spider -r -nd -nv -o linkcheck.log https://myhres.net
```

---

## Status Page (Optional)

### Cloudflare Status Page
If using Cloudflare for uptime monitoring, status page included.

### Uptime Robot Status Page
1. Dashboard → **Status Pages** → **Add Status Page**
2. Configure public URL
3. Add your monitors
4. Customize branding

### Self-Hosted: Upptime
**Website:** https://upptime.js.org

**Why Consider:**
- GitHub-powered (no server needed)
- Free
- Open source
- Uses GitHub Issues for incidents

**Setup:**
1. Fork [upptime/upptime](https://github.com/upptime/upptime)
2. Configure `.upptimerc.yml`:
```yaml
sites:
  - name: myhres.net
    url: https://myhres.net

status-website:
  cname: status.myhres.net
  name: myhres.net Status
```

---

## Alerting Configuration

### Alert Channels
Configure at least 2 channels for redundancy:

| Priority | Channel | Use Case |
|----------|---------|----------|
| High | SMS/Call | Site down > 5 minutes |
| Medium | Email | Performance degradation |
| Low | Telegram/Discord | All notifications |

### Recommended Alert Rules

| Condition | Severity | Action |
|-----------|----------|--------|
| Site down | Critical | Immediate notification |
| Response time > 2s | Warning | Email notification |
| SSL certificate expiring < 14 days | Warning | Email notification |
| Error rate > 5% | Warning | Review logs |

---

## Monthly Monitoring Routine

### Week 1: Performance
- [ ] Run Lighthouse audit
- [ ] Review Core Web Vitals in Search Console
- [ ] Check PageSpeed Insights

### Week 2: Security
- [ ] Check SSL certificate expiry
- [ ] Verify security headers (securityheaders.com)
- [ ] Review Cloudflare security events

### Week 3: Content
- [ ] Run broken link checker
- [ ] Review 404 errors in analytics
- [ ] Check sitemap validity

### Week 4: Analytics Review
- [ ] Review traffic trends
- [ ] Check top pages
- [ ] Review geographic distribution
- [ ] Note any anomalies

---

## Quick Reference

### Monitoring Stack (Recommended Free Setup)

| Need | Solution | Cost |
|------|----------|------|
| Uptime | Uptime Robot | Free |
| Analytics | Cloudflare Web Analytics | Free |
| Performance | Lighthouse CI (GitHub Actions) | Free |
| Errors | Cloudflare Dashboard | Free |
| Status Page | Uptime Robot | Free |

### Dashboard Links
- Cloudflare: https://dash.cloudflare.com
- Uptime Robot: https://uptimerobot.com/dashboard
- Google Search Console: https://search.google.com/search-console
- PageSpeed: https://pagespeed.web.dev/

---

## Summary

For a personal portfolio site, keep monitoring simple:

1. **Uptime Robot** - Know when the site is down
2. **Cloudflare Analytics** - Privacy-respecting traffic insights
3. **GitHub Actions** - Catch performance regressions
4. **Monthly manual checks** - Stay on top of security & performance

No need for complex APM or expensive monitoring tools for a static site. These free tools provide excellent coverage.
