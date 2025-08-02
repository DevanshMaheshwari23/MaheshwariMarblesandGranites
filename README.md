# Maheshwari Marbles - E-commerce Website

A full-stack e-commerce website for Maheshwari Marbles, a marble and sanitaryware business. Built with Next.js 14 (App Router), TypeScript, Tailwind CSS, and MongoDB.

## 🏗️ Features

- **Homepage** with hero section, product categories, and call-to-action
- **Products Page** with category filtering and product display
- **Admin Dashboard** with authentication and product management
- **Store Locator** with store information and directions
- **Contact Page** with contact form and business information
- **Responsive Design** using Tailwind CSS
- **MongoDB Integration** for data storage
- **JWT Authentication** for admin access
- **RESTful API** routes for backend operations

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, TypeScript, Tailwind CSS
- **Backend**: Next.js API Routes
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT with bcryptjs
- **Styling**: Tailwind CSS
- **Deployment**: Ready for Vercel/Netlify

## 📁 Project Structure

```
maheshwari-marbles/
├── src/
│   ├── app/
│   │   ├── admin/           # Admin dashboard
│   │   ├── products/        # Products page
│   │   ├── store-locator/   # Store locator page
│   │   ├── contact/         # Contact page
│   │   ├── api/             # API routes
│   │   │   ├── products/    # Product CRUD operations
│   │   │   └── auth/        # Authentication routes
│   │   ├── layout.tsx       # Root layout
│   │   └── page.tsx         # Homepage
│   ├── components/          # Reusable components
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── ProductCard.tsx
│   │   └── ProductForm.tsx
│   └── lib/                 # Database and utilities
│       ├── db.ts
│       └── models/
│           ├── Product.ts
│           └── Admin.ts
├── scripts/
│   └── setup.js             # Database setup script
├── public/                  # Static assets
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ 
- MongoDB (local or cloud)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd maheshwari-marbles
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env.local` file in the root directory:
   ```env
   MONGODB_URI=mongodb://localhost:27017/maheshwari-marbles
   JWT_SECRET=your-secret-key-here
   ```

4. **Set up the database**
   ```bash
   node scripts/setup.js
   ```
   This will create:
   - Admin user (username: `admin`, password: `admin123`)
   - Sample products in all categories

5. **Start the development server**
   ```bash
   npm run dev
   ```

6. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📋 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `node scripts/setup.js` - Set up database with sample data

## 🔐 Admin Access

- **URL**: `/admin`
- **Username**: `admin`
- **Password**: `admin123`

## 🛍️ Product Categories

- **Marbles** - Premium marble products
- **Granites** - High-quality granite slabs
- **Tiles** - Floor and wall tiles
- **Sanitaryware** - Bathroom fixtures
- **Accessories** - Installation materials

## 🌐 Pages

### Homepage (`/`)
- Hero section with call-to-action
- Product category showcase
- Features and benefits
- Contact information

### Products (`/products`)
- Product grid with filtering
- Category-based navigation
- Product details and pricing
- Stock status indicators

### Admin Dashboard (`/admin`)
- Secure login system
- Product management (add, edit, delete)
- Stock status management
- Real-time updates

### Store Locator (`/store-locator`)
- Store address and contact info
- Business hours
- Directions and landmarks
- Services offered

### Contact (`/contact`)
- Contact form
- Business information
- Quick action buttons
- Multiple contact methods

## 🔧 API Endpoints

### Products
- `GET /api/products` - Get all products
- `POST /api/products` - Create new product
- `PUT /api/products/[id]` - Update product
- `DELETE /api/products/[id]` - Delete product

### Authentication
- `POST /api/auth/login` - Admin login
- `POST /api/auth/logout` - Admin logout
- `GET /api/auth/check` - Check auth status

## 🎨 Customization

### Styling
- Modify `src/app/globals.css` for global styles
- Update Tailwind classes in components
- Customize color scheme in `tailwind.config.js`

### Content
- Update business information in components
- Modify product categories in models
- Change contact details in Footer and Contact pages

### Images
- Replace placeholder images with actual product photos
- Update image URLs in sample data
- Optimize images for web performance

## 🚀 Deployment

### Vercel (Recommended)
1. Push code to GitHub
2. Connect repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically

### Other Platforms
- **Netlify**: Similar to Vercel setup
- **Railway**: Add MongoDB addon
- **Heroku**: Add MongoDB Atlas addon

## 🔒 Security Features

- JWT-based authentication
- Password hashing with bcryptjs
- Protected admin routes
- Input validation and sanitization
- CORS protection

## 📱 Responsive Design

- Mobile-first approach
- Responsive navigation
- Adaptive product grids
- Touch-friendly interfaces

## 🛠️ Development

### Adding New Features
1. Create new components in `src/components/`
2. Add pages in `src/app/`
3. Create API routes in `src/app/api/`
4. Update models in `src/lib/models/`

### Database Schema
```javascript
// Product Schema
{
  name: String,
  category: String,
  image: String,
  description: String,
  inStock: Boolean,
  price: Number,
  createdAt: Date
}

// Admin Schema
{
  username: String,
  password: String,
  createdAt: Date
}
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For support or questions:
- Email: info@maheshwarimarbles.com
- Phone: +91 98765 43210

---

**Built with ❤️ for Maheshwari Marbles**
