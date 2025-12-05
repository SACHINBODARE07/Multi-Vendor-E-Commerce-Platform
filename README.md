🌟 MERN Marketplace 🌟

MERN Marketplace is a multi-vendor e-commerce platform where users can browse and buy products, and sellers can manage shops and products. Admins have full control over sellers, users, and orders. Users can pay via PayPal, Stripe, or Cash on Delivery (COD).

🖥️ Tech Stack

Frontend:












Backend:








Realtime Communication:


Package Manager:


Other Libraries & Tools:

Error Notification: React-Toastify

HTTP Requests: Axios

Icons: React-Icons

Image Upload: Multer

Email Notifications: Nodemailer

Cookie Management: js-cookie

🚀 Features
User Features

Authentication: Signup with email verification and profile image, Login

Home Page: Browse products, filter by category, view best-selling products and events

Search & Filters: Search products, filter by category, sort products

Cart & Wishlist: Add to cart, checkout with PayPal, Stripe, COD, apply coupons

Profile: Edit profile, view order history, track orders, manage addresses, refund requests

Messaging: Chat with sellers, send images, see active status

Responsive Design: Works on mobile and desktop screens

Seller Features

Authentication: Signup with shop info and email verification, Login

Dashboard: Overview of products, orders, account balance (with 10% service charge)

Product Management: Create, update, delete products

Event Management: Create events, manage event products

Shop Settings: Update shop details and images

Inbox: Manage messages and send images to users

Withdrawals: Add bank details, request balance withdrawals

Discount Codes: Create and manage coupon codes

Refunds: Manage product refund statuses

Admin Features

Authentication: Signup, Login

Dashboard Overview: Total earnings, sellers, users, latest orders

Management: View and delete sellers, users, products, events

Withdrawals: Verify seller requests, update balance, send emails

Image Management: Delete images from server

📹 Demo

Due to video size, the demo is available on YouTube:
Watch Demo

📁 File Structure
client/                # React frontend
 ├─ public/
 ├─ src/
 │  ├─ assets/
 │  ├─ components/
 │  │  ├─ Admin/
 │  │  ├─ Cart/
 │  │  ├─ Checkout/
 │  │  └─ ...
 │  ├─ pages/
 │  ├─ redux/
 │  └─ App.js
 └─ package.json

server/                # Node.js backend
 ├─ config/            # MongoDB connection
 ├─ controller/
 ├─ db/
 ├─ middleware/
 ├─ models/
 ├─ uploads/
 ├─ utils/
 ├─ multer.js
 ├─ server.js
 └─ package.json

socket/                # Socket.io for chat
 ├─ .env
 ├─ index.js
 └─ package.json

💻 Running the App Locally
Step 1 – Clone Repository
git clone https://github.com/pattjoshi/Multi_vondor_E_shop.git

Step 2 – Frontend
cd client
yarn install
yarn start

Step 3 – Backend
cd server
yarn install
mkdir uploads
mkdir config
# Create .env with credentials
yarn start


Sample .env for backend

PORT=8000
DB_URL=
JWT_SECRET_KEY=
JWT_EXPIRES=7d
ACTIVATION_SECRET=
SMTP_HOST=smtp.gmail.com
SMTP_PORT=465
SMTP_PASSWORD=
SMTP_MAIL=
STRIPE_API_KEY=
STRIPE_SECRET_KEY=

Step 4 – Socket
cd socket
yarn install
# create .env
PORT=4000
yarn start

**Created by:** [Sachin Shankar Bodare](https://www.linkedin.com/in/sachinbodare)  
**Portfolio:** [https://sachinbodare-portfolio.netlify.app/](https://sachinbodare-portfolio.netlify.app/)  
**GitHub:** [https://github.com/sachinbodare](https://github.com/Sachinbodare07)