# Quick Start Guide

## 🚀 Deploy in 2 Minutes

### Easiest Method: Netlify Drag & Drop

1. **Go to:** [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. **Drag** your entire project folder onto the page
3. **Wait** 10-30 seconds
4. **Done!** Your site is live with a URL like `https://random-name-123.netlify.app`

### What You Need

Just these files:
- ✅ `index.html` (main page)
- ✅ `css/style.css` (styles)
- ✅ `netlify.toml` (optional, for Netlify)

### Test Locally First

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: Node.js
npx serve .

# Then open: http://localhost:8000
```

## 📁 Project Structure

```
.
├── index.html          # Main HTML file
├── css/
│   └── style.css      # All styles
├── assets/            # (empty, images load from CDN)
├── README.md          # Project documentation
├── DEPLOYMENT.md      # Detailed deployment guide
├── netlify.toml       # Netlify configuration
└── package.json       # Node.js package info
```

## ✨ Features

- ✅ Fully responsive design
- ✅ Bootstrap 5 integration
- ✅ Animated counters
- ✅ Interactive tabs
- ✅ Carousel slider
- ✅ Mobile-friendly navigation
- ✅ Floating action buttons

## 🔗 Alternative Deployment

See `DEPLOYMENT.md` for:
- Vercel deployment
- GitHub Pages
- Other hosting services

## 📱 Test Responsiveness

After deployment, test on:
- Desktop (1920x1080)
- Tablet (768x1024)
- Mobile (375x667)

## ⚡ Quick Fixes

**Images not loading?**
- They load from 1mdm.com - if blocked, placeholders will show

**Styles not working?**
- Check `css/style.css` path is correct
- Clear browser cache

**Bootstrap broken?**
- Check internet connection (loads from CDN)

---

**Ready to deploy?** Just drag and drop to Netlify! 🎉

