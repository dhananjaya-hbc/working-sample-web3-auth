# Park Chain - Web3 Parking Platform

A decentralized parking slot rental platform built with Next.js, Web3Auth, and XRPL blockchain.

## 🚀 Features

- **Web3 Authentication**: Secure login using Web3Auth with XRPL provider
- **Role-Based Access Control**: Separate dashboards for Admins and Sellers
- **Crypto Payments**: XRPL-based payment system
- **KYC Verification**: Document verification for sellers
- **Real-time Dashboard**: Analytics and management tools

## 🎨 Color Palette

- Primary Dark: `#111827`
- Background: `#F2F2F2`
- Secondary: `#D8D8D8`
- Pure White: `#FFFFFF`

## 📋 Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- Web3Auth account (for Client ID)

## 🛠️ Setup Instructions

### 1. Clone the Repository

```bash
cd "park_chain_web_frontend copy"
```

### 2. Install Dependencies

```bash
npm install --legacy-peer-deps
```

### 3. Configure Web3Auth

1. Go to [Web3Auth Dashboard](https://dashboard.web3auth.io/)
2. Create a new project
3. Select **Web** as the platform
4. Choose **Plug and Play** as the product
5. Configure the following:
   - **Verifier**: XRPL
   - **Network**: Testnet (for development)
   - **Redirect URI**: `http://localhost:3000`
6. Copy your **Client ID**

### 4. Set Up Environment Variables

Create a `.env.local` file in the root directory:

```bash
cp .env.local.example .env.local
```

Edit `.env.local` and add your Web3Auth Client ID:

```env
NEXT_PUBLIC_WEB3AUTH_CLIENT_ID=YOUR_CLIENT_ID_HERE
```

### 5. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🏗️ Project Structure

```
app/
├── (auth)/                    # Authentication pages
│   ├── login/                 # Login page
│   └── signup/                # Signup page
├── (protected)/               # Protected routes
│   ├── admin/                 # Admin dashboard
│   │   ├── dashboard/
│   │   └── layout.tsx
│   └── seller/                # Seller dashboard
│       ├── dashboard/
│       └── layout.tsx
├── layout.tsx                 # Root layout
└── page.tsx                   # Home page (redirects to login)

lib/
├── web3/
│   ├── web3auth.ts           # Web3Auth configuration
│   └── Web3AuthProvider.tsx  # Auth context provider
└── utils.ts                   # Utility functions

middleware.ts                  # Role-based access middleware
types/
└── index.d.ts                # TypeScript type definitions
```

## 👥 User Roles

### Admin
- **Access**: Full platform control
- **Features**:
  - User management
  - Seller verification (KYC)
  - Platform analytics
  - Revenue monitoring
  - Feedback management
  - Commission rate settings

### Seller
- **Access**: Parking slot management
- **Features**:
  - List parking slots
  - Manage availability
  - View bookings
  - Track earnings
  - Approve/reject booking requests
  - View reviews

## 🔐 Authentication Flow

1. User visits the platform
2. Redirected to login page
3. Selects role (Admin or Seller)
4. Clicks "Connect with Web3Auth"
5. Web3Auth modal opens with authentication options:
   - Social logins (Google, Facebook, etc.)
   - Email/SMS
   - Wallet connection
6. After authentication, user is redirected to role-specific dashboard
7. Session persisted with cookies and localStorage

## 🛡️ Security Features

- **Role-Based Middleware**: Prevents unauthorized access to protected routes
- **Web3 Authentication**: Decentralized identity verification
- **Cookie-based Sessions**: Secure session management
- **XRPL Integration**: Blockchain-secured transactions

## 📱 Pages Overview

### Login (`/login`)
- Role selection (Admin/Seller)
- Web3Auth integration
- Social login options

### Signup (`/signup`)
- Role selection with descriptions
- Terms and conditions acceptance
- KYC information for sellers

### Admin Dashboard (`/admin/dashboard`)
- Platform statistics
- Pending seller verifications
- User feedback monitoring
- Revenue analytics
- System status

### Seller Dashboard (`/seller/dashboard`)
- Earnings overview
- Active bookings
- Pending approvals
- Available slots
- Connected wallet info

## 🔧 Configuration Files

### `middleware.ts`
- Protects `/admin/*` and `/seller/*` routes
- Validates user roles via cookies
- Redirects unauthorized users to login

### `lib/web3/web3auth.ts`
- Initializes Web3Auth SDK
- Configures XRPL provider
- Handles authentication methods

### `lib/web3/Web3AuthProvider.tsx`
- React context for authentication state
- User session management
- Login/logout functionality

## 🎨 Styling

- **Framework**: Tailwind CSS
- **UI Components**: shadcn/ui
- **Design**: Modern, clean, professional
- **Responsive**: Mobile-first approach

## 📦 Key Dependencies

```json
{
  "@web3auth/base": "^9.7.0",
  "@web3auth/modal": "^10.9.0-alpha.0",
  "@web3auth/xrpl-provider": "^9.7.0",
  "xrpl": "^2.14.3",
  "next": "16.0.1",
  "react": "19.2.0",
  "tailwindcss": "^4"
}
```

## 🚦 Getting Started Guide

### For First-Time Setup:

1. **Install Dependencies**
   ```bash
   npm install --legacy-peer-deps
   ```

2. **Get Web3Auth Client ID**
   - Visit https://dashboard.web3auth.io/
   - Create new project
   - Copy Client ID

3. **Configure Environment**
   ```bash
   cp .env.local.example .env.local
   # Edit .env.local with your Client ID
   ```

4. **Start Development Server**
   ```bash
   npm run dev
   ```

5. **Test Login**
   - Go to http://localhost:3000
   - Select a role (Admin or Seller)
   - Click "Connect with Web3Auth"
   - Choose authentication method
   - Access dashboard

### Testing Roles:

**Admin Access:**
- Login → Select "Admin" → Authenticate
- Access: `/admin/dashboard`

**Seller Access:**
- Login → Select "Seller" → Authenticate
- Access: `/seller/dashboard`

## 🐛 Troubleshooting

### Web3Auth Modal Not Appearing
- Verify Client ID in `.env.local`
- Check browser console for errors
- Ensure redirect URI matches Web3Auth dashboard settings

### Middleware Redirecting to Login
- Check cookie settings in browser
- Verify role is correctly set
- Clear cookies and re-login

### Package Installation Issues
- Use `--legacy-peer-deps` flag
- Clear npm cache: `npm cache clean --force`
- Delete `node_modules` and reinstall

## 📝 Next Steps

After completing the authentication and dashboard setup:

1. **Backend Integration**
   - Connect to your backend API
   - Implement user registration
   - Set up database for user data

2. **KYC Verification**
   - Document upload functionality
   - Admin verification workflow
   - Status notifications

3. **Parking Slot Management**
   - Create spot listing form
   - Map integration
   - Image uploads

4. **Booking System**
   - Booking request flow
   - Payment integration
   - Time slot management

5. **XRPL Integration**
   - Smart contract deployment
   - Payment processing
   - Transaction history

## 📄 License

Private project for Park Chain platform.

## 🤝 Support

For issues and questions, contact the development team.

---

Built with ❤️ using Next.js, Web3Auth, and XRPL
