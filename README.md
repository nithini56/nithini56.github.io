# Personal Portfolio Website 🚀

A modern, responsive personal portfolio website built with HTML, CSS, and JavaScript.

## Features ✨

- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI** - Clean and professional design with smooth animations
- **Interactive Navigation** - Mobile-friendly hamburger menu with smooth scrolling
- **Sections Include:**
  - Hero section with social links
  - About Me section
  - Skills showcase with icon cards
  - Featured Projects gallery
  - Contact form
  - Footer with social links
- **Smooth Animations** - Scroll animations and hover effects
- **Scroll-to-top Button** - Easy navigation back to the top

## Getting Started 🏁

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A text editor (VS Code, Sublime Text, etc.) for customization

### Installation

1. All files are already in your `d:\P` directory
2. Simply open `index.html` in your web browser

### File Structure

```
d:\P\
│
├── index.html      # Main HTML structure
├── styles.css      # All styling and animations
└── script.js       # Interactive functionality
```

## Customization Guide 🎨

### 1. Personal Information

Open `index.html` and replace the following:

- **Line 14, 21**: Replace "Your Name" with your actual name
- **Line 51**: Update the tagline (e.g., "Full Stack Developer | Designer | Problem Solver")
- **Line 52**: Update your description
- **Lines 56-59**: Update social media links
- **Line 60**: Update email address

### 2. About Section (Lines 67-78)

Replace the placeholder text with your actual bio and experience.

### 3. Skills Section (Lines 84-121)

Customize the skill cards with your actual skills and technologies.

### 4. Projects Section (Lines 127-218)

Replace the example projects with your real projects:
- Update project titles
- Change descriptions
- Modify technology tags
- Add your GitHub and live demo links

### 5. Contact Information (Lines 230-240)

Update your contact details:
- Email address
- Phone number
- Location

### 6. Social Links

Update social media URLs in:
- Hero section (lines 56-59)
- Footer (lines 269-271)

### 7. Color Scheme

To change colors, edit the CSS variables in `styles.css` (lines 10-19):

```css
:root {
    --primary-color: #667eea;     /* Main brand color */
    --secondary-color: #764ba2;   /* Secondary brand color */
    --accent-color: #f093fb;      /* Accent color */
    /* ... other colors */
}
```

### 8. Profile Image

To add a real profile photo:
1. Add your image file to the directory (e.g., `profile.jpg`)
2. In `index.html`, replace the placeholder (lines 79-81) with:
```html
<div class="about-image">
    <img src="profile.jpg" alt="Your Name" style="width: 300px; height: 300px; border-radius: 50%; object-fit: cover; box-shadow: var(--shadow);">
</div>
```

### 9. Project Images

To add project screenshots:
1. Add your project images to the directory
2. Replace the icon placeholders in project cards with:
```html
<div class="project-image" style="background-image: url('project1.jpg'); background-size: cover; background-position: center;">
</div>
```

## Usage 💻

### Viewing Locally

Simply double-click `index.html` or right-click and select "Open with" your preferred browser.

### Hosting Your Portfolio

You can host your portfolio for free on:

1. **GitHub Pages**
   - Create a repository named `username.github.io`
   - Upload all files
   - Access at `https://username.github.io`

2. **Netlify**
   - Drag and drop your folder to netlify.com
   - Get instant deployment

3. **Vercel**
   - Import your project
   - Auto-deploy with every update

## Browser Support 🌐

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Tips for Best Results 🎯

1. **High-Quality Images**: Use professional photos and project screenshots
2. **Real Projects**: Showcase your best work with working links
3. **Keep It Updated**: Regularly add new projects and skills
4. **Test Responsiveness**: Check on different devices
5. **Optimize Performance**: Compress images before adding them
6. **SEO**: Update meta tags in the `<head>` section for better search engine visibility

## Adding Meta Tags for SEO

Add these tags in the `<head>` section of `index.html`:

```html
<meta name="description" content="Your Name - Full Stack Developer Portfolio">
<meta name="keywords" content="web developer, portfolio, your name, skills">
<meta name="author" content="Your Name">
<meta property="og:title" content="Your Name - Portfolio">
<meta property="og:description" content="Check out my portfolio and projects">
<meta property="og:image" content="preview-image.jpg">
```

## Contact Form Integration

The contact form currently shows an alert. To make it functional:

1. **Using FormSubmit.co** (Easy):
   ```html
   <form action="https://formsubmit.co/your@email.com" method="POST">
   ```

2. **Using EmailJS** (Free):
   - Sign up at emailjs.com
   - Follow their integration guide

3. **Backend Integration**:
   - Set up a backend server (Node.js, PHP, etc.)
   - Update the form submission handler in `script.js`

## License 📄

Feel free to use this template for your personal portfolio. No attribution required.

## Support 💬

If you have questions or need help customizing your portfolio, feel free to reach out!

---

**Good luck with your portfolio! 🌟**
