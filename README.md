# SkillHive - Peer-to-Peer Student Skill Exchange Platform

![SkillHive Logo](assets/logo.svg)

A clean, responsive, and accessible landing page for SkillHive, a platform that connects students for peer-to-peer skill exchange. Built with pure HTML, CSS, and minimal JavaScript for optimal performance and accessibility.

## Features

- **Fully Responsive** - Works on all devices from mobile to desktop
- **Accessible** - Built with accessibility in mind (WCAG 2.1 compliant)
- **Fast & Lightweight** - No frameworks or heavy dependencies
- **Modern Design** - Clean, user-friendly interface with smooth animations
- **SEO Optimized** - Proper semantic HTML and meta tags

## Pages

1. **Home** - Landing page with key features and call-to-action
2. **About** - Learn about our mission, team, and values
3. **Services** - Explore our skill exchange offerings and pricing
4. **Contact** - Get in touch with our team

## Technologies Used

- HTML5
- CSS3 (with CSS Variables for theming)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts (Poppins)

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- A code editor (VS Code, Sublime Text, etc.)
- (Optional) Live Server extension for local development

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/skillhive-static.git
   cd skillhive-static
   ```

2. Open `index.html` in your browser or use a local server:
   ```bash
   # Using Python's built-in server
   python -m http.server 8000
   # Then visit http://localhost:8000
   ```

## Project Structure

```
skillhive-static/
├── index.html          # Home page
├── about.html          # About page
├── services.html       # Services page
├── contact.html        # Contact page
├── css/
│   └── styles.css      # Main stylesheet
├── js/
│   └── main.js         # Main JavaScript file
└── assets/             # Images and other static assets
    ├── logo.svg        # SkillHive logo
    └── hero.jpg        # Hero section background
```

## Deployment

### GitHub Pages

1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select the `main` branch and click "Save"
4. Your site will be published at `https://username.github.io/repository-name/`

### Netlify

1. Drag and drop the `skillhive-static` folder to Netlify
2. Your site will be deployed and given a random URL
3. (Optional) Connect to a custom domain

## Customization

### Colors

Edit the CSS variables in `css/styles.css` to match your brand:

```css
:root {
  --primary: #FFD54F;     /* Honey yellow */
  --primary-dark: #FFC107;
  --dark: #2E2E2E;        /* Dark gray */
  --accent: #5C6BC0;      /* Indigo */
  --light: #FFFFFF;       /* White */
  --gray: #F5F5F5;        /* Light gray */
  --text: #333333;        /* Dark text */
  --text-light: #666666;  /* Light text */
}
```

### Fonts

To change the font, update the Google Fonts link in the `<head>` of each HTML file:

```html
<link href="https://fonts.googleapis.com/css2?family=Your+Font:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

Then update the `--font-main` variable in `styles.css`.

## Accessibility

This project follows web accessibility best practices:

- Semantic HTML5 elements
- ARIA attributes where needed
- Keyboard navigation
- Sufficient color contrast
- Focus states for interactive elements
- Skip to main content links
- Alt text for images

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile Safari (iOS 10+)
- Chrome for Android

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Font Awesome](https://fontawesome.com/) for icons
- [Google Fonts](https://fonts.google.com/) for typography
- [Unsplash](https://unsplash.com/) for placeholder images

---

Built with ❤️ by [Your Name]
