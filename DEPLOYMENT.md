# 🚀 Deployment Guide

This guide will help you deploy your Classic Cushion furniture store to production.

## 📋 Pre-Deployment Checklist

### ✅ **Code Quality**
- [ ] All TypeScript errors resolved
- [ ] ESLint passes without warnings
- [ ] Tests are passing
- [ ] Build completes successfully

### ✅ **Configuration**
- [ ] Environment variables set
- [ ] API endpoints configured
- [ ] Database connections tested
- [ ] SSL certificates ready

### ✅ **Performance**
- [ ] Bundle size optimized
- [ ] Images compressed
- [ ] Caching strategy implemented
- [ ] CDN configured (if applicable)

## 🌐 Deployment Options

### 1. **Vercel** (Recommended for React Apps)

**Pros:**
- Automatic deployments from Git
- Built-in CI/CD
- Global CDN
- SSL certificates
- Custom domains
- Serverless functions

**Steps:**
```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy from project root
vercel --prod

# Follow the prompts:
# - Link to your GitHub account
# - Select the repository
# - Configure build settings
# - Add environment variables
```

**Vercel Configuration:**
```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "installCommand": "npm install",
  "framework": "vite"
}
```

### 2. **Netlify**

**Pros:**
- Git-based deployments
- Form-based configuration
- Free SSL certificates
- CDN and edge caching
- Split testing

**Steps:**
```bash
# Install Netlify CLI
npm i -g netlify-cli

# Login to Netlify
netlify login

# Build and deploy
npm run build
netlify deploy --prod --dir=dist
```

**Netlify Configuration:**
```toml
[build]
  publish = "dist"
  command = "npm run build"

[build.environment]
  NODE_VERSION = "18"
```

### 3. **GitHub Pages**

**Pros:**
- Free hosting
- Direct GitHub integration
- Automatic deployments
- Jekyll/HTML support

**Steps:**
```bash
# Update vite.config.ts for GitHub Pages
# Add base path if deploying to subdirectory

# Build for production
npm run build

# Deploy dist folder to gh-pages branch
git add dist/
git commit -m "Add production build"
git subtree push --prefix dist origin gh-pages
```

**GitHub Actions Workflow:**
```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages
on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - uses: peaceiris/actions-action-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

### 4. **AWS Amplify**

**Pros:**
- AWS infrastructure
- CI/CD pipeline
- Authentication integration
- Global CDN
- Lambda@Edge support

**Steps:**
```bash
# Install Amplify CLI
npm i -g @aws-amplify/cli

# Initialize Amplify
amplify init

# Add hosting
amplify add hosting

# Deploy
amplify publish
```

### 5. **DigitalOcean App Platform**

**Pros:**
- GitHub integration
- Built-in CI/CD
- Managed databases
- Scalable infrastructure

**Steps:**
```bash
# Install doctl
npm i -g doctl

# Authenticate
doctl auth init

# Create app
doctl apps create --spec spec

# Deploy
doctl apps deploy --app your-app-name
```

## 🔧 Environment Configuration

### Production Environment Variables
Create these in your deployment platform:

```env
# API Configuration
VITE_API_URL=https://api.yourdomain.com
VITE_API_TIMEOUT=10000

# Payment Gateway
VITE_STRIPE_PUBLIC_KEY=pk_live_your_stripe_key
VITE_RAZORPAY_KEY_ID=your_razorpay_key

# Email Service
VITE_EMAIL_SERVICE_KEY=your_email_service_key
VITE_FROM_EMAIL=noreply@yourdomain.com

# Analytics
VITE_GOOGLE_ANALYTICS_ID=GA_MEASUREMENT_ID
VITE_HOTJAR_ID=your_hotjar_id

# Storage
VITE_AWS_S3_BUCKET=your-s3-bucket
VITE_AWS_REGION=us-east-1
```

### Development vs Production
```javascript
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  base: process.env.NODE_ENV === 'production' ? '/your-subdirectory/' : '/',
  build: {
    sourcemap: process.env.NODE_ENV !== 'production',
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          admin: ['./src/pages/Admin.tsx'],
        }
      }
    }
  }
});
```

## 🔒 Security Considerations

### HTTPS/SSL
- All platforms provide free SSL certificates
- Redirect HTTP to HTTPS
- Use HSTS headers

### Environment Security
- Never commit `.env` files
- Use platform-specific secret management
- Rotate API keys regularly

### Content Security
- Implement CSP headers
- Sanitize user inputs
- Rate limiting for APIs

## 📊 Performance Optimization

### Build Optimization
```javascript
// vite.config.ts
export default defineConfig({
  build: {
    minify: 'terser',
    sourcemap: false,
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('node_modules')) {
            return 'vendor';
          }
          if (id.includes('admin')) {
            return 'admin';
          }
        }
      }
    }
  }
});
```

### Caching Strategy
```javascript
// Service Worker for offline support
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open('v1').then((cache) => {
      return cache.addAll([
        '/',
        '/products',
        '/admin'
      ]);
    })
  );
});
```

## 🔍 Monitoring & Analytics

### Performance Monitoring
```javascript
// Add to your main component
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric) {
  // Send to your analytics service
  gtag('event', metric.name, {
    value: metric.value,
    event_category: 'Web Vitals'
  });
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```

### Error Tracking
```javascript
// Error boundary component
class ErrorBoundary extends React.Component {
  componentDidCatch(error, errorInfo) {
    // Log to your error tracking service
    console.error('Error caught by boundary:', error, errorInfo);
    
    // Send to monitoring service
    window.gtag?.('event', 'exception', {
      description: error.toString(),
      fatal: false
    });
  }
}
```

## 🚀 Post-Deployment

### Verification Checklist
- [ ] Site loads correctly
- [ ] All pages accessible
- [ ] Forms are functional
- [ ] Mobile responsive
- [ ] Console is clean
- [ ] Analytics tracking works
- [ ] SSL certificate valid

### Performance Testing
```bash
# Lighthouse CLI
npm install -g lighthouse
lighthouse https://yourdomain.com --output=json --output-path=./lighthouse-results

# WebPageTest
npm install -g webpagetest
webpagetest test https://yourdomain.com -k desktop -l Chrome
```

## 🔄 CI/CD Pipeline Examples

### GitHub Actions
```yaml
# .github/workflows/ci-cd.yml
name: CI/CD Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run lint
      - run: npm run test

  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-artifact@v3
        with:
          name: dist
          path: dist/

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Deploy to Production
        run: |
          # Your deployment script here
          curl -X POST -H "Authorization: token ${{ secrets.DEPLOY_TOKEN }}" \
               https://api.vercel.com/v1/deployments
```

## 📞 Support & Troubleshooting

### Common Issues
1. **Build Failures**
   - Check Node.js version compatibility
   - Clear node_modules and reinstall
   - Verify environment variables

2. **Deployment Failures**
   - Check build logs in platform dashboard
   - Verify environment variables
   - Check platform-specific requirements

3. **Performance Issues**
   - Run Lighthouse audit
   - Check bundle size analyzer
   - Optimize images and assets

### Getting Help
- 📧 Check [GitHub Issues](https://github.com/yourusername/ar-furnish-you/issues)
- 📖 Review [Documentation](https://github.com/yourusername/ar-furnish-you/wiki)
- 💬 Join [Discussions](https://github.com/yourusername/ar-furnish-you/discussions)

---

**Ready to launch your furniture store! 🛋️**
