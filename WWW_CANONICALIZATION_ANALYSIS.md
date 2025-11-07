# WWW Canonicalization Issue - Analysis Report

**Date:** 2025-11-07
**Project:** Sports Orthopedics Institute Website
**Issue:** All www versions of pages are non-indexable and canonicalized incorrectly

---

## Executive Summary

The website has **critical SEO issues** related to canonical URL configuration that are causing all www versions of pages to be non-indexable. The root causes are:

1. **Hardcoded incorrect metadataBase** in the root layout pointing to a Railway deployment URL
2. **Mismatch between robots.txt and sitemap.xml** regarding www vs non-www preference
3. **Missing server-level redirects** from www to non-www (or vice versa)
4. **Inconsistent domain configurations** across different files
5. **No canonical URL specification** on most page types

---

## Root Causes Identified

### 1. **Incorrect metadataBase in Root Layout** ⚠️ CRITICAL

**File:** `src/app/layout.tsx` (Line 34)

```typescript
metadataBase: new URL("https://fordoc-production.up.railway.app"),
```

**Issue:** This is hardcoded to a Railway deployment URL instead of the actual production domain. This means:
- All pages inherit this incorrect base URL
- Canonical tags point to `fordoc-production.up.railway.app` instead of `sportsorthopedics.in`
- Search engines are confused about the actual domain
- When users visit `www.sportsorthopedics.in`, the canonical tag still points to the Railway URL

**Impact:** 🔴 **CRITICAL** - This is the primary reason for canonicalization issues.

---

### 2. **Mismatch in robots.txt vs sitemap.xml** ⚠️ HIGH

**robots.txt** (`public/robots.txt` - Line 8):
```
Host: https://www.sportsorthopedics.in
```
Declares preference for **www version**

**sitemap.xml** (`public/sitemap.xml`):
```xml
<loc>https://sportsorthopedics.in/</loc>
<loc>https://sportsorthopedics.in/bone-joint-school/knee-pain</loc>
<!-- All URLs use non-www -->
```
All URLs use **non-www version**

**Issue:** Search engines receive conflicting signals:
- robots.txt says "prefer www"
- sitemap.xml says "use non-www"
- Actual canonical tags point to a different domain entirely

**Impact:** 🟡 **HIGH** - Causes indexing confusion and dilutes SEO authority.

---

### 3. **No Server-Level Redirects** ⚠️ HIGH

**File:** `src/middleware.ts`

**Current State:**
- Middleware only handles authentication for admin routes
- No www → non-www (or non-www → www) redirect logic
- No domain canonicalization at server level

**File:** `next.config.mjs` (Lines 150-183)

**Current State:**
- Contains redirects for renamed routes
- NO redirects for www/non-www handling

**Issue:**
- When users access `www.sportsorthopedics.in`, no redirect to `sportsorthopedics.in`
- Both versions are accessible, causing duplicate content issues
- Search engines see two versions of every page

**Impact:** 🟡 **HIGH** - Duplicate content penalties, split page authority.

---

### 4. **Inconsistent Domain Configurations** ⚠️ MEDIUM

Multiple hardcoded domain references found across the codebase:

| File Location | Domain Referenced | Line(s) |
|--------------|-------------------|---------|
| `src/app/layout.tsx` | `https://fordoc-production.up.railway.app` | 34, 41, 23 |
| `src/app/blogs/[slug]/page.tsx` | `https://staged-doc.up.railway.app` | 50 |
| `src/app/publications/[slug]/page.tsx` | `https://sportsorthopedics.com.sg` | 234, 289 |
| `src/app/bone-joint-school/[slug]/page.tsx` | `https://sportsorthopedics.in` | 440 |
| `next-sitemap.config.cjs` | `https://sportsorthopedics.in` | 3 |
| `public/robots.txt` | `https://www.sportsorthopedics.in` | 8 |
| `public/sitemap.xml` | `https://sportsorthopedics.in` | All URLs |
| `.env.production` (NEXT_PUBLIC_DOMAIN) | `https://bookingdoc-production.up.railway.app` | 3 |

**Issue:**
- Different pages reference different domains
- Some reference Singapore domain (.com.sg)
- No centralized domain configuration
- Environment variables not consistently used

**Impact:** 🟠 **MEDIUM** - Inconsistent metadata, broken social sharing, confused analytics.

---

### 5. **Missing Canonical Tags on Most Pages** ⚠️ MEDIUM

**Pages WITH canonical specification:**
- ✅ `src/app/layout.tsx` - Homepage only (but wrong base)
- ✅ `src/app/publications/[slug]/page.tsx` - Lines 54-56
- ✅ `src/app/bone-joint-school/[slug]/page.tsx` - Lines 200-203

**Pages WITHOUT canonical specification:**
- ❌ `src/app/blogs/[slug]/page.tsx` - No canonical tag
- ❌ `src/app/[slug]/page.tsx` - No canonical tag (landing pages)
- ❌ `src/app/procedure-surgery/[slug]/page.tsx` - No metadata file found
- ❌ `src/app/surgeons-staff/[slug]/page.tsx` - Not checked but likely missing
- ❌ Most other dynamic pages

**Issue:**
- Pages without explicit canonical tags inherit the incorrect metadataBase
- No way to specify preferred version (www vs non-www)
- Relative canonical paths become absolute with wrong domain

**Impact:** 🟠 **MEDIUM** - All pages affected by wrong base URL.

---

### 6. **Environment Variable Issues** ⚠️ MEDIUM

**Missing Variables:**
- `SITE_URL` - Referenced in `next-sitemap.config.cjs` but not defined in `.env` files
- `NEXT_PUBLIC_SITE_URL` - Referenced in `src/app/publications/[slug]/page.tsx` but not defined
- `NEXT_PUBLIC_BASE_URL` - Referenced in `src/app/bone-joint-school/[slug]/page.tsx` but not defined

**Inconsistent Variables:**
- `.env.production` has `NEXT_PUBLIC_DOMAIN="https://bookingdoc-production.up.railway.app"`
- `.env.development` has `NEXT_PUBLIC_DOMAIN="http://localhost:3000"`
- Neither match the actual production domain `sportsorthopedics.in`

**Impact:** 🟠 **MEDIUM** - Fallback values used, inconsistent behavior.

---

## Technical Analysis

### How Next.js Metadata Works

Next.js 14 App Router uses the following hierarchy for metadata:

1. **Root Layout** (`layout.tsx`) defines `metadataBase`
2. **Page metadata** can override with `alternates.canonical`
3. If no canonical specified, Next.js uses: `metadataBase + pathname`

**Current Flow:**
```
User visits: www.sportsorthopedics.in/blogs/knee-pain
↓
Next.js renders page with canonical: https://fordoc-production.up.railway.app/blogs/knee-pain
↓
Search engine sees canonical pointing to different domain
↓
www.sportsorthopedics.in version marked as duplicate/non-canonical
↓
Only fordoc-production.up.railway.app version indexed (which may not exist!)
```

---

## SEO Impact Assessment

### Current State Issues:

1. **Duplicate Content:** Both www and non-www versions accessible
2. **Incorrect Canonicals:** All pages point to Railway deployment URL
3. **Lost Link Equity:** Inbound links to www version don't count for non-www (no redirect)
4. **Indexing Issues:** Search engines may not index www version at all
5. **Ranking Dilution:** PageRank split between multiple versions
6. **User Experience:** Inconsistent URLs in search results

### Severity: 🔴 CRITICAL

This issue affects **100% of pages** on the website and could result in:
- Significant loss of organic search traffic
- Confusion in Google Search Console
- Lower search rankings due to duplicate content
- Wasted crawl budget
- Poor user trust (mixed domain names in search results)

---

## Detailed File-by-File Analysis

### 1. `src/app/layout.tsx`

**Current Configuration:**
```typescript
export const metadata: Metadata = {
  metadataBase: new URL("https://fordoc-production.up.railway.app"),
  alternates: {
    canonical: "/",
  },
  openGraph: {
    url: "https://fordoc-production.up.railway.app",
    // ...
  },
  // ...
}
```

**Issues:**
- Wrong domain in metadataBase
- Wrong domain in OpenGraph URL
- Author URL points to wrong domain (line 23)

**Affected:**
- All pages inherit this metadataBase
- All social media sharing uses wrong domain
- All canonical URLs point to wrong domain

---

### 2. `src/app/blogs/[slug]/page.tsx`

**Current Configuration:**
```typescript
export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const post = await getPostBySlug(params.slug);

  return {
    title: post.meta_title || post.title,
    description: post.meta_description || post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: post.featured_image_url ? [post.featured_image_url] : [],
    },
    // NO canonical specified!
  };
}
```

**Issues:**
- No canonical URL specified
- Inherits wrong metadataBase from root layout
- Social share URLs use fallback: `https://staged-doc.up.railway.app` (line 50)

**Affected:**
- All blog post pages
- Approximately 50+ URLs based on sitemap

---

### 3. `src/app/publications/[slug]/page.tsx`

**Current Configuration:**
```typescript
return {
  title: publication.meta_title || `${cleanTitle} | Sports Orthopedics`,
  description: publication.meta_description || `Read about ${cleanTitle}...`,
  alternates: {
    canonical: publication.canonical_url || `/publications/${publication.slug}`,
  },
  // ...
};
```

**Issues:**
- Has canonical configuration ✅
- BUT uses relative path which gets combined with wrong metadataBase
- Social URLs use undefined env var with fallback to `.com.sg` domain (lines 234, 289)
- Wrong domain fallback: `sportsorthopedics.com.sg` instead of `.in`

**Affected:**
- All publication pages
- Approximately 20+ URLs based on sitemap

---

### 4. `src/app/bone-joint-school/[slug]/page.tsx`

**Current Configuration:**
```typescript
return {
  title: topicData.metaTitle || `${topicData.title} | Sports Orthopedics`,
  description: topicData.metaDescription || `Learn about ${topicData.title.toLowerCase()}...`,
  ...(topicData.canonicalUrl && {
    alternates: {
      canonical: topicData.canonicalUrl
    }
  }),
  // ...
};
```

**Issues:**
- Conditional canonical (only if canonicalUrl exists in data)
- If not provided in CMS, no canonical specified → uses wrong metadataBase
- Social share URLs use undefined env var with fallback: `https://sportsorthopedics.in` (line 440)

**Affected:**
- Bone & Joint School pages
- Approximately 30+ educational topic pages

---

### 5. `src/app/[slug]/page.tsx` (Landing Pages & Blog Posts at Root)

**Current Configuration:**
```typescript
export async function generateMetadata({ params }: LandingPageProps) {
  const landingPage = await getLandingPageBySlug(params.slug);

  if (landingPage) {
    return {
      title: landingPage.meta_title || landingPage.title,
      description: landingPage.meta_description || landingPage.content_text?.substring(0, 160),
      openGraph: {
        title: landingPage.meta_title || landingPage.title,
        description: landingPage.meta_description || landingPage.content_text?.substring(0, 160),
        images: landingPage.featured_image_url ? [getImageUrl(landingPage.featured_image_url)] : [],
      },
      // NO canonical!
    };
  }
  // ...
}
```

**Issues:**
- No canonical URL specified for landing pages
- No canonical for blog posts rendered at root level
- Inherits wrong metadataBase

**Affected:**
- Landing pages at root level
- Blog posts served at root (due to rewrite rules)
- Approximately 50+ URLs based on sitemap

---

### 6. `next-sitemap.config.cjs`

**Current Configuration:**
```javascript
module.exports = {
  siteUrl: process.env.SITE_URL || 'https://sportsorthopedics.in',
  generateRobotsTxt: true,
  // ...
}
```

**Issues:**
- References `SITE_URL` environment variable which is NOT defined
- Falls back to non-www version: `https://sportsorthopedics.in`
- Conflicts with robots.txt Host declaration (www version)

**Note:** The sitemap in public/ appears to be manually created, not generated by next-sitemap

---

### 7. `public/robots.txt`

**Current Configuration:**
```
User-agent: *
Allow: /
Disallow: /api
Disallow: /admin

Host: https://www.sportsorthopedics.in

Sitemap: https://www.sportsorthopedics.in/sitemap.xml
```

**Issues:**
- Declares Host as www version
- Sitemap URL points to www version
- But actual sitemap.xml contains non-www URLs
- Conflicting signals to search engines

---

### 8. `public/sitemap.xml`

**Current Configuration:**
- All URLs use non-www: `https://sportsorthopedics.in`
- Appears to be manually created (old dates: 2025-05-12)
- Not dynamically generated

**Issues:**
- Conflicts with robots.txt Host declaration
- Out of date (based on timestamps)
- Should be dynamically generated
- Should match canonical URL strategy

---

### 9. `src/middleware.ts`

**Current Configuration:**
```typescript
export function middleware(request: NextRequest) {
  // Only handles auth for admin routes
  // No www/non-www handling
}

export const config = {
  matcher: ['/admin/:path*', '/api/admin/:path*']
};
```

**Issues:**
- No domain canonicalization
- No www to non-www redirect (or vice versa)
- Middleware could be used to enforce preferred domain

---

### 10. `next.config.mjs`

**Current Configuration:**
```javascript
async redirects() {
  return [
    {
      source: '/publication/:slug',
      destination: '/publications/:slug',
      permanent: true,
    },
    // Other route redirects...
    // NO www handling!
  ];
}
```

**Issues:**
- No www to non-www redirect
- No hostname-based redirects configured

---

## Recommended Solutions

### Solution 1: Fix metadataBase in Root Layout (IMMEDIATE - CRITICAL)

**File:** `src/app/layout.tsx`

**Current (Line 34):**
```typescript
metadataBase: new URL("https://fordoc-production.up.railway.app"),
```

**Recommended Fix:**
```typescript
metadataBase: new URL(process.env.NEXT_PUBLIC_SITE_URL || "https://sportsorthopedics.in"),
```

**Also Update Lines:**
- Line 23 (authors URL)
- Line 41 (OpenGraph URL)

**Changes Required:**
```typescript
export const metadata: Metadata = {
  // ...
  authors: [{
    name: "Sports Orthopedics Institute",
    url: process.env.NEXT_PUBLIC_SITE_URL || "https://sportsorthopedics.in"
  }],
  // ...
  metadataBase: new URL(process.env.NEXT_PUBLIC_SITE_URL || "https://sportsorthopedics.in"),
  alternates: {
    canonical: "/",
  },
  openGraph: {
    title: "Sports Orthopedics Institute | Excellence in Motion",
    description: "Specialized orthopedic care for sports injuries...",
    url: process.env.NEXT_PUBLIC_SITE_URL || "https://sportsorthopedics.in",
    siteName: "Sports Orthopedics Institute",
    // ...
  },
  // ...
}
```

**Priority:** 🔴 **IMMEDIATE**
**Impact:** Fixes canonical URLs for all pages
**Risk:** Low - Simple value change

---

### Solution 2: Add Environment Variable (IMMEDIATE)

**Files to Update:**
- `.env.production`
- `.env.development`
- `.env.template`

**Add to all .env files:**
```env
# Site Configuration
NEXT_PUBLIC_SITE_URL="https://sportsorthopedics.in"
SITE_URL="https://sportsorthopedics.in"
```

**Update in `.env.production`:**
```env
NEXT_PUBLIC_DOMAIN="https://sportsorthopedics.in"
NEXT_PUBLIC_SITE_URL="https://sportsorthopedics.in"
SITE_URL="https://sportsorthopedics.in"
```

**Priority:** 🔴 **IMMEDIATE**
**Impact:** Provides consistent domain across all pages
**Risk:** Low - Additive change

---

### Solution 3: Implement WWW to Non-WWW Redirect (HIGH PRIORITY)

**Option A: Middleware-based (Recommended)**

**File:** `src/middleware.ts`

Add at the beginning of middleware function:

```typescript
export function middleware(request: NextRequest) {
  const hostname = request.headers.get('host') || '';

  // Redirect www to non-www
  if (hostname.startsWith('www.')) {
    const url = request.nextUrl.clone();
    url.hostname = hostname.replace('www.', '');
    return NextResponse.redirect(url, 301);
  }

  // ... existing auth logic
}

export const config = {
  matcher: [
    // Match all routes for www redirect
    '/((?!_next/static|_next/image|favicon.ico).*)',
    // Keep existing admin matchers
    '/admin/:path*',
    '/api/admin/:path*'
  ]
};
```

**Option B: Next.js Config (Alternative)**

**File:** `next.config.mjs`

Add to redirects:

```javascript
async redirects() {
  return [
    // WWW to non-WWW redirect
    {
      source: '/:path*',
      has: [
        {
          type: 'host',
          value: 'www.sportsorthopedics.in',
        },
      ],
      destination: 'https://sportsorthopedics.in/:path*',
      permanent: true,
    },
    // ... existing redirects
  ];
}
```

**Priority:** 🟡 **HIGH**
**Impact:** Prevents duplicate content, consolidates authority
**Risk:** Medium - Requires testing on production

---

### Solution 4: Fix robots.txt (HIGH PRIORITY)

**File:** `public/robots.txt`

**Current:**
```
Host: https://www.sportsorthopedics.in
Sitemap: https://www.sportsorthopedics.in/sitemap.xml
```

**Recommended:**
```
# Removed Host directive (deprecated)
# Use non-www version for consistency

Sitemap: https://sportsorthopedics.in/sitemap.xml
```

**Priority:** 🟡 **HIGH**
**Impact:** Aligns with non-www preference
**Risk:** Low - Simple text change

---

### Solution 5: Update Sitemap Configuration (MEDIUM PRIORITY)

**File:** `next-sitemap.config.cjs`

**Current:**
```javascript
siteUrl: process.env.SITE_URL || 'https://sportsorthopedics.in',
```

**Recommended (Keep as is, but ensure env var is set):**
```javascript
module.exports = {
  siteUrl: process.env.SITE_URL || 'https://sportsorthopedics.in',
  generateRobotsTxt: true,
  generateIndexSitemap: true,
  changefreq: 'weekly',
  priority: 0.7,
  sitemapSize: 5000,
  exclude: ['/api/*', '/admin/*', '/server-sitemap.xml'],
  robotsTxtOptions: {
    policies: [
      {
        userAgent: '*',
        allow: '/',
        disallow: ['/api', '/admin'],
      },
    ],
  },
}
```

**Additional:** Regenerate sitemap with:
```bash
npm run postbuild
```

**Priority:** 🟠 **MEDIUM**
**Impact:** Ensures sitemap stays current
**Risk:** Low

---

### Solution 6: Add Canonical Tags to Missing Pages (MEDIUM PRIORITY)

**Files to Update:**

#### A. `src/app/blogs/[slug]/page.tsx`

Add to generateMetadata return:

```typescript
return {
  title: post.meta_title || post.title,
  description: post.meta_description || post.excerpt,
  alternates: {
    canonical: `/blogs/${params.slug}`,  // Add this
  },
  openGraph: {
    // ...
  },
};
```

#### B. `src/app/[slug]/page.tsx`

Add for landing pages:

```typescript
if (landingPage) {
  return {
    title: landingPage.meta_title || landingPage.title,
    description: landingPage.meta_description || ...,
    alternates: {
      canonical: `/${params.slug}`,  // Add this
    },
    openGraph: {
      // ...
    },
  };
}
```

#### C. `src/app/procedure-surgery/[slug]/page.tsx`

Create a `generateMetadata` function:

```typescript
export async function generateMetadata({ params }: ProcedurePageProps): Promise<Metadata> {
  const procedure = await getProcedureSurgeryBySlug(params.slug);

  if (!procedure) {
    return {
      title: 'Procedure Not Found',
    };
  }

  return {
    title: procedure.meta_title || `${procedure.title} | Sports Orthopedics`,
    description: procedure.meta_description || procedure.content_text?.substring(0, 160),
    alternates: {
      canonical: `/procedure-surgery/${params.slug}`,
    },
    openGraph: {
      title: procedure.title,
      description: procedure.meta_description || procedure.content_text?.substring(0, 160),
      images: procedure.featured_image_url ? [getImageUrl(procedure.featured_image_url)] : [],
    },
  };
}
```

**Priority:** 🟠 **MEDIUM**
**Impact:** Explicit control over canonical URLs
**Risk:** Low - Additive changes

---

### Solution 7: Fix Hardcoded Domain References (MEDIUM PRIORITY)

**Files to Update:**

#### A. `src/app/blogs/[slug]/page.tsx` (Line 50)

**Current:**
```typescript
const baseUrl = process.env.NEXT_PUBLIC_DOMAIN || 'https://staged-doc.up.railway.app';
```

**Recommended:**
```typescript
const baseUrl = process.env.NEXT_PUBLIC_SITE_URL || 'https://sportsorthopedics.in';
```

#### B. `src/app/publications/[slug]/page.tsx` (Lines 234, 289)

**Current:**
```typescript
url={`${process.env.NEXT_PUBLIC_SITE_URL || 'https://sportsorthopedics.com.sg'}/publications/${publication.slug}`}
```

**Recommended:**
```typescript
url={`${process.env.NEXT_PUBLIC_SITE_URL || 'https://sportsorthopedics.in'}/publications/${publication.slug}`}
```

**Priority:** 🟠 **MEDIUM**
**Impact:** Consistent domain in social shares
**Risk:** Low

---

### Solution 8: Server Configuration (If Applicable)

If deployed behind a reverse proxy (Nginx, Apache, Cloudflare):

**Nginx Example:**
```nginx
server {
    listen 80;
    server_name www.sportsorthopedics.in;
    return 301 $scheme://sportsorthopedics.in$request_uri;
}
```

**Cloudflare Page Rule:**
```
www.sportsorthopedics.in/*
Forwarding URL (301 - Permanent Redirect)
https://sportsorthopedics.in/$1
```

**Priority:** 🟡 **HIGH** (if using proxy)
**Impact:** Server-level redirect (fastest)
**Risk:** Low - Can be done independently

---

## Implementation Roadmap

### Phase 1: IMMEDIATE (Deploy Today) 🔴

1. ✅ Fix `metadataBase` in `src/app/layout.tsx`
2. ✅ Add `NEXT_PUBLIC_SITE_URL` to environment variables
3. ✅ Update OpenGraph and author URLs in root layout
4. ✅ Deploy to production
5. ✅ Verify canonical tags are correct

**Testing:**
```bash
# Check canonical tag on homepage
curl -s https://sportsorthopedics.in | grep -i canonical

# Expected: <link rel="canonical" href="https://sportsorthopedics.in/" />
```

**Time Estimate:** 30 minutes
**Risk:** Low
**Impact:** Immediate fix for canonical URLs

---

### Phase 2: HIGH PRIORITY (Deploy This Week) 🟡

1. ✅ Implement www to non-www redirect (Middleware or Next.js config)
2. ✅ Update `robots.txt` to remove www Host directive
3. ✅ Test redirects work correctly
4. ✅ Submit updated sitemap to Google Search Console
5. ✅ Monitor for any 404s or redirect loops

**Testing:**
```bash
# Test www redirect
curl -I https://www.sportsorthopedics.in

# Expected: 301 Redirect to https://sportsorthopedics.in
```

**Time Estimate:** 1-2 hours
**Risk:** Medium (requires production testing)
**Impact:** Eliminates duplicate content issues

---

### Phase 3: MEDIUM PRIORITY (Deploy Next Week) 🟠

1. ✅ Add canonical tags to all missing page types:
   - Blog posts (`src/app/blogs/[slug]/page.tsx`)
   - Landing pages (`src/app/[slug]/page.tsx`)
   - Procedure pages (`src/app/procedure-surgery/[slug]/page.tsx`)
   - Staff pages (if missing)
2. ✅ Fix hardcoded domain references
3. ✅ Update sitemap generation configuration
4. ✅ Regenerate sitemap
5. ✅ Update all env files with correct variables

**Time Estimate:** 2-3 hours
**Risk:** Low
**Impact:** Complete canonical URL coverage

---

### Phase 4: CLEANUP & OPTIMIZATION (Optional) 🔵

1. ✅ Remove old/hardcoded domains from all files
2. ✅ Create centralized config for domain
3. ✅ Set up dynamic sitemap generation
4. ✅ Add sitemap to build process
5. ✅ Document canonical URL strategy for future developers
6. ✅ Add canonical URL validation tests

**Time Estimate:** 2-4 hours
**Risk:** Low
**Impact:** Long-term maintainability

---

## Testing & Validation

### Pre-Deployment Testing

1. **Local Development:**
   ```bash
   # Set environment variable
   export NEXT_PUBLIC_SITE_URL="http://localhost:3000"

   # Run dev server
   npm run dev

   # Check canonical tag
   curl -s http://localhost:3000 | grep canonical
   ```

2. **Build Test:**
   ```bash
   npm run build
   npm run start
   ```

3. **Check All Page Types:**
   - Homepage: `/`
   - Blog post: `/blogs/knee-pain`
   - Publication: `/publications/acl-ligament-made-simple`
   - Procedure: `/procedure-surgery/acl-reconstruction`
   - Bone & Joint: `/bone-joint-school/knee-pain`
   - Landing page: `/history-of-sports-orthopaedics`

---

### Post-Deployment Validation

1. **Canonical Tag Verification:**
   ```bash
   # Homepage
   curl -s https://sportsorthopedics.in | grep -o '<link[^>]*rel="canonical"[^>]*>'

   # Blog page
   curl -s https://sportsorthopedics.in/blogs/knee-pain | grep -o '<link[^>]*rel="canonical"[^>]*>'
   ```

   **Expected Output:**
   ```html
   <link rel="canonical" href="https://sportsorthopedics.in/" />
   <link rel="canonical" href="https://sportsorthopedics.in/blogs/knee-pain" />
   ```

2. **WWW Redirect Test:**
   ```bash
   curl -I https://www.sportsorthopedics.in
   ```

   **Expected Output:**
   ```
   HTTP/1.1 301 Moved Permanently
   Location: https://sportsorthopedics.in/
   ```

3. **OpenGraph Tags:**
   ```bash
   curl -s https://sportsorthopedics.in | grep -o '<meta[^>]*property="og:url"[^>]*>'
   ```

   **Expected:**
   ```html
   <meta property="og:url" content="https://sportsorthopedics.in/" />
   ```

4. **Sitemap Validation:**
   - Visit: `https://sportsorthopedics.in/sitemap.xml`
   - Verify all URLs use `https://sportsorthopedics.in` (non-www)
   - Validate XML syntax

5. **Search Console:**
   - Submit updated sitemap
   - Request re-indexing of key pages
   - Monitor for crawl errors
   - Check canonical tag in URL Inspection tool

---

### SEO Monitoring (Post-Fix)

**Week 1-2:**
- Monitor Google Search Console for:
  - Duplicate content reports
  - Canonical tag errors
  - Coverage issues
  - Index status changes

**Week 3-4:**
- Check for ranking changes
- Monitor organic traffic
- Verify proper indexing of preferred URLs

**Month 2:**
- Analyze impact on search visibility
- Check for any remaining canonicalization issues
- Monitor for 404 errors from old canonicals

---

## Risk Assessment

### Implementation Risks

| Risk | Severity | Mitigation |
|------|----------|------------|
| Redirect loop with www handling | Medium | Test thoroughly on staging; implement only one redirect method |
| Temporary ranking drop during transition | Low | Normal for canonical changes; should recover in 2-4 weeks |
| Broken internal links | Low | All links are relative; should work regardless of domain |
| Social share counts reset | Medium | Unavoidable when changing canonical URLs; minor impact |
| Analytics data inconsistency | Low | Set up domain consolidation in GA4 |
| Cached pages showing old canonicals | Low | Clears naturally; can force with CDN purge if needed |

### Rollback Plan

If issues occur:

1. **Immediate:** Revert `src/app/layout.tsx` changes
2. **Remove:** www redirect from middleware/config
3. **Restore:** Previous environment variables
4. **Deploy:** Previous version
5. **Monitor:** For traffic/ranking stabilization

**Recovery Time:** < 30 minutes

---

## Expected Outcomes

### Immediate (Day 1)

- ✅ All canonical tags point to correct domain (`sportsorthopedics.in`)
- ✅ No more references to Railway deployment URLs
- ✅ Consistent metadataBase across site

### Short-term (Week 1-2)

- ✅ WWW version redirects to non-www
- ✅ Single canonical version of each page
- ✅ robots.txt and sitemap aligned
- ✅ Google Search Console shows correct canonicals

### Medium-term (Month 1)

- ✅ Improved crawl efficiency
- ✅ Consolidated page authority
- ✅ Better search rankings
- ✅ No duplicate content warnings

### Long-term (Month 2-3)

- ✅ Increased organic traffic (5-15% expected)
- ✅ Better indexing coverage
- ✅ Improved search visibility
- ✅ Higher domain authority

---

## Maintenance & Prevention

### Best Practices Going Forward

1. **Always use environment variables** for domain references
2. **Never hardcode** production URLs in code
3. **Test canonical tags** before deploying
4. **Monitor Search Console** regularly
5. **Document** canonical URL strategy
6. **Use consistent** domain format everywhere

### Code Review Checklist

- [ ] No hardcoded production URLs
- [ ] Environment variables used for domains
- [ ] Canonical tags specified on new pages
- [ ] Metadata includes proper alternates
- [ ] Social sharing uses correct domain
- [ ] Redirects tested for loops

### Monthly SEO Audit

- [ ] Check canonical tags on random pages
- [ ] Verify www redirect still works
- [ ] Review Search Console for issues
- [ ] Validate sitemap is current
- [ ] Check for new duplicate content
- [ ] Monitor indexing status

---

## Additional Resources

### Documentation

- [Next.js Metadata API](https://nextjs.org/docs/app/api-reference/functions/generate-metadata)
- [Google Search Central - Canonical URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Next.js Redirects](https://nextjs.org/docs/app/api-reference/next-config-js/redirects)
- [Next.js Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware)

### Tools

- [Google Search Console](https://search.google.com/search-console)
- [Screaming Frog SEO Spider](https://www.screamingfrog.co.uk/seo-spider/) - For crawling and checking canonicals
- [Ahrefs Site Audit](https://ahrefs.com/site-audit) - Comprehensive SEO analysis
- [Google Rich Results Test](https://search.google.com/test/rich-results) - Validate metadata

---

## Summary

### The Problem
All www versions of pages are non-indexable because canonical tags point to an incorrect Railway deployment URL instead of the actual production domain.

### Root Cause
Hardcoded `metadataBase` in `src/app/layout.tsx` pointing to `https://fordoc-production.up.railway.app`.

### The Fix
1. Update metadataBase to use environment variable with correct domain
2. Add www to non-www redirect
3. Add missing canonical tags to page types
4. Align robots.txt and sitemap.xml

### Impact
- **Current:** 100% of pages affected
- **After Fix:** All pages properly canonicalized
- **Expected Improvement:** 5-15% traffic increase within 2-3 months

### Urgency
🔴 **CRITICAL** - Should be fixed immediately to prevent continued SEO damage.

---

**End of Analysis Report**
