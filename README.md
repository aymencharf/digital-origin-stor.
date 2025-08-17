# Digital Origin Stor - E-commerce Store

A professional, modern e-commerce store specialized for digital products including e-books, courses, templates, prompts, and software.

## 🚀 Features

### Core Functionality
- **Modern UI/UX**: Clean, professional design with soft color palette
- **Responsive Design**: Fully responsive for desktop, tablet, and mobile devices
- **Shopping Cart**: Complete cart system with add/remove/update functionality
- **Secure Checkout**: Multi-step checkout with PayPal, Stripe, and Credit Card options
- **Search & Filter**: Advanced product search and category filtering
- **SEO Optimized**: Meta tags, structured data, and search engine optimization

### Pages
- **Homepage**: Welcoming hero section with features and categories
- **Products**: Product catalog with filtering, sorting, and search
- **About Us**: Company information and team details
- **Contact**: Contact form with multiple contact methods
- **Cart**: Shopping cart management
- **Checkout**: Secure payment processing

### Technical Features
- **React 19**: Latest React with modern hooks and context
- **Tailwind CSS**: Utility-first CSS framework for styling
- **React Router**: Client-side routing for SPA experience
- **Lucide Icons**: Modern, consistent icon library
- **State Management**: React Context for cart and global state
- **Form Handling**: Professional form validation and submission
- **Performance**: Optimized loading and smooth animations

## 🛠️ Installation & Setup

### Prerequisites
- Node.js 18+ 
- pnpm (recommended) or npm

### Quick Start
```bash
# Clone the repository
git clone <repository-url>
cd digital-origin-stor

# Install dependencies
pnpm install

# Start development server
pnpm run dev

# Build for production
pnpm run build

# Preview production build
pnpm run preview
```

## 📁 Project Structure

```
digital-origin-stor/
├── public/                 # Static assets
├── src/
│   ├── assets/            # Images and media files
│   ├── components/        # Reusable React components
│   │   ├── ui/           # UI components (shadcn/ui)
│   │   ├── Navbar.jsx    # Navigation component
│   │   ├── Footer.jsx    # Footer component
│   │   └── StructuredData.jsx # SEO structured data
│   ├── pages/            # Page components
│   │   ├── Home.jsx      # Homepage
│   │   ├── Products.jsx  # Products catalog
│   │   ├── About.jsx     # About page
│   │   ├── Contact.jsx   # Contact page
│   │   ├── Cart.jsx      # Shopping cart
│   │   └── Checkout.jsx  # Checkout process
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Utility functions
│   ├── App.jsx           # Main application component
│   ├── App.css           # Global styles and design system
│   └── main.jsx          # Application entry point
├── components.json        # shadcn/ui configuration
├── package.json          # Dependencies and scripts
├── tailwind.config.js    # Tailwind CSS configuration
├── vite.config.js        # Vite bundler configuration
└── README.md             # This file
```

## 🎨 Design System

### Color Palette
- **Primary**: Soft Indigo (#6366f1)
- **Secondary**: Light Gray-Blue (#f1f5f9)
- **Background**: Clean White (#fefefe)
- **Accent**: Light Indigo (#e0e7ff)
- **Text**: Dark Gray (#1a1a1a)

### Typography
- **Headings**: Poppins (Google Fonts)
- **Body**: Inter (Google Fonts)
- **Responsive**: Scales appropriately across devices

### Components
- **Cards**: Hover effects with subtle shadows
- **Buttons**: Primary and secondary variants
- **Forms**: Clean inputs with focus states
- **Navigation**: Sticky header with smooth transitions

## 🛒 E-commerce Features

### Product Management
Products are stored in a simple JavaScript array structure that can be easily replaced with a database or CMS:

```javascript
const product = {
  id: 1,
  title: "Product Title",
  description: "Product description",
  price: 29.99,
  originalPrice: 39.99,
  category: "ebooks",
  rating: 4.8,
  reviews: 124,
  image: "/path/to/image.jpg",
  tags: ["bestseller", "new"],
  author: "Creator Name",
  downloadCount: 1250
}
```

### Cart System
- Add/remove products
- Update quantities
- Calculate totals
- Persistent state during session
- Visual cart counter in navigation

### Payment Integration
Ready for integration with:
- **Stripe**: Secure payment processing
- **PayPal**: Popular payment method
- **Credit Cards**: Direct card processing

## 📱 Responsive Design

The store is fully responsive with breakpoints:
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

Key responsive features:
- Mobile-first design approach
- Touch-friendly interface
- Collapsible navigation menu
- Optimized product grids
- Readable typography at all sizes

## 🔍 SEO Optimization

### Meta Tags
- Title tags optimized for "Digital Origin Stor"
- Meta descriptions for all pages
- Open Graph tags for social sharing
- Structured data for search engines

### Performance
- Optimized images and assets
- Lazy loading where appropriate
- Minimal bundle size
- Fast loading times

### Search Features
- Product search functionality
- Category-based filtering
- SEO-friendly URLs
- Sitemap ready structure

## 🚀 Deployment

### Build Process
```bash
# Create production build
pnpm run build

# The build files will be in the 'dist' directory
# Upload the contents of 'dist' to your web server
```

### Hosting Options
- **Netlify**: Drag and drop deployment
- **Vercel**: Git-based deployment
- **GitHub Pages**: Free static hosting
- **Traditional Web Hosting**: Upload dist folder

### Environment Variables
For production, you may want to set:
```env
VITE_API_URL=your-api-endpoint
VITE_STRIPE_PUBLIC_KEY=your-stripe-key
VITE_PAYPAL_CLIENT_ID=your-paypal-id
```

## 🔧 Customization

### Adding Products
1. Edit the `placeholderProducts` array in `src/pages/Products.jsx`
2. Add product images to `src/assets/`
3. Update categories if needed

### Styling Changes
1. Modify colors in `src/App.css` (CSS variables)
2. Update Tailwind config in `tailwind.config.js`
3. Customize components in respective files

### Content Updates
- **Homepage**: Edit `src/pages/Home.jsx`
- **About**: Edit `src/pages/About.jsx`
- **Contact**: Edit `src/pages/Contact.jsx`
- **Footer**: Edit `src/components/Footer.jsx`

## 📞 Support

For questions or support:
- **Email**: support@digitaloriginstor.com
- **Phone**: +1 (555) 123-4567
- **Hours**: Mon-Fri 8am-6pm EST

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---

**Digital Origin Stor** - Your premier destination for digital products.

