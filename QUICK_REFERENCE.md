# Quick Reference Guide - Park Chain

## 🚀 Quick Start Commands

```bash
# First time setup
./setup.sh

# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## 🔑 Key File Locations

| Purpose | File Path |
|---------|-----------|
| Web3Auth Config | `lib/web3/web3auth.ts` |
| Auth Context | `lib/web3/Web3AuthProvider.tsx` |
| Login Page | `app/(auth)/login/page.tsx` |
| Signup Page | `app/(auth)/signup/page.tsx` |
| Admin Dashboard | `app/(protected)/admin/dashboard/page.tsx` |
| Seller Dashboard | `app/(protected)/seller/dashboard/page.tsx` |
| Middleware | `middleware.ts` |
| Types | `types/index.d.ts` |
| Environment | `.env.local` |

## 🎨 Color Palette

```css
Primary Dark: #111827
Background: #F2F2F2
Secondary: #D8D8D8
Sidebar: #A0A0A0
White: #FFFFFF
```

## 🔐 Authentication Hook Usage

```typescript
import { useWeb3Auth } from '@/lib/web3/Web3AuthProvider';

function MyComponent() {
  const { user, isLoading, isAuthenticated, login, logout } = useWeb3Auth();
  
  // Check if user is logged in
  if (isAuthenticated) {
    console.log('User:', user);
  }
  
  // Login with role
  await login('seller'); // or 'admin'
  
  // Logout
  await logout();
}
```

## 🛣️ Routes

### Public Routes
- `/` - Home (redirects to login)
- `/login` - Login page
- `/signup` - Signup page

### Protected Routes (Admin)
- `/admin/dashboard` - Admin dashboard
- `/admin/users` - User management (placeholder)
- `/admin/verification` - Seller verification (placeholder)
- `/admin/feedback` - Feedback management (placeholder)
- `/admin/settings` - Settings (placeholder)

### Protected Routes (Seller)
- `/seller/dashboard` - Seller dashboard
- `/seller/spots` - Spot management (placeholder)
- `/seller/bookings` - Bookings (placeholder)
- `/seller/approvals` - Approvals (placeholder)
- `/seller/reviews` - Reviews (placeholder)

## 🧩 Component Structure

### Layout Hierarchy
```
RootLayout (app/layout.tsx)
  └── Web3AuthProvider
      ├── Auth Pages (login, signup)
      └── Protected Routes
          ├── AdminLayout
          │   └── Admin Pages
          └── SellerLayout
              └── Seller Pages
```

## 📝 Type Definitions

```typescript
// User types
type UserRole = 'admin' | 'seller' | 'driver';

interface User {
  id: string;
  walletAddress: string;
  email?: string;
  name?: string;
  role: UserRole;
  isVerified?: boolean;
  createdAt: Date;
}

// Auth state
interface AuthState {
  user: User | null;
  isLoading: boolean;
  isAuthenticated: boolean;
}
```

## 🔧 Environment Variables

```env
# Required
NEXT_PUBLIC_WEB3AUTH_CLIENT_ID=your_client_id

# Get from: https://dashboard.web3auth.io/
```

## 🎯 Common Tasks

### Add a New Protected Route
1. Create page in `app/(protected)/[role]/[page]/page.tsx`
2. Add navigation item to respective layout
3. Middleware automatically protects it

### Change Color Theme
1. Update values in component files
2. Or add to `tailwind.config.js` for global changes

### Add New User Role
1. Update `UserRole` type in `types/index.d.ts`
2. Add role case in middleware
3. Create new layout and dashboard
4. Add role selection in login/signup

### Customize Dashboard
1. Edit `app/(protected)/[role]/dashboard/page.tsx`
2. Add/remove stat cards
3. Modify grid layouts
4. Connect to real API data

## 🐛 Debugging Tips

### Web3Auth Not Working
```bash
# Check Client ID
cat .env.local

# Check browser console
# Look for Web3Auth errors

# Verify redirect URI
# Must match dashboard settings
```

### Middleware Not Working
```bash
# Check cookies in browser DevTools
# Application → Cookies → localhost

# Clear cookies and re-login
# Clear cache
```

### Build Errors
```bash
# Clear Next.js cache
rm -rf .next

# Reinstall dependencies
rm -rf node_modules
npm install --legacy-peer-deps

# Check TypeScript errors
npm run build
```

## 📱 Testing Checklist

- [ ] Can access login page
- [ ] Can select role (admin/seller)
- [ ] Web3Auth modal opens
- [ ] Can authenticate successfully
- [ ] Redirected to correct dashboard
- [ ] Dashboard shows mock data
- [ ] Sidebar navigation works
- [ ] Can access all nav items
- [ ] Logout works correctly
- [ ] Session persists on refresh
- [ ] Middleware blocks wrong roles
- [ ] UI is responsive

## 🔗 Useful Links

- **Web3Auth Dashboard**: https://dashboard.web3auth.io/
- **Web3Auth Docs**: https://web3auth.io/docs/
- **XRPL Docs**: https://xrpl.org/docs/
- **Next.js Docs**: https://nextjs.org/docs
- **Tailwind CSS**: https://tailwindcss.com/docs

## 📞 Support

For issues:
1. Check SETUP_GUIDE.md
2. Review IMPLEMENTATION_SUMMARY.md
3. Check console for errors
4. Verify environment variables
5. Contact development team

## 🎓 Learning Resources

- Web3Auth integration: `lib/web3/web3auth.ts`
- React Context pattern: `lib/web3/Web3AuthProvider.tsx`
- Next.js middleware: `middleware.ts`
- Protected routes: `components/custom/ProtectedRoute.tsx`
- Dashboard layouts: `app/(protected)/*/layout.tsx`

---

**Quick Start**: `./setup.sh` → Add Client ID → `npm run dev` → http://localhost:3000
