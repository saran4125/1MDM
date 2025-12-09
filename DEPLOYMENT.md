# Deployment Guide

## Quick Deployment Options

### Method 1: Netlify Drag & Drop (Recommended - Easiest)

1. **Prepare your files:**
   - Make sure you have these files in your project folder:
     - `index.html`
     - `css/style.css`
     - `README.md` (optional)

2. **Deploy:**
   - Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
   - Drag and drop your entire project folder
   - Wait for deployment (usually takes 10-30 seconds)
   - Your site will be live with a URL like `https://random-name-123.netlify.app`

3. **Custom Domain (Optional):**
   - After deployment, go to Site settings > Domain management
   - Add your custom domain

### Method 2: Vercel

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Deploy:**
   ```bash
   vercel
   ```
   - Follow the prompts
   - Your site will be live instantly

### Method 3: GitHub Pages

1. **Create a GitHub repository:**
   ```bash
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/repo-name.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Settings > Pages
   - Source: Deploy from a branch
   - Branch: main, folder: / (root)
   - Save

3. **Your site will be live at:**
   `https://yourusername.github.io/repo-name/`

### Method 4: Manual Upload to Any Hosting Service

1. **Zip your project:**
   - Select all files (index.html, css folder, etc.)
   - Create a zip file

2. **Upload to your hosting service:**
   - Log in to your hosting provider
   - Upload the zip file
   - Extract it to the public_html or www folder
   - Your site should be live

## Testing Locally

Before deploying, test locally:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## Post-Deployment Checklist

- [ ] Test all links
- [ ] Check responsive design on mobile devices
- [ ] Verify images load correctly
- [ ] Test carousel functionality
- [ ] Check counter animations
- [ ] Verify tabs work correctly
- [ ] Test navigation menu on mobile

## Troubleshooting

### Images not loading?
- Check browser console for CORS errors
- Images are loaded from 1mdm.com domain - if blocked, they'll show placeholder SVGs

### Styles not applying?
- Check that `css/style.css` is in the correct location
- Verify the path in `index.html` is correct: `css/style.css`

### Bootstrap not working?
- Check internet connection (Bootstrap loads from CDN)
- Verify CDN links in `index.html` are correct

## Support

For issues or questions, refer to:
- [Netlify Documentation](https://docs.netlify.com/)
- [Vercel Documentation](https://vercel.com/docs)
- [GitHub Pages Documentation](https://docs.github.com/pages)

