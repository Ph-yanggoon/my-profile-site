# My Profile Site

A clean, modern personal profile website built with vanilla HTML, CSS, and JavaScript.

## Features

- 📱 **Fully Responsive Design** - Mobile-first approach with breakpoints for tablet and desktop
- 🎨 **Modern Styling** - CSS variables, Flexbox/Grid layouts, and smooth transitions
- ⚡ **Lightweight** - No dependencies, pure vanilla JavaScript
- ♿ **Accessible** - Semantic HTML and ARIA labels
- 🎯 **SEO-Friendly** - Proper meta tags and semantic markup

## Project Structure

```
my-profile-site/
├── index.html           # Main HTML structure
├── styles/
│   └── style.css        # Complete CSS styling with responsive design
├── scripts/
│   └── main.js          # JavaScript for interactivity
├── assets/
│   └── images/          # Profile images and other assets
└── README.md            # This file
```

## Getting Started

1. **Clone or download the project**
   ```bash
   cd my-profile-site
   ```

2. **Add your profile image**
   - Place your profile image in `assets/images/` folder
   - Name it `profile.jpg` or update the reference in `index.html`

3. **Customize the content**
   - Edit `index.html` to personalize your About Me section
   - Update social links in the Contact section
   - Modify colors in `styles/style.css` using CSS variables

4. **Open in browser**
   - Simply open `index.html` in any web browser
   - No server or build process required

## Customization

### Colors and Spacing
Edit CSS variables at the top of `styles/style.css`:

```css
:root {
    --color-primary: #2563eb;
    --color-text: #1f2937;
    /* ... more variables ... */
}
```

### Content
All content is easily editable in `index.html`. Main sections:
- **Hero Section** - Large welcome banner
- **About Section** - Profile image and biography
- **Contact Section** - Social media links

### Navigation
Add new pages or sections by:
1. Adding a new `<section>` in `index.html`
2. Adding a corresponding `<a>` tag in the navigation menu
3. The JavaScript will automatically handle smooth scrolling

## Features Included

### HTML
- Semantic HTML5 structure
- Meta tags for SEO and viewport configuration
- Accessible navigation with ARIA labels
- Structured sections for easy expansion

### CSS
- CSS reset for consistent cross-browser rendering
- Mobile-first responsive design
- CSS variables for easy theming
- Smooth transitions and hover effects
- Flexbox and Grid layouts for modern design
- Responsive breakpoints: 768px (tablet), 480px (mobile)

### JavaScript
- Smooth scrolling for navigation links
- Active navigation indicator based on scroll position
- Intersection Observer for scroll animations
- Clean, modular code structure

## Responsive Breakpoints

- **Desktop**: 1200px and above (default)
- **Tablet**: 768px to 1199px
- **Mobile**: 480px to 767px
- **Small Mobile**: Below 480px

## Future Enhancements

- Add a Projects/Portfolio section with project cards
- Implement a Skills section with visual progress indicators
- Add a Contact form with email integration
- Dark mode toggle with localStorage persistence
- Advanced animations and parallax effects
- Blog section or project filtering
- Integration with backend API

## Browser Support

Works in all modern browsers that support:
- CSS Grid and Flexbox
- CSS Variables
- Intersection Observer API
- ES6 JavaScript

Tested in:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Code Quality

- Valid HTML5 and CSS3
- No external dependencies
- Accessibility compliance (WCAG 2.1 Level AA)
- Clean, readable, well-organized code
- Comments for clarification where needed

## Validation

To validate your code:
- **HTML**: https://validator.w3.org/
- **CSS**: https://jigsaw.w3.org/css-validator/

## License

Feel free to use this template as a starting point for your personal portfolio website.

## Tips

1. **Profile Image**: Use a high-quality, square image (500x500px minimum) for best results
2. **Content**: Keep your About Me section concise but engaging
3. **Links**: Update all social media links in the Contact section
4. **Performance**: Consider optimizing images before uploading
5. **SEO**: Update the `<title>` and meta description in the HTML head

---

**Happy customizing!** Feel free to make this template your own.
