# MineralTrade - Professional Minerals Trading Website

A modern, responsive website for minerals and industrial raw materials trading company, built with HTML5, Tailwind CSS, and EmailJS integration.

## 🌟 Features

- **Responsive Design**: Mobile-first approach with seamless experience across all devices
- **SEO Optimized**: Proper meta tags, semantic HTML, and optimized content structure
- **Professional UI**: Clean design with blue, white, and golden color scheme
- **Interactive Quote Form**: EmailJS integration for quote requests
- **Smooth Animations**: CSS animations and scroll effects
- **Fast Loading**: Optimized assets and minimal dependencies

## 🚀 Technology Stack

- **Frontend**: HTML5, Tailwind CSS, Vanilla JavaScript
- **Email Service**: EmailJS for form submissions
- **Icons**: Font Awesome 6
- **Hosting Ready**: Compatible with Netlify, GitHub Pages, Vercel

## 📁 Project Structure

```
├── index.html          # Main HTML file
├── script.js          # JavaScript functionality
├── README.md          # Project documentation
└── assets/            # Images and other assets (optional)
```

## 🛠️ Setup Instructions

### 1. Clone or Download
Download the project files to your local machine.

### 2. EmailJS Configuration (Optional)
To enable the quote form functionality:

1. Sign up at [EmailJS](https://www.emailjs.com/)
2. Create a new service (Gmail, Outlook, etc.)
3. Create an email template
4. Replace the following in `script.js`:
   - `YOUR_PUBLIC_KEY` with your EmailJS public key
   - `YOUR_SERVICE_ID` with your service ID
   - `YOUR_TEMPLATE_ID` with your template ID

### 3. Customization
Update the following in `index.html`:
- Company name and branding
- Contact information
- Product details
- Meta tags for SEO

### 4. Deploy
Upload to your preferred hosting platform:
- **Netlify**: Drag and drop the folder
- **GitHub Pages**: Push to a GitHub repository
- **Vercel**: Connect your repository

## 📧 EmailJS Template Variables

When setting up your EmailJS template, use these variables:
- `{{name}}` - Customer name
- `{{email}}` - Customer email
- `{{phone}}` - Phone number
- `{{company}}` - Company name
- `{{product}}` - Requested product
- `{{quantity}}` - Quantity required
- `{{delivery}}` - Delivery location
- `{{message}}` - Additional message

## 🎨 Color Scheme

- **Primary Blue**: #1e40af
- **Secondary Gold**: #f59e0b
- **Accent Gray**: #6b7280
- **Background**: White (#ffffff)
- **Text**: Gray shades

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🔧 Customization Guide

### Adding New Products
1. Add new product cards in the Products section
2. Update the product dropdown in the quote form
3. Add corresponding icons and descriptions

### Changing Colors
Update the Tailwind config in the `<script>` tag:
```javascript
tailwind.config = {
    theme: {
        extend: {
            colors: {
                primary: '#your-color',
                secondary: '#your-color',
                accent: '#your-color'
            }
        }
    }
}
```

### Adding Sections
1. Create new section in HTML
2. Add navigation link
3. Update smooth scroll functionality

## 🚀 Performance Optimization

- Minified CSS and JS (for production)
- Optimized images (WebP format recommended)
- Lazy loading for images
- CDN usage for external libraries

## 📈 SEO Features

- Semantic HTML structure
- Meta descriptions and keywords
- Open Graph tags
- Structured data ready
- Fast loading times
- Mobile-friendly design

## 🔒 Security Considerations

- Form validation (client and server-side)
- HTTPS recommended for production
- EmailJS handles email security
- No sensitive data stored client-side

## 📞 Support

For customization or support:
- Update contact information in the website
- Modify the README for your specific needs
- Add your own branding and content

## 📄 License

This project is open source and available under the MIT License.

---

**Note**: Remember to replace placeholder content with your actual business information before deploying to production.