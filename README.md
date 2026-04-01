# Sonali's Portfolio

Welcome to my professional portfolio website! This is a modern, responsive portfolio showcasing my skills, projects, and experience as a web developer.

## 📁 Project Structure

```
portfolio/
├── index.html           # Main HTML file
├── assets/
│   ├── css/
│   │   └── styles.css   # All styling for the portfolio
│   └── js/
│       └── script.js    # Interactive functionality
└── README.md            # This file
```

## 🚀 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Navigation**: Fixed navbar with smooth scrolling to sections
- **About Section**: Personal introduction and statistics
- **Skills Section**: Showcase of technical skills
- **Projects Section**: Featured portfolio projects
- **Contact Form**: Easy way for visitors to get in touch
- **Social Links**: Links to social media profiles
- **Mobile Menu**: Hamburger menu for mobile devices

## 📋 Sections

1. **Home**: Hero section with introduction
2. **About**: Personal overview and statistics
3. **Skills**: Technical skills display
4. **Projects**: Featured work samples
5. **Contact**: Contact information and form

## 🎨 Customization

### Update Your Information

Open `index.html` and replace:

- **Name**: Change "Sonali" in the navbar and hero section
- **Email**: Update `sonali@example.com` in the contact section
- **Phone**: Update phone number in contact section
- **Location**: Update location in contact section
- **Social Links**: Update social media URLs in the About section
- **Projects**: Edit project details in the Projects section
- **Skills**: Add or remove skill cards as needed

### Update Colors

Edit the CSS variables in `assets/css/styles.css`:

```css
:root {
    --primary-color: #6366f1;        /* Main accent color */
    --secondary-color: #ec4899;      /* Secondary color */
    --text-dark: #1f2937;            /* Dark text */
    --bg-light: #f9fafb;             /* Light background */
}
```

### Add Profile Picture

Replace the placeholder image:

```html
<img src="https://via.placeholder.com/150" alt="Sonali" class="profile-img">
```

With your own image:

```html
<img src="path/to/your/image.jpg" alt="Sonali" class="profile-img">
```

## 🌐 How to View

1. Simply open `index.html` in your web browser
2. Or use a local server:
   - **Python 3**: `python -m http.server 8000`
   - **Python 2**: `python -m SimpleHTTPServer 8000`
   - **Node.js**: Install `http-server` and run `http-server`

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 🔧 Technologies Used

- HTML5
- CSS3 (with Flexbox and Grid)
- Vanilla JavaScript
- Font Awesome Icons
- Google Fonts (via CSS)

## ✨ Features to Consider Adding

- [ ] Blog section
- [ ] Testimonials section
- [ ] Dark mode toggle
- [ ] Download CV functionality
- [ ] Blog integration
- [ ] Email backend integration
- [ ] Analytics
- [ ] SEO optimization

## 📝 Next Steps

1. **Update Content**: Replace all placeholder text with your actual information
2. **Add Images**: Add your profile picture and project screenshots
3. **Update Links**: Add real links to your projects, social media, and contact methods
4. **Deploy**: Host your portfolio on:
   - GitHub Pages
   - Netlify
   - Vercel
   - Firebase Hosting
   - Your own web server

## 🚀 Deployment Options

### GitHub Pages (Free)
1. Create a GitHub repository
2. Push your files to the repository
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at `https://yourusername.github.io/portfolio`

### Netlify (Free)
1. Connect your GitHub repository
2. Set build command: (leave blank for static site)
3. Publish directory: `portfolio`
4. Deploy!

### Vercel (Free)
1. Push to GitHub
2. Import project to Vercel
3. Deploy!

## 📧 Contact & Support

Feel free to customize this portfolio to make it uniquely yours!

---

**Made with ❤️ for Sonali**
