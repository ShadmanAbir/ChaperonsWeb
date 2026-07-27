# Chaperons Limited - Professional Business Website

A modern, sleek, and professional website for Chaperons Limited, a diversified business conglomerate specializing in C&F consultancy, import-export, IT solutions, and multi-industry services.

> Built with pure HTML, CSS, and JavaScript — no frameworks, no build step required.

## Company Overview

Chaperons Limited operates across multiple business sectors:

### Core Services
- **C&F Consultancy** - Expert clearing and forwarding services
- **Import & Export** - Global trade solutions
- **IT Solutions** - ERP, CRM, Finance software, and custom development
- **1st Class Contractor** - Premium contracting services
- **Finance & Management** - Costing and business management
- **Consulting Services** - Strategic business consulting and organizing

### Industries Served
- Computer Electronics & Spares (Spectra, Ultra, Extra brands)
- Fabrics & Textiles
- Machineries
- Cosmetics & Toiletries
- Modern Furniture
- Energy & Resources
- Fragrances
- Automobiles
- Fresh Foods & Vegetables
- Premium Brands Distribution
- Technology Solutions
- Comprehensive Services

## Features

- **Modern White Theme**: Professional dark design with white accents
- **Parallax Animation**: Multi-layer parallax background effects
- **Fully Responsive**: Works perfectly on all devices (desktop, tablet, mobile)
- **Interactive Elements**: 
  - Smooth scrolling navigation
  - Animated service and industry cards
  - Contact modal form
  - Mobile-friendly menu
- **Particle Effects**: Elegant floating particles in the background
- **Typography**: Clean combination of Inter and Poppins fonts
- **Professional Logo**: Company logo integrated in header and footer
- **Accessibility**: ARIA labels and semantic HTML

## Technologies Used

- HTML5
- CSS3 (Flexbox, Grid, Animations, Backdrop Filters)
- JavaScript (ES6+)
- Font Awesome 6.4.0 icons
- Google Fonts (Inter & Poppins)

## File Structure

```
Chaperons/
├── img/
│   └── logo.jpeg       # Company logo
├── index.html          # Main HTML file with all sections
├── style.css           # Complete stylesheet with responsive design
├── script.js           # JavaScript functionality and animations
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Sections

1. **Header/Navigation** - Fixed header with logo and smooth navigation
2. **Hero Section** - Eye-catching introduction with company stats
3. **Services Section** - Core business services showcase
4. **Industries Section** - All industries served by the company
5. **About Section** - Company information and features
6. **Footer** - Contact information, quick links, and social media

## Customization

### Update Company Logo
Replace `img/logo.jpeg` with your own logo, or update the path in `index.html`:
```html
<img src="img/logo.jpeg" alt="Chaperons Limited" class="logo-img">
```

### Change Colors
In `style.css`, modify the CSS variables in `:root`:
```css
:root {
    --accent-white: #ffffff;  /* Primary accent color */
    --primary-dark: #0a0a0a;  /* Primary background */
}
```

### Update Contact Information
Edit the footer section in `index.html` to add your actual contact details.

### Integrate Backend
Update the form submission handler in `script.js` to connect with your backend API or email service.

## Getting Started

### Clone the Repository
```bash
git clone https://github.com/ShadmanAbir/ChaperonsWeb.git
cd ChaperonsWeb
```

### Option 1: Direct Browser
Simply open `index.html` in any modern web browser.

### Option 2: Local Server
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized animations using CSS transforms
- Lazy loading for scroll animations
- Efficient parallax effects
- Minimal JavaScript footprint

## Responsive Breakpoints

- Desktop: 1024px and above
- Tablet: 768px - 1023px
- Mobile: 320px - 767px

## Future Enhancements

- Backend integration for contact form
- Blog section
- Client testimonials
- Portfolio/case studies
- Multi-language support
- Dark/Light mode toggle

## License

© 2026 Chaperons Limited. All Rights Reserved.

## Contact

For inquiries about this website or business services:
- Email: info@chaperonslimited.com
- Location: Dhaka, Bangladesh

---

**Designed with excellence for Chaperons Limited**
