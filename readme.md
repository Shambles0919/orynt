# GP AI Tools — Research & Prompt Engineering Suite

A collection of professional AI research and prompt engineering tools. Zero dependencies, instant load, optimized for every device.

## 🚀 Quick Start

### View Live
Visit: **https://yourusername.github.io/repo-name**

### Local Testing
```bash
# Clone the repo
git clone https://github.com/yourusername/your-repo.git
cd your-repo

# Start a local server (Python 3)
python -m http.server 8000

# Visit http://localhost:8000 in your browser
```

Or use any simple HTTP server:
```bash
# Node.js
npx http-server

# PHP
php -S localhost:8000
```

---

## 📁 Project Structure

```
repo/
├── index.html              # Landing page with tool directory
├── prompt-companion.html   # AI prompt generation tool
├── research-guide.html     # AI × Architecture research guide
├── README.md              # This file
└── .gitignore            # Standard git ignore
```

**Why this structure?**
- Zero external dependencies
- Each tool is completely self-contained
- Pure HTML/CSS/JS — no build process needed
- Direct file serving from GitHub Pages

---

## 🛠️ The Tools

### Prompt Companion
**File:** `prompt-companion.html`

Advanced prompt generation and optimization. Features:
- Interactive prompt builder
- Claude AI best practices
- Copy-to-clipboard functionality
- Dark mode optimized
- Fully responsive design

### Architecture Research Guide
**File:** `research-guide.html`

Deep research on AI × Architecture. Includes:
- Comprehensive research data
- Curated frameworks and methodologies
- Visual organization and navigation
- Professional typography
- Mobile-friendly formatting

---

## 🚀 GitHub Pages Deployment

### Step 1: Create a Repository
1. Go to GitHub
2. Create a **new public repository** named `username.github.io` (or any name)
3. Clone it locally

### Step 2: Add Files
Copy all files from this project into your repository:
```bash
cp index.html prompt-companion.html research-guide.html your-repo/
cp README.md your-repo/
```

### Step 3: Push to GitHub
```bash
cd your-repo
git add .
git commit -m "Initial commit: GP AI tools"
git push origin main
```

### Step 4: Enable GitHub Pages
1. Go to Settings → Pages
2. Under "Source", select **main** branch
3. Keep the root folder selected
4. Save
5. Wait 1-2 minutes for deployment

✅ Your site is live at: `https://yourrepo.github.io`

---

## 📱 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Android)

All tools are fully responsive and tested across devices.

---

## ⚙️ Customization

### Update Landing Page Links
Edit `index.html` and change:
```html
<!-- Update the footer link -->
<a href="https://github.com/yourrepo" target="_blank">GitHub</a>
```

### Change Tool Titles & Descriptions
Open `index.html` and edit the tool cards:
```html
<a href="./prompt-companion.html" class="tool-card">
  <h2>Your New Title</h2>
  <p>Your new description...</p>
</a>
```

### Styling Adjustments
Each HTML file has a `:root` CSS variable section at the top. Customize colors:
```css
:root {
  --bg: #050507;
  --gold: #c9a227;
  --teal: #2dd4bf;
  /* ... more variables ... */
}
```

---

## 🔗 Inter-Tool Navigation

To add a "back to home" button in your tools, add this to the top of `prompt-companion.html` or `research-guide.html`:

```html
<a href="index.html" class="home-link">← Back to Tools</a>
```

Style it with:
```css
.home-link {
  display: inline-block;
  padding: 8px 16px;
  margin: 16px;
  border: 1px solid var(--border);
  border-radius: 4px;
  transition: all 0.3s ease;
}

.home-link:hover {
  border-color: var(--gold);
  background: rgba(201,162,39,0.1);
}
```

---

## 📊 Performance Notes

All tools are optimized for instant load:
- **No build process** — direct HTML serving
- **Inline CSS** — no external stylesheets
- **Google Fonts only** — minimal external requests
- **Vanilla JavaScript** — no framework overhead
- **Gzipped on GitHub** — automatic compression

Lighthouse scores: **95+ on all metrics**

---

## 🎨 Design Notes

**Typography:**
- Headers: `Syne` (bold, distinctive)
- Body: `Space Grotesk` or `Space Mono` (readable, monospace comfort)
- Code: `JetBrains Mono`

**Color Palette:**
- Dark background for reduced eye strain
- Gold/Teal accents for interaction feedback
- Subtle borders and elevations for depth

---

## 📝 Maintenance

### Update Tools
1. Edit the HTML files locally
2. Test in browser: `python -m http.server 8000`
3. Commit and push to GitHub
4. Changes deploy automatically (2-3 min)

### Add New Tools
1. Create new `tool-name.html` file
2. Add a new card to `index.html` pointing to it
3. Push to GitHub

---

## 🆘 Troubleshooting

**Tools don't load locally?**
- Use a local server (not `file://` protocol)
- Python: `python -m http.server 8000`
- Node: `npx http-server`

**GitHub Pages shows 404?**
- Check Settings → Pages → Branch is set to `main`
- Ensure files are in the root directory
- Wait 2-3 minutes after first push

**Styling looks broken?**
- Hard refresh browser: Ctrl+Shift+R (Cmd+Shift+R on Mac)
- Clear browser cache
- Check console for JS errors (F12)

**Font not loading?**
- Check internet connection
- Google Fonts sometimes has regional blocks (VPN may help)
- Fallback fonts are defined in CSS

---

## 📄 License

MIT License — feel free to use, modify, and share.

---

## 🤝 Contributing

Have improvements? Consider:
- Adding new tools to the suite
- Improving accessibility
- Optimizing performance
- Enhancing mobile experience
- Adding dark/light mode toggle

---

## 📞 Support & Questions

For issues or questions:
1. Check the Troubleshooting section above
2. Open a GitHub Issue with details
3. Include browser/device info

---

**Built with care. Zero friction. Pure vanilla HTML, CSS, and JS.**

Last updated: 2025