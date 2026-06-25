# React CRUD Application

A complete, professional React CRUD (Create, Read, Update, Delete) application built with React.js, Vite, and Bootstrap 5. This project includes a fully functional user management system with form validation, search functionality, and a mock backend using JSON Server.

## Features

✅ **Complete CRUD Operations** - Create, Read, Update, and Delete user records
✅ **Form Validation** - Real-time validation for all form fields (Name, Email, Phone, Address)
✅ **Search Functionality** - Search users by name or email
✅ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
✅ **Bootstrap UI** - Professional, modern interface using Bootstrap 5
✅ **React Router** - Client-side routing for smooth navigation
✅ **Axios API Client** - Efficient HTTP requests with error handling
✅ **Loading Spinners** - User-friendly loading indicators
✅ **Confirmation Dialogs** - Safety confirmation before deleting users
✅ **Success/Error Messages** - Clear feedback for all user actions
✅ **JSON Server** - Mock backend for development

## Technology Stack

- **Frontend**: React 18.2.0 (Functional Components & Hooks)
- **Build Tool**: Vite 5.0.8
- **Routing**: React Router DOM 6.20.0
- **HTTP Client**: Axios 1.6.2
- **UI Framework**: Bootstrap 5.3.2
- **Backend**: JSON Server 0.17.4 (Mock API)

## Project Structure

```
project/
├── src/
│   ├── components/
│   │   ├── Header.jsx              # Navigation bar
│   │   ├── UserForm.jsx            # User form with validation
│   │   ├── UserTable.jsx           # Users table display
│   │   ├── Alert.jsx               # Alert messages
│   │   ├── LoadingSpinner.jsx      # Loading indicator
│   │   └── ConfirmDialog.jsx       # Delete confirmation dialog
│   ├── pages/
│   │   ├── Home.jsx                # Home page
│   │   ├── UserListPage.jsx        # View all users
│   │   ├── AddUserPage.jsx         # Create new user
│   │   ├── EditUserPage.jsx        # Edit existing user
│   │   └── NotFoundPage.jsx        # 404 page
│   ├── services/
│   │   └── userService.js          # API calls with Axios
│   ├── App.jsx                     # Main app with routing
│   ├── main.jsx                    # React entry point
│   └── index.css                   # Global styles
├── db.json                         # JSON Server database
├── index.html                      # HTML entry point
├── vite.config.js                  # Vite configuration
├── package.json                    # Dependencies
├── .gitignore                      # Git ignore rules
└── README.md                       # This file
```

## Installation & Setup

### Prerequisites
- Node.js (v14.0.0 or higher)
- npm (v6.0.0 or higher)

### Step 1: Install Dependencies

```bash
npm install
```

This will install all required packages:
- react & react-dom
- react-router-dom
- axios
- bootstrap
- vite & @vitejs/plugin-react

### Step 2: Start the Development Server

Open one terminal and run:

```bash
npm run dev
```

This will start the Vite development server at `http://localhost:5173`

### Step 3: Start JSON Server (Backend)

Open another terminal and run:

```bash
npm run server
```

Or use json-server directly if installed globally:

```bash
npx json-server --watch db.json --port 3000
```

The JSON Server will run at `http://localhost:3000`

### Step 4: Access the Application

Open your browser and navigate to:
```
http://localhost:5173
```

## Usage Guide

### Home Page
- Landing page with welcome message and feature overview
- Quick access buttons to view users or add new user

### User List Page
- View all users in a responsive table
- **Search Feature**: Search users by name or email in real-time
- **Edit Button**: Click to edit any user's information
- **Delete Button**: Click to delete a user (with confirmation dialog)

### Add User Page
- Form to create a new user
- **Fields**: Name, Email, Phone, Address
- **Validation**: All fields are required and validated
  - Email must be valid format
  - Phone must be 10 digits
- Successful submission redirects to user list

### Edit User Page
- Form to update existing user information
- Pre-filled with current user data
- Same validation as Add User form
- Successful update redirects to user list

### User Fields

Each user record contains:
- **ID**: Unique identifier (auto-generated)
- **Name**: Full name (required)
- **Email**: Email address (required, must be valid)
- **Phone**: Phone number (required, 10 digits)
- **Address**: Full address (required)

## API Endpoints

The application uses the following JSON Server endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users` | Get all users |
| GET | `/users/:id` | Get user by ID |
| POST | `/users` | Create new user |
| PUT | `/users/:id` | Update user |
| DELETE | `/users/:id` | Delete user |
| GET | `/users?q=searchterm` | Search users |

## Available Scripts

### Development

```bash
npm run dev
```
Starts the development server with hot module replacement (HMR)

### Build for Production

```bash
npm run build
```
Creates an optimized production build in the `dist/` folder

### Preview Production Build

```bash
npm run preview
```
Previews the production build locally

### Start JSON Server

```bash
npm run server
```
Starts the JSON Server on port 3000

## Form Validation

The application includes comprehensive form validation:

### Name Field
- Required field
- Must not be empty

### Email Field
- Required field
- Must be valid email format (e.g., user@example.com)

### Phone Field
- Required field
- Must contain exactly 10 digits
- Automatically filters out non-numeric characters

### Address Field
- Required field
- Must not be empty

Validation errors are displayed instantly when the user leaves a field or attempts to submit. Error messages clear when the user starts typing corrections.

## Error Handling

The application handles various error scenarios:

- **Network Errors**: Display user-friendly error messages
- **Validation Errors**: Real-time field validation with error messages
- **API Errors**: Catch and display server-side errors
- **Page Not Found**: 404 page for invalid routes
- **Delete Confirmation**: Prevents accidental deletion with confirmation dialog

## Styling

The application uses Bootstrap 5 for styling with custom CSS enhancements:

- Responsive grid layout
- Bootstrap components: Navbar, Cards, Tables, Forms, Buttons, Modals
- Custom CSS for gradient effects and smooth transitions
- Mobile-first responsive design

## Database (db.json)

Sample data included with 5 users:

1. John Doe - john.doe@example.com
2. Jane Smith - jane.smith@example.com
3. Michael Johnson - michael.johnson@example.com
4. Sarah Williams - sarah.williams@example.com
5. Robert Brown - robert.brown@example.com

You can add more users through the application interface.

## Performance Optimization

- Lazy state updates with React Hooks
- Efficient search filtering on client-side
- Bootstrap CDN for optimized styling
- Vite's fast module replacement during development

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Troubleshooting

### Port 3000 Already in Use
```bash
# Use a different port for JSON Server
npx json-server --watch db.json --port 3001
```

Update the `API_BASE_URL` in `src/services/userService.js` accordingly.

### Port 5173 Already in Use
```bash
# Vite will automatically use the next available port
npm run dev
```

### CORS Issues
If you encounter CORS errors, ensure:
1. JSON Server is running on `http://localhost:3000`
2. The API_BASE_URL in userService.js is correctly set

### Module Not Found Errors
Run `npm install` again to ensure all dependencies are installed

## Building for Production

To create a production build:

```bash
npm run build
```

This generates an optimized build in the `dist/` folder. You can then deploy this folder to any static hosting service (Netlify, Vercel, GitHub Pages, etc.).

## Future Enhancements

- User authentication and authorization
- Database persistence
- User profile pictures
- Bulk operations
- Export to CSV/PDF
- Advanced filtering and sorting
- Dark mode theme
- Pagination for large datasets

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please check:
1. Ensure all dependencies are installed: `npm install`
2. Ensure both development server and JSON Server are running
3. Check browser console for detailed error messages
4. Verify API endpoints in `src/services/userService.js`

## Author

Created as a comprehensive React learning project demonstrating modern React development practices with Vite and Bootstrap.

---

**Happy Coding! 🚀**
