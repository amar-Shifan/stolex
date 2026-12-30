# Stolex

A full-stack e-commerce web app for a footwear store, built with Node.js, Express, MongoDB and EJS. Customers browse, wishlist and buy shoes, paying online through Razorpay or from their wallet. Admins manage products, stock, orders, offers and coupons from a dashboard, and download sales reports.

## Features

### Customers
- **Sign-up and login:** email and password with OTP verification, or Google sign-in (Passport). Includes a forgot/reset password flow.
- **Shopping:** shop page with product listings, product details, wishlist and cart (add, remove, change quantity)
- **Checkout:** saved addresses, coupons, and Razorpay payments with signature verification. Failed payments can be retried.
- **Orders:** order history and order details. Customers can cancel or return a whole order or a single item, and download a PDF invoice.
- **Wallet:** refunds from cancellations and returns are credited to the user's wallet
- **Profile:** edit details, manage addresses, change password

### Admin
- **Dashboard:** sales charts
- **Products:** add and edit products with multiple images uploaded to Cloudinary, plus brands and categories
- **Stock:** inventory management
- **Users:** search users and block or unblock them
- **Orders:** update order status, and approve or reject cancellations and returns (whole order or per item)
- **Offers and coupons:** product and category offers, and discount coupons. An hourly cron job removes expired offers.
- **Sales report:** filterable report, downloadable as PDF or Excel

## Tech stack

| Layer | Tools |
| --- | --- |
| Backend | Node.js, Express, MVC structure (routers, controllers, models, middlewares) |
| Database | MongoDB with Mongoose (13 models), sessions stored with connect-mongo |
| Views | EJS templates, SASS |
| Auth | express-session, bcrypt, Passport Google OAuth 2.0, OTP by email (Nodemailer) |
| Payments | Razorpay |
| Uploads | Multer + Cloudinary |
| Reports | PDFKit (invoices, PDF reports), ExcelJS (Excel reports) |
| Jobs | node-cron |
| Validation | express-validator |

## Project structure

```
stolex/
├── controller/      # userControllers, adminControllers
├── model/           # Mongoose schemas: user, product, order, cart, wallet, coupon, offer...
├── router/          # user.js, admin.js
├── middlewares/     # auth guards, uploads
├── service/         # Google auth, mail service
├── utils/           # DB connection, env config, invoice generator, OTP, offer cleanup cron
├── views/           # EJS pages for user and admin
├── public/          # static assets
├── sass/            # styles
└── server.js        # app entry point
```

## Run it locally

**Prerequisites:** Node.js 18+, MongoDB running locally (or a MongoDB Atlas URL), and accounts for Cloudinary, Razorpay (test mode works) and Google OAuth.

```bash
git clone https://github.com/amar-Shifan/stolex.git
cd stolex
npm install
```

Create a `.env` file in the project root:

```env
PORT=3000
HOST=localhost
BASE_URL=http://localhost:3000
MONGO_URL=mongodb://127.0.0.1:27017/stolexEcom

# Email (for OTPs). Use a Gmail app password
EMAIL_ID=your-email@gmail.com
PASS_KEY=your-app-password

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Razorpay
RAZORPAY_KEY_ID=
RAZORPAY_SECRET_ID=
```

Start the server:

```bash
npm start
```

Open `http://localhost:3000` for the store and `http://localhost:3000/admin` for the admin panel.

## Author

**Amar Shifan VP**: [GitHub](https://github.com/amar-Shifan) · [LinkedIn](https://www.linkedin.com/in/amar-shifan-184764316/)
