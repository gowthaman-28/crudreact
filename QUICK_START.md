# 🚀 Quick Start Guide

## One-Minute Setup

### 1️⃣ Install Dependencies
```bash
npm install
```

### 2️⃣ Open Two Terminals

**Terminal 1 - Start React Dev Server:**
```bash
npm run dev
```
→ Opens automatically at http://localhost:5173

**Terminal 2 - Start JSON Server (Backend):**
```bash
npm run server
```
→ Backend runs at http://localhost:3000

### 3️⃣ You're Done! 🎉

Both servers are now running. The app is fully functional!

---

## What You Can Do

### 👥 View Users
- Click "Users" in navbar → See all users in table

### ➕ Add New User
- Click "Add User" → Fill form → Submit
- Required: Name, Email, Phone, Address
- Form validates automatically

### ✏️ Edit User
- Click Edit button on any user → Update info → Save

### 🗑️ Delete User
- Click Delete button → Confirm → User removed

### 🔍 Search Users
- Type in search box → Filters by name/email instantly

---

## Sample Users Already in Database

1. John Doe - john.doe@example.com
2. Jane Smith - jane.smith@example.com
3. Michael Johnson - michael.johnson@example.com
4. Sarah Williams - sarah.williams@example.com
5. Robert Brown - robert.brown@example.com

---

## File Structure Created

```
project/
├── src/
│   ├── components/          (6 reusable components)
│   ├── pages/               (5 pages)
│   ├── services/            (API service)
│   ├── App.jsx              (Main app with routing)
│   ├── main.jsx             (Entry point)
│   └── index.css            (Styles)
├── db.json                  (Database)
├── package.json             (Dependencies)
├── vite.config.js           (Vite config)
├── index.html               (HTML template)
├── README.md                (Full documentation)
├── SETUP.md                 (Detailed setup)
└── QUICK_START.md          (This file)
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| "npm: command not found" | Install Node.js from nodejs.org |
| Port 3000 in use | Change to port 3001 in JSON Server |
| API calls fail | Check both servers are running |
| Page shows error | Clear cache (Ctrl+Shift+Delete) |
| "Cannot find module" | Run `npm install` again |

---

## Common Commands

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Start JSON Server (in different terminal)
npm run server

# Build for production
npm run build

# Preview production build
npm run preview
```

---

## Technology Stack

- **React 18** - UI Framework
- **Vite 5** - Build tool (3x faster than Webpack)
- **Bootstrap 5** - Styling
- **React Router 6** - Navigation
- **Axios** - API calls
- **JSON Server** - Mock backend

---

## Key Features Included

✅ Add/Edit/Delete users
✅ Search functionality
✅ Form validation
✅ Success/error messages
✅ Confirmation dialogs
✅ Loading spinners
✅ Responsive design
✅ Bootstrap styling
✅ Complete routing

---

## Next Steps

1. ✅ Run `npm install`
2. ✅ Run `npm run dev` (Terminal 1)
3. ✅ Run `npm run server` (Terminal 2)
4. ✅ Open http://localhost:5173
5. ✅ Test all features
6. ✅ Explore code in `src/` folder
7. ✅ Customize as needed

---

## Need More Details?

- See **README.md** for complete documentation
- See **SETUP.md** for detailed setup guide
- Check code comments in `src/` files

---

**You're all set! Start building! 🎉**
