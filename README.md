# Professional Portfolio Website

A modern, responsive static portfolio website built with semantic HTML5, vanilla CSS3, and minimal JavaScript. Perfect for showcasing projects, skills, and professional experience.

## Features

✨ **Modern Design**
- Clean, professional aesthetic with gradient accents
- Dark mode by default (light mode support via system preferences)
- Smooth animations and transitions
- Beautiful typography and spacing

📱 **Fully Responsive**
- Mobile-first approach
- Adapts perfectly from 320px to 4K displays
- Touch-friendly navigation
- Optimized for all devices

♿ **Accessible**
- WCAG 2.1 Level AA compliant
- Semantic HTML structure
- Proper heading hierarchy
- ARIA labels and focus management
- Keyboard navigation support

⚡ **High Performance**
- Zero dependencies
- Vanilla HTML/CSS/JS only
- Optimized file sizes
- Fast load times
- Lighthouse ready

🎨 **Customizable**
- CSS variables for easy theming
- Modular component structure
- Well-commented code
- Easy content updates

## File Structure

```
portfolio/
├── index.html          # Main portfolio page
├── styles.css          # All styling with responsive design
├── script.js           # Mobile menu functionality
├── README.md           # This file
└── .github/
    └── agents/
        └── portfolio-html-css.agent.md  # Custom development agent
```

## Sections

### 1. **Navigation Bar**
- Sticky navigation with smooth scroll links
- Mobile-responsive hamburger menu
- Logo with accent color

### 2. **Hero Section**
- Large title with gradient effect
- Subtitle and description
- Call-to-action buttons
- Full viewport height on desktop

### 3. **About Section**
- Personal bio and background
- Statistics cards (projects, experience, clients)
- Professional overview

### 4. **Projects Section**
- Grid layout (responsive columns)
- Project cards with:
  - Gradient image placeholders
  - Project title and description
  - Technology tags
  - Links to project and source code

### 5. **Skills Section**
- Four skill categories:
  - Frontend
  - Backend
  - Tools & Methods
  - Soft Skills
- Hover effects and visual hierarchy

### 6. **Contact Section**
- Four contact methods with links:
  - Email
  - LinkedIn
  - GitHub
  - Twitter/X
- Contact cards with icons
- Direct links to profiles

### 7. **Footer**
- Copyright information
- Build notes

## Customization Guide

### 📝 Update Personal Information

Edit `index.html` and replace placeholders:

```html
<!-- Hero Section -->
<h1 class="hero-title">Hi, I'm Your Name</h1>
<p class="hero-subtitle">Your Professional Title</p>

<!-- About Section -->
<p>Add your bio here...</p>

<!-- Statistics -->
<h3>25+</h3> <!-- Replace with your number -->
<p>Projects Completed</p> <!-- Update labels -->

<!-- Contact Section -->
<a href="mailto:your.email@example.com">hello@example.com</a>
```

### 🎨 Change Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --color-accent: #3b82f6;        /* Primary accent color */
    --color-accent-hover: #2563eb;  /* Hover state */
    --color-accent-light: #60a5fa;  /* Light accent */
    --color-text: #e2e8f0;          /* Text color */
    --color-primary: #0f172a;       /* Background color */
}
```

### 🔤 Change Fonts

Replace Google Font or system fonts in `:root`:

```css
--font-primary: 'Your Font', sans-serif;
--font-mono: 'Your Mono Font', monospace;
```

### 📐 Add Projects

Copy the project card structure in the projects grid:

```html
<article class="project-card">
    <div class="project-image" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);">
        <span class="project-icon">🎨</span>
    </div>
    <div class="project-content">
        <h3 class="project-title">Project Name</h3>
        <p class="project-description">Project description...</p>
        <div class="project-tags">
            <span class="tag">Technology</span>
        </div>
        <div class="project-links">
            <a href="#" class="link-btn">View Project</a>
            <a href="#" class="link-btn">Source Code</a>
        </div>
    </div>
</article>
```

### 💼 Update Skills

Edit the skills section:

```html
<div class="skill-category">
    <h3>Your Category</h3>
    <ul>
        <li>Skill 1</li>
        <li>Skill 2</li>
    </ul>
</div>
```

## Deployment

### Local Testing
1. Open `index.html` in a web browser
2. Test on mobile devices and various screen sizes
3. Check all links are working

### Deploy to GitHub Pages
1. Push to a GitHub repository
2. Go to Settings → Pages
3. Select `main` branch as source
4. Visit `https://yourusername.github.io/your-repo`

### Deploy to Netlify
1. Connect GitHub repository to Netlify
2. Build settings: Leave empty (static site)
3. Publish directory: `/`
4. Deploy

### Deploy to Vercel
1. Import project from GitHub
2. No build configuration needed
3. Click Deploy
4. Get instant subdomain or connect custom domain

## Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers
- ✅ IE 11+ (with graceful degradation)

## Performance Checklist

- [x] No external dependencies
- [x] Minimal CSS (~15KB)
- [x] Minimal JS (~1KB)
- [x] Optimized images
- [x] Fast initial load
- [x] Mobile-first responsive
- [x] Accessibility compliant

## Lighthouse Scores Target

- Performance: 90+
- Accessibility: 95+
- Best Practices: 90+
- SEO: 95+

## Accessibility Features

✓ Semantic HTML5 structure  
✓ ARIA labels and roles  
✓ Keyboard navigation  
✓ Focus visible states  
✓ Color contrast (WCAG AA)  
✓ Reduced motion support  
✓ Proper heading hierarchy  
✓ Alt text for images  

## Tips for Best Results

1. **Use real images** - Replace gradient placeholders in project cards with actual project screenshots
2. **Optimize images** - Use formats like WebP with JPG fallbacks
3. **Keep content concise** - Portfolio text should be scannable
4. **Update links** - Ensure all GitHub, LinkedIn, email links are correct
5. **Test thoroughly** - Check on real devices, not just browsers
6. **Monitor performance** - Use Lighthouse to maintain speed
7. **Keep it current** - Update projects and skills regularly

## License

Feel free to use this portfolio template for your own projects. No attribution required, but appreciated!

---

**Built with semantic HTML, vanilla CSS, and a touch of JavaScript magic.** 🚀
