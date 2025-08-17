# Deployment Guide - Digital Origin Stor

This guide will help you deploy your Digital Origin Stor e-commerce website to various hosting platforms.

## 🚀 Quick Deployment Options

### Option 1: Netlify (Recommended for beginners)

1. **Build the project locally:**
   ```bash
   pnpm run build
   ```

2. **Deploy to Netlify:**
   - Go to [netlify.com](https://netlify.com)
   - Drag and drop the `dist` folder to Netlify
   - Your site will be live instantly with a custom URL
   - Optional: Connect your custom domain

3. **Custom Domain Setup:**
   - In Netlify dashboard, go to Domain settings
   - Add your custom domain (e.g., digitaloriginstor.com)
   - Configure DNS settings as instructed

### Option 2: Vercel (Great for React apps)

1. **Install Vercel CLI:**
   ```bash
   npm i -g vercel
   ```

2. **Deploy:**
   ```bash
   cd digital-origin-stor
   vercel
   ```

3. **Follow the prompts:**
   - Connect to your Git repository
   - Configure build settings (auto-detected)
   - Deploy instantly

### Option 3: GitHub Pages (Free hosting)

1. **Install gh-pages:**
   ```bash
   pnpm add -D gh-pages
   ```

2. **Add to package.json:**
   ```json
   {
     "scripts": {
       "deploy": "gh-pages -d dist"
     },
     "homepage": "https://yourusername.github.io/digital-origin-stor"
   }
   ```

3. **Deploy:**
   ```bash
   pnpm run build
   pnpm run deploy
   ```

### Option 4: Traditional Web Hosting

1. **Build the project:**
   ```bash
   pnpm run build
   ```

2. **Upload files:**
   - Upload all contents of the `dist` folder to your web server
   - Ensure the files are in the public_html or www directory
   - Configure your domain to point to the uploaded files

## 🔧 Configuration for Production

### Environment Variables

Create a `.env.production` file for production settings:

```env
# API Configuration
VITE_API_URL=https://your-api-domain.com
VITE_SITE_URL=https://digitaloriginstor.com

# Payment Integration
VITE_STRIPE_PUBLIC_KEY=pk_live_your_stripe_key
VITE_PAYPAL_CLIENT_ID=your_paypal_client_id

# Analytics (Optional)
VITE_GA_TRACKING_ID=GA-XXXXXXX-X
```

### SEO Configuration

Update the following files for your domain:

1. **Update sitemap.xml** (create in public folder):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://digitaloriginstor.com/</loc>
    <changefreq>daily</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://digitaloriginstor.com/products</loc>
    <changefreq>daily</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://digitaloriginstor.com/about</loc>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
  <url>
    <loc>https://digitaloriginstor.com/contact</loc>
    <changefreq>monthly</changefreq>
    <priority>0.7</priority>
  </url>
</urlset>
```

2. **Update robots.txt** (create in public folder):
```txt
User-agent: *
Allow: /

Sitemap: https://digitaloriginstor.com/sitemap.xml
```

## 🌐 Domain Configuration

### DNS Settings

For your custom domain, configure these DNS records:

```
Type: A
Name: @
Value: [Your hosting provider's IP]

Type: CNAME
Name: www
Value: digitaloriginstor.com
```

### SSL Certificate

Most modern hosting providers (Netlify, Vercel, etc.) provide free SSL certificates automatically. For traditional hosting:

1. Obtain SSL certificate from your hosting provider or Let's Encrypt
2. Install the certificate
3. Configure redirects from HTTP to HTTPS

## 📊 Performance Optimization

### Before Deployment

1. **Optimize Images:**
   ```bash
   # Install image optimization tools
   pnpm add -D imagemin imagemin-webp
   ```

2. **Enable Compression:**
   - Most hosting providers enable gzip automatically
   - Verify compression is working after deployment

3. **CDN Setup (Optional):**
   - Use Cloudflare for additional performance
   - Configure caching rules for static assets

### After Deployment

1. **Test Performance:**
   - Use Google PageSpeed Insights
   - Test on GTmetrix
   - Verify mobile performance

2. **Monitor:**
   - Set up Google Analytics
   - Monitor Core Web Vitals
   - Track user behavior

## 🔒 Security Considerations

### Headers Configuration

Add these security headers (varies by hosting provider):

```
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline' fonts.googleapis.com; font-src 'self' fonts.gstatic.com;
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

### HTTPS Enforcement

Ensure all traffic is redirected to HTTPS:

```javascript
// Add to vite.config.js for development
export default {
  server: {
    https: true // For local HTTPS testing
  }
}
```

## 🛠️ Post-Deployment Checklist

- [ ] Test all pages load correctly
- [ ] Verify responsive design on mobile devices
- [ ] Test cart functionality
- [ ] Test checkout process (without real payments)
- [ ] Verify contact form submission
- [ ] Check search functionality
- [ ] Test navigation and all links
- [ ] Verify SEO meta tags are present
- [ ] Test site speed and performance
- [ ] Set up Google Search Console
- [ ] Submit sitemap to search engines
- [ ] Test on different browsers
- [ ] Verify SSL certificate is working

## 🔄 Continuous Deployment

### GitHub Actions (Optional)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '18'
        
    - name: Install dependencies
      run: pnpm install
      
    - name: Build
      run: pnpm run build
      
    - name: Deploy to Netlify
      uses: nwtgck/actions-netlify@v1.2
      with:
        publish-dir: './dist'
        production-branch: main
      env:
        NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
        NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

## 📞 Support

If you encounter any issues during deployment:

1. Check the build logs for errors
2. Verify all dependencies are installed
3. Ensure environment variables are set correctly
4. Test locally before deploying
5. Contact your hosting provider's support if needed

## 🎯 Go Live Checklist

Before announcing your store:

- [ ] Add real product content
- [ ] Set up payment processing (Stripe/PayPal)
- [ ] Configure email notifications
- [ ] Set up customer support system
- [ ] Create social media accounts
- [ ] Prepare marketing materials
- [ ] Test the complete purchase flow
- [ ] Set up analytics and tracking
- [ ] Create backup procedures
- [ ] Document admin procedures

---

Your Digital Origin Stor is now ready to serve customers worldwide! 🚀

