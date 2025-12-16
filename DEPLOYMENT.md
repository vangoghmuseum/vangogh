# Deployment Guide for GitHub Pages

## 📋 Pre-deployment Checklist

### Files to Keep
- ✅ `index.html` - Main HTML file
- ✅ `script.js` - JavaScript logic
- ✅ `styles.css` - CSS styles
- ✅ `images/` - All image assets
- ✅ `location.json` - Location data
- ✅ `period.json` - Period data
- ✅ `van_gogh_artwork_en.json` - English artwork data
- ✅ `van_gogh_artwork_kr.json` - Korean artwork data
- ✅ `Art_gallery_music_playlist.mp3` - Background music

### Files to Remove (Optional - already in .gitignore)
- ❌ `*.backup` - Backup files
- ❌ `*.broken` - Broken files
- ❌ `*.xlsx`, `*.xls` - Excel source files (not needed for deployment)
- ❌ `*_synced.json` - Synced files (if not needed)

## 🚀 Deployment Steps

### 1. Initialize Git Repository (if not already done)
```bash
cd van-gogh-museum
git init
git add .
git commit -m "Initial commit: Van Gogh Gram Digital Museum"
```

### 2. Create GitHub Repository
1. Go to GitHub and create a new repository named `vangogh`
2. Copy the repository URL

### 3. Push to GitHub
```bash
git remote add origin https://github.com/vangoghmuseum/vangogh.git
git branch -M main
git push -u origin main
```

### 4. Enable GitHub Pages
1. Go to repository Settings
2. Navigate to Pages section
3. Under "Source", select branch: `main`
4. Select folder: `/ (root)`
5. Click Save

### 5. Verify Deployment
- Your site will be available at: `https://vangoghmuseum.github.io/vangogh/`
- Wait a few minutes for GitHub Pages to build
- Check the Actions tab for build status

## 🔧 Configuration

### Update Repository Name
If your repository name is different, update these files:
- `index.html`: Update `og:url` and `twitter:image` URLs
- `README.md`: Update repository links

### Custom Domain (Optional)
1. Add `CNAME` file with your domain name
2. Configure DNS settings as per GitHub Pages instructions

## 📝 Notes

- GitHub Pages serves files from the root directory
- All paths in HTML/CSS/JS should be relative (e.g., `images/logo.png`)
- Open Graph images should use absolute URLs for proper sharing
- Large files (>100MB) may need Git LFS

## 🐛 Troubleshooting

### Images not loading
- Check file paths are relative (not absolute)
- Ensure all image files are committed to repository

### JSON files not loading
- Check browser console for CORS errors
- Verify JSON files are valid JSON

### GitHub Pages not updating
- Clear browser cache
- Check GitHub Actions for build errors
- Verify branch and folder settings in Pages settings

