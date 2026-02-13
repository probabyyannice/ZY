# ZY STORE - E-Commerce Website

A modern, futuristic e-commerce platform for selling smartphones and computers with a full admin panel.

## 🚀 Features

### Customer Features
- **Product Catalog**: Browse smartphones and computers with detailed specifications
- **Shopping Cart**: Add/remove items, adjust quantities, view totals
- **Product Details**: Full specifications and descriptions for each product
- **Search & Filter**: Find products by category, search terms, or price
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Real-time Stock**: See product availability instantly
- **Discounts**: Automatic price calculations with active promotions

### Admin Features (2 Users Only)
- **Secure Login**: Two admin accounts with password protection
- **Dashboard**: Overview of products, revenue, and stock
- **Product Management**: Add, edit, delete products
- **Stock Control**: Update inventory levels
- **Promotion Manager**: Create sales and discounts
- **Bulk Operations**: Apply discounts to entire categories

## 📁 Project Structure

```
zy-store/
├── index.html           # Homepage
├── products.html        # Product listing page
├── product-detail.html  # Individual product page
├── cart.html            # Shopping cart
├── admin.html           # Admin panel (login required)
├── styles.css           # All styles
├── app.js              # Main JavaScript & product data
└── README.md           # This file
```

## 🔐 Admin Access

**Two admin accounts are available:**

1. **Admin User 1**
   - Username: `admin1`
   - Password: `password1`

2. **Admin User 2**
   - Username: `admin2`
   - Password: `password2`

## 💻 How to Use

### For Customers:
1. Open `index.html` in a web browser
2. Browse products by category or use the search
3. Click on products to view details
4. Add items to cart
5. Review cart and checkout

### For Administrators:
1. Go to `admin.html` or click the user icon (👤)
2. Login with admin credentials
3. Manage products, stock, and promotions
4. View dashboard statistics

## 🌐 Hosting Options

### Option 1: GitHub Pages (FREE & Easy)

1. **Create a GitHub account** (if you don't have one): https://github.com

2. **Create a new repository**:
   - Click "New" repository
   - Name it: `zy-store`
   - Make it Public
   - Don't initialize with README

3. **Upload your files**:
   ```bash
   # In your project folder
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/zy-store.git
   git push -u origin main
   ```

4. **Enable GitHub Pages**:
   - Go to repository Settings
   - Click "Pages" in the left sidebar
   - Under "Source", select "main" branch
   - Click Save
   - Your site will be live at: `https://YOUR_USERNAME.github.io/zy-store/`

### Option 2: Netlify (FREE & Very Easy)

1. **Sign up at Netlify**: https://www.netlify.com

2. **Deploy your site**:
   - Drag and drop your `zy-store` folder onto Netlify
   - Or connect your GitHub repository
   - Site goes live instantly!

3. **Custom domain** (optional):
   - Buy a domain from Namecheap, Google Domains, etc.
   - Add it in Netlify settings

### Option 3: Vercel (FREE & Fast)

1. **Sign up at Vercel**: https://vercel.com

2. **Deploy**:
   - Import your GitHub repository
   - Or use Vercel CLI: `npx vercel`
   - Site goes live in seconds!

### Option 4: Traditional Web Hosting

1. **Buy hosting** (e.g., Hostinger, Bluehost, SiteGround)
2. **Upload files** via FTP (use FileZilla)
3. **Access** your site at your domain

## 🛠️ Customization

### Change Products

Edit `app.js` and modify the `PRODUCTS` array:

```javascript
{
    id: 1,
    name: "Your Product Name",
    category: "Smartphones" or "Computers",
    price: 999,
    discount: 10, // percentage
    stock: 25,
    featured: true,
    icon: "📱",
    description: "Your description",
    specs: {
        display: "6.7-inch",
        processor: "...",
        // add more specs
    }
}
```

### Change Colors

Edit `styles.css` at the top `:root` section:

```css
:root {
    --accent-cyan: #00f0ff;      /* Main accent color */
    --accent-magenta: #ff00ff;   /* Secondary accent */
    --accent-green: #00ff88;     /* Success/price color */
    /* ... more colors */
}
```

### Add More Admin Users

Edit `admin.html` and modify the `ADMIN_USERS` array:

```javascript
const ADMIN_USERS = [
    { username: 'admin1', password: 'password1', name: 'Admin 1' },
    { username: 'admin2', password: 'password2', name: 'Admin 2' }
];
```

## 📱 Local Development

Simply open `index.html` in your web browser. No server required!

For live reload during development, you can use:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Using VS Code
Install "Live Server" extension and click "Go Live"
```

Then visit: `http://localhost:8000`

## 🔧 Technical Details

- **Frontend Only**: Pure HTML/CSS/JavaScript (no backend required)
- **Data Storage**: localStorage (browser-based)
- **Persistence**: Data persists in the browser
- **No Database**: All product data in JavaScript
- **Responsive**: Works on all devices

## ⚠️ Important Notes

1. **Data Persistence**: Product data is stored in browser localStorage. Clearing browser data will reset everything.

2. **No Real Payments**: This is a demo. To add real payments, integrate:
   - Stripe: https://stripe.com
   - PayPal: https://paypal.com
   - Square: https://square.com

3. **Security**: Admin passwords are visible in code. For production:
   - Use a backend server (Node.js, PHP, etc.)
   - Hash passwords
   - Use HTTPS
   - Add CSRF protection

4. **Scalability**: For production:
   - Add a real database (MySQL, MongoDB)
   - Implement server-side logic
   - Add email notifications
   - Set up analytics

## 🎨 Design Features

- Futuristic cyberpunk aesthetic
- Dark theme with neon accents
- Smooth animations and transitions
- Animated grid background
- Hover effects on all interactive elements
- Mobile-responsive layout

## 📧 Support

For issues or questions about hosting or customization, refer to:
- GitHub Pages Docs: https://pages.github.com
- Netlify Docs: https://docs.netlify.com
- Vercel Docs: https://vercel.com/docs

## 📝 License

This project is open source and available for personal and commercial use.

## 🎯 Next Steps

1. Host your site using one of the options above
2. Customize products and prices
3. Add your own branding
4. Share your store URL with customers!

---

**Made with ❤️ for ZY Store**

*Premium Tech, Futuristic Design*
