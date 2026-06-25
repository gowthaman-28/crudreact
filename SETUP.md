# Complete Project Setup Guide

## Quick Start (3 Steps)

### Step 1: Install Dependencies
```bash
npm install
```

### Step 2: Start Development Server (Terminal 1)
```bash
npm run dev
```
The app will open at `http://localhost:5173`

### Step 3: Start JSON Server (Terminal 2)
```bash
npm run server
```
Backend API runs at `http://localhost:3000`

---

## Detailed Setup Instructions

### System Requirements
- Node.js v14+ and npm v6+
- 2 terminal windows (one for dev server, one for JSON Server)

### Installation Steps

#### 1. Navigate to Project Directory
```bash
cd path/to/react-crud-app
```

#### 2. Install All Dependencies
```bash
npm install
```

Wait for installation to complete. You should see:
- react & react-dom
- react-router-dom
- axios
- bootstrap
- vite

#### 3. Start Development Environment

**Terminal 1 - Frontend Development Server:**
```bash
npm run dev
```

Expected output:
```
VITE v5.0.8  ready in 234 ms

➜  Local:   http://localhost:5173/
```

Browser should automatically open. If not, manually go to `http://localhost:5173`

**Terminal 2 - Backend JSON Server:**
```bash
npm run server
```

Expected output:
```
  ✔ Watching db.json

  ⬡ {^_^} ⬡ Booting up json-server
  ✔ Loading db.json
  ✔ Listening on port 3000
```

---

## Features Test Checklist

### ✓ Home Page
- [ ] Navigate to Home page
- [ ] See welcome message and features
- [ ] "View All Users" button works
- [ ] "Add New User" button works

### ✓ User List Page
- [ ] Navigate to Users list
- [ ] See all 5 sample users
- [ ] Search by name works
- [ ] Search by email works
- [ ] Edit button opens edit page
- [ ] Delete button shows confirmation

### ✓ Add User Page
- [ ] Navigate to "Add User"
- [ ] Fill form with valid data
- [ ] Submit creates new user
- [ ] Redirects to user list
- [ ] New user appears in table

### ✓ Validation
- [ ] Name field validation (required)
- [ ] Email field validation (format)
- [ ] Phone field validation (10 digits)
- [ ] Address field validation (required)

### ✓ Edit User Page
- [ ] Navigate to edit user
- [ ] Form pre-fills with user data
- [ ] Update user information
- [ ] Submit updates user
- [ ] Redirects to user list

### ✓ Delete User
- [ ] Click delete button
- [ ] Confirmation dialog appears
- [ ] Cancel closes dialog
- [ ] Confirm deletes user
- [ ] User removed from list

---

## Project File Structure Verification

Check that all files exist:

```
project/
├── src/
│   ├── components/
│   │   ├── Header.jsx ✓
│   │   ├── UserForm.jsx ✓
│   │   ├── UserTable.jsx ✓
│   │   ├── Alert.jsx ✓
│   │   ├── LoadingSpinner.jsx ✓
│   │   └── ConfirmDialog.jsx ✓
│   ├── pages/
│   │   ├── Home.jsx ✓
│   │   ├── UserListPage.jsx ✓
│   │   ├── AddUserPage.jsx ✓
│   │   ├── EditUserPage.jsx ✓
│   │   └── NotFoundPage.jsx ✓
│   ├── services/
│   │   └── userService.js ✓
│   ├── App.jsx ✓
│   ├── main.jsx ✓
│   └── index.css ✓
├── db.json ✓
├── index.html ✓
├── vite.config.js ✓
├── package.json ✓
├── .gitignore ✓
├── README.md ✓
└── SETUP.md ✓
```

---

## Troubleshooting

### Issue: "Cannot find module 'react'"
**Solution:** Run `npm install` again

### Issue: Port 3000 already in use
**Solution:** 
```bash
npx json-server --watch db.json --port 3001
```
Update `API_BASE_URL` in `src/services/userService.js` to `http://localhost:3001`

### Issue: Port 5173 already in use
**Solution:** Vite automatically uses next available port. Check terminal for actual URL.

### Issue: API calls failing
**Solution:** 
1. Verify JSON Server is running on port 3000
2. Check browser Network tab for API errors
3. Verify `db.json` file exists and has valid JSON

### Issue: Page not loading
**Solution:**
1. Clear browser cache (Ctrl+Shift+Delete)
2. Hard refresh (Ctrl+F5)
3. Check browser console for errors

### Issue: Form validation not working
**Solution:**
1. Check browser console for JavaScript errors
2. Verify `UserForm.jsx` component is imported correctly
3. Clear browser cache

---

## Running Tests Manually

### Test CRUD Operations:

#### Create Test:
1. Go to "Add User" page
2. Enter: Name: "Test User", Email: "test@example.com", Phone: "1111111111", Address: "Test Address"
3. Click "Create User"
4. Verify user appears in list

#### Read Test:
1. Go to "Users" page
2. Verify all 5 sample users display
3. Search for a user by name
4. Verify search filters results

#### Update Test:
1. Click Edit on any user
2. Change the name
3. Click "Update User"
4. Verify changes appear in list

#### Delete Test:
1. Click Delete on any user
2. Click Confirm in dialog
3. Verify user is removed from list

---

## Production Build

To create a production-ready build:

```bash
npm run build
```

Output: `dist/` folder with optimized files

To test production build:
```bash
npm run preview
```

---

## Development Tips

### Edit Components
- Components are in `src/components/`
- Changes auto-refresh with HMR (Hot Module Replacement)
- No need to restart dev server

### Edit Pages
- Pages are in `src/pages/`
- Routing is in `src/App.jsx`
- Add new routes in App.jsx Routes section

### Edit Styles
- Global styles: `src/index.css`
- Bootstrap classes used throughout
- Custom classes defined in index.css

### Edit API Calls
- All API logic in `src/services/userService.js`
- Uses Axios client
- Modify endpoints here for different backend

---

## Performance Notes

- React 18 with functional components and hooks
- Vite fast refresh for development
- Bootstrap 5 for responsive UI
- Axios for efficient HTTP requests
- JSON Server for mock API (development only)

---

## Next Steps

1. ✅ Install dependencies
2. ✅ Start dev server
3. ✅ Start JSON Server
4. ✅ Test all features
5. ✅ Customize as needed
6. ✅ Deploy to production

---

## Support Resources

- React Docs: https://react.dev
- Vite Docs: https://vitejs.dev
- Bootstrap Docs: https://getbootstrap.com/docs
- React Router: https://reactrouter.com
- Axios: https://axios-http.com
- JSON Server: https://github.com/typicode/json-server

---

**Ready to start? Run `npm install` and `npm run dev`! 🚀**
