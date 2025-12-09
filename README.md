# 1MDM Seller Page Replica

This is a responsive replica of the 1mdm.com seller page (https://1mdm.com/about/seller.php).

## Features

- Fully responsive design
- Bootstrap 5 integration
- Animated counter statistics
- Interactive tabs
- Carousel slider for success stories
- Mobile-friendly navigation
- Floating action buttons

## Technologies Used

- HTML5
- CSS3
- Bootstrap 5.2.0
- jQuery
- Bootstrap Icons
- Google Fonts (Poppins)

## File Structure

```
.
├── index.html          # Main HTML file
├── css/
│   └── style.css      # Custom styles
├── assets/            # Image assets (if needed)
└── README.md         # This file
```

## Local Development

1. Clone or download this repository
2. Open `index.html` in a web browser
3. For best results, use a local server:
   - Python: `python -m http.server 8000`
   - Node.js: `npx serve`
   - VS Code: Use Live Server extension

## Deployment

### Option 1: Netlify (Easiest - Drag & Drop)

1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the entire project folder (or zip it first)
3. Your site will be live instantly with a URL like `https://random-name-123.netlify.app`

### Option 2: Netlify CLI

```bash
# Install Netlify CLI (if not installed)
npm install -g netlify-cli

# Login to Netlify
netlify login

# Deploy
netlify deploy --prod
```

### Option 3: Vercel

```bash
# Install Vercel CLI (if not installed)
npm install -g vercel

# Deploy
vercel --prod
```

### Option 4: GitHub Pages

1. Create a GitHub repository
2. Push your code to GitHub
3. Go to Settings > Pages
4. Select main branch and / (root) folder
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 5: Any Static Hosting Service

Upload all files to any static hosting service like:
- Firebase Hosting
- AWS S3 + CloudFront
- Azure Static Web Apps
- Cloudflare Pages

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Notes

- Images are loaded from the original 1mdm.com domain with fallback placeholders
- All external links point to the original website
- The page is fully responsive and tested on various screen sizes

