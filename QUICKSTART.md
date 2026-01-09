# 🚀 Quick Start Guide

## How to View Your Portfolio

### Method 1: Direct Open (Easiest)
1. Navigate to: `c:\Users\Gowtham A\OneDrive\Desktop\gautham`
2. Double-click `index.html`
3. Your default browser will open the portfolio

### Method 2: Using a Local Server (Recommended for Development)

#### Option A: Python (if installed)
```bash
cd "c:\Users\Gowtham A\OneDrive\Desktop\gautham"
python -m http.server 8000
```
Then open: http://localhost:8000

#### Option B: Node.js http-server
```bash
cd "c:\Users\Gowtham A\OneDrive\Desktop\gautham"
npx http-server
```
Then open: http://localhost:8080

#### Option C: VS Code Live Server
1. Open the folder in VS Code
2. Right-click `index.html`
3. Select "Open with Live Server"

## 📱 Testing Responsive Design

### Desktop View
- Open the portfolio in your browser
- Resize the window to see the layout adapt

### Mobile View (Browser DevTools)
1. Open the portfolio
2. Press `F12` or `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac)
3. Click the device toggle icon (📱) or press `Ctrl+Shift+M`
4. Select different devices from the dropdown

### Test the Hamburger Menu
1. Resize browser to mobile width (< 768px)
2. Click the hamburger icon (☰)
3. Menu should slide in from the right
4. Click a link to navigate and close menu

## ✅ Features to Test

- [ ] **Navigation**: Click nav links to scroll to sections
- [ ] **Hamburger Menu**: Toggle mobile menu on small screens
- [ ] **Hover Effects**: Hover over buttons, cards, and links
- [ ] **Scroll Animations**: Scroll down to see cards fade in
- [ ] **Contact Form**: Fill out and submit the form
- [ ] **Responsive Layout**: Resize browser to see layout changes
- [ ] **Smooth Scrolling**: Click nav links for smooth scroll

## 🎨 Customization Checklist

### 1. Update Personal Information
- [ ] Change "Your Name" in footer
- [ ] Update email in social links
- [ ] Modify hero title and description
- [ ] Add your real social media links

### 2. Replace Images
- [ ] Replace `profile-image.jpg` with your photo
- [ ] Update project images (project1.jpg - project6.jpg)
- [ ] Ensure images are optimized for web

### 3. Customize Content
- [ ] Update skills in About section
- [ ] Add your real projects
- [ ] Modify project descriptions
- [ ] Update technology tags
- [ ] Change color scheme (optional)

### 4. Enhance Features (Optional)
- [ ] Add real form backend
- [ ] Implement dark/light mode toggle
- [ ] Add more projects
- [ ] Create a blog section
- [ ] Add testimonials

## 🎯 Key Files Explained

| File | Purpose |
|------|---------|
| `index.html` | Main HTML structure with all content |
| `styles.css` | Complete styling and responsive design |
| `script.js` | Interactive features and animations |
| `README.md` | Full project documentation |
| `generate-images.html` | Utility to create placeholder images |
| `profile-image.jpg` | Your profile photo |
| `project1-6.jpg` | Project screenshots |

## 🐛 Troubleshooting

### Images Not Showing?
- Check that all image files are in the same folder as index.html
- Verify file names match exactly (case-sensitive)
- Try opening in a different browser

### Menu Not Working?
- Open browser console (F12) and check for errors
- Ensure script.js is in the same folder
- Clear browser cache and reload

### Styles Not Applied?
- Verify styles.css is in the same folder
- Check browser console for 404 errors
- Try hard refresh (Ctrl+F5)

### Mobile Menu Not Appearing?
- Resize browser to less than 768px width
- Check that hamburger icon is visible
- Ensure JavaScript is enabled

## 📊 Browser Compatibility

✅ **Fully Supported:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎓 Learning Resources

Want to learn more? Check out:
- [MDN Web Docs](https://developer.mozilla.org/) - HTML, CSS, JS reference
- [CSS-Tricks](https://css-tricks.com/) - CSS tutorials and guides
- [JavaScript.info](https://javascript.info/) - Modern JavaScript tutorial
- [Web.dev](https://web.dev/) - Best practices and performance

## 💡 Next Steps

1. **Personalize**: Replace all placeholder content with your information
2. **Test**: Check all features on different devices
3. **Optimize**: Compress images, minify CSS/JS for production
4. **Deploy**: Host on GitHub Pages, Netlify, or Vercel
5. **Share**: Add the link to your resume and social media

## 🌐 Deployment Options

### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files
3. Enable GitHub Pages in settings
4. Your site will be at: `username.github.io/repo-name`

### Netlify (Free)
1. Create account at netlify.com
2. Drag and drop your folder
3. Get instant deployment with custom domain

### Vercel (Free)
1. Create account at vercel.com
2. Import your project
3. Deploy with one click

---

**Need Help?** Check the main README.md for detailed documentation!

**Ready to Launch?** Just open index.html and start customizing! 🎉
