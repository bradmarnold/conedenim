# Cone Denim Sponsorship Portfolio

A responsive, accessible, single-page portfolio website showcasing Cone Denim's sponsorship opportunities, innovation, sustainability efforts, and heritage.

## 🚀 Quick Start

This is a static site that works directly in any web browser. No build process required.

1. Clone this repository
2. Open `index.html` in your browser
3. Or deploy to GitHub Pages (see below)

## 📁 File Structure

```
/
├── index.html           # Main HTML file
├── styles.css          # All styling (responsive, mobile-first)
├── README.md           # This file
└── assets/             # All images and downloadable files
    ├── pants1.jpg
    ├── pants2.jpg
    ├── pants3.jpg
    ├── jacket.jpg
    ├── in_progress.jpg
    ├── laser.mp4       # Video file
    ├── laser_frame.jpg # Video fallback screenshot
    └── design.zip      # Downloadable design file
```

## 🎨 Customizing Content

### Replacing Images

1. Replace the placeholder images in the `assets/` folder with your own
2. Keep the same filenames OR update the `src` attributes in `index.html`
3. Recommended image specifications:
   - Aspect ratio: 4:3 (800x600px recommended)
   - Format: JPG or PNG
   - File size: < 500KB for optimal loading

### Updating Text Content

Edit `index.html` and find the five card sections:

1. **Project Overview** - Lines containing "Project Overview" heading
2. **Innovation** - Lines containing "Innovation" heading
3. **Sustainability** - Lines containing "Sustainability" heading
4. **Heritage** - Lines containing "Heritage" heading
5. **Sponsorship Close** - Lines containing "Sponsorship Close" heading

Each card has a `<p>` tag containing the text. Replace the placeholder content with your own.

### Changing the Video

Replace `assets/laser.mp4` with your video file:
- Supported formats: MP4 (H.264 codec recommended)
- Max recommended size: 10MB
- Fallback: Update `assets/laser_frame.jpg` with a screenshot from your video

### Updating the Download File

Replace `assets/design.zip` with your design file package:
- Can be any file type (ZIP, PDF, etc.)
- Update the filename in `index.html` if you change it
- Update the button text if needed

## 🎯 Features

### Responsive Design
- Mobile-first approach
- Cards stack vertically on mobile (< 768px)
- Two-column layout on tablet and desktop (≥ 768px)
- Image on left (40%), text on right (60%) on larger screens

### Accessibility
- Semantic HTML5 elements
- Descriptive alt text on all images
- ARIA labels where appropriate
- Keyboard navigation support
- Focus states for all interactive elements
- Sufficient color contrast (WCAG AA compliant)

### Performance
- Lazy loading for below-fold images
- Width/height attributes to reduce layout shift
- Optimized image sizes
- No external dependencies or CDNs
- Static, fast-loading HTML/CSS

## 🌐 Publishing to GitHub Pages

1. Go to your repository on GitHub
2. Click Settings → Pages
3. Under "Source", select your main branch
4. Click Save
5. Your site will be available at: `https://[username].github.io/[repository-name]/`

## 🛠️ Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 License

All rights reserved © 2024 Cone Denim

## 💡 Tips

- Test responsiveness using browser dev tools (F12)
- Check accessibility with Lighthouse in Chrome DevTools
- Optimize images before uploading (use tools like TinyPNG)
- Keep design.zip file size reasonable (< 10MB)
- For video issues, ensure MP4 uses H.264 codec