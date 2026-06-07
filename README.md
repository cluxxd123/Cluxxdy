# Cluxxdy E-commerce Store

A modern, responsive e-commerce website built with HTML, CSS, and JavaScript.

## Features

✅ **Product Showcase** - Display of featured products with detailed information
✅ **Shopping Cart** - Add/remove products with persistent storage using localStorage
✅ **Responsive Design** - Mobile-friendly layout that works on all devices
✅ **Contact Form** - Get in touch with customers
✅ **Smooth Navigation** - Easy navigation between sections
✅ **Real-time Updates** - Cart count updates instantly

## Project Structure

```
Cluxxdy/
├── index.html      # Main HTML file
├── styles.css      # Styling and responsive design
├── script.js       # JavaScript functionality
└── README.md       # Documentation
```

## How to Use

1. Clone or download the repository
2. Open `index.html` in your web browser
3. Browse products and add items to your cart
4. View your cart and proceed to checkout
5. Fill out the contact form to send messages

## Features Explained

### Navigation Bar
- Logo and brand name
- Quick links to all sections
- Shopping cart icon with item count

### Hero Section
- Eye-catching banner with call-to-action
- Encourages users to shop

### Products Section
- Grid layout displaying 6 sample products
- Each product shows emoji, name, price, and description
- "Add to Cart" button for each product

### Shopping Cart
- Modal popup showing all cart items
- Real-time total calculation
- Remove items functionality
- Checkout option

### About Section
- Company information and values

### Contact Section
- Contact form for customer inquiries

## Customization

### Add More Products
Edit the `products` array in `script.js`:

```javascript
const products = [
    {
        id: 7,
        name: 'Your Product',
        price: 99.99,
        emoji: '🎁',
        description: 'Product description here'
    },
    // Add more products...
];
```

### Change Colors
Modify the color values in `styles.css`:
- Primary color: `#3498db` (blue)
- Secondary color: `#e74c3c` (red)
- Dark color: `#2c3e50` (dark blue-gray)

### Update Company Information
Edit the relevant sections in `index.html` to customize:
- Logo/brand name
- About section content
- Footer information

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Features Not Included (Future Enhancements)

- Backend/Database integration
- Payment processing
- User authentication
- Order tracking
- Product reviews
- Admin panel

## License

Free to use and modify for personal and commercial projects.

## Support

For issues or suggestions, please open an issue in the repository.

---

**Happy Shopping! 🛍️**