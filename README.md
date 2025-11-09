# Alternative-Pinterest-Final (AsuStar)

<div align="center">

![AsuStar Logo](Logo.png)

**A modern, responsive Pinterest-inspired image gallery application built with vanilla JavaScript, HTML5, and CSS3.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-brightgreen)](https://alixx21.github.io/Alternative-Pinterest-Final/)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue)](https://github.com/alixx21/Alternative-Pinterest-Final)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

</div>

---

## 📋 Table of Contents

- [About](#-about)
- [Features](#-features)
- [Technologies](#-technologies)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Usage](#-usage)
- [API Integration](#-api-integration)
- [Local Storage](#-local-storage)
- [Responsive Design](#-responsive-design)
- [Dark Mode](#-dark-mode)
- [Team](#-team)
- [Deployment](#-deployment)
- [License](#-license)

---

## 🎯 About

**Alternative-Pinterest-Final** (also known as **AsuStar**) is an educational web application project developed for the AITU Web Technologies final exam. This project demonstrates modern web development practices, including responsive design, user authentication, local storage management, and external API integration.

The application provides a Pinterest-like experience where users can:
- Browse and search images from various categories
- Create accounts and manage profiles
- Save favorite images
- Rate images with a 5-star rating system
- Upload and customize images
- Switch between light and dark themes

---

## ✨ Features

### 🔐 Authentication System
- **User Registration (Sign Up)**
  - Name, email, phone number, and password fields
  - Comprehensive form validation
  - Email format validation
  - Phone number format validation (supports +7 format)
  - Password strength requirements (minimum 8 characters)
  - Password confirmation matching
  - Duplicate email detection

- **User Login (Sign In)**
  - Email and password authentication
  - Secure credential verification
  - Automatic session management
  - Redirect to profile page after login

- **User Profile**
  - Display user information (name, email, phone)
  - Avatar placeholder with user initials for new accounts
  - Statistics: Pins count, Followers, Following
  - User-specific favorites gallery
  - Profile data persistence in localStorage

### 🖼️ Image Management
- **Image Gallery**
  - Responsive grid layout
  - Category-based filtering (Anime, Art, Sport, Cars, Nature, Tech)
  - Search functionality with autocomplete
  - Image cards with hover effects
  - Click to view detailed image information

- **Image Details Page**
  - Full-size image display
  - Image metadata (title, description, author)
  - Rating system (1-5 stars)
  - Favorite button
  - Download functionality
  - Share functionality

- **Image Upload**
  - File upload with preview
  - Image information form (title, description)
  - User information form
  - Form validation
  - Image preview before submission

### ⭐ Rating System
- **Interactive Star Ratings**
  - 1-5 star rating scale
  - Visual feedback on hover
  - User-specific ratings
  - Average rating calculation
  - Rating count display
  - Ratings persist in localStorage

### 🔍 Search & Filter
- **Search Functionality**
  - Real-time search with autocomplete
  - Search by image title, description, category, or author
  - Integration with Unsplash API
  - Search suggestions dropdown
  - Highlighted search results

- **Category Filtering**
  - Filter buttons for each category
  - Smooth animations on filter change
  - Works on main page and profile page
  - Dynamic image loading from API

### 💾 Local Storage
- **Data Persistence**
  - User accounts storage
  - User-specific favorites (isolated per user)
  - Ratings storage with user association
  - Theme preference (light/dark mode)
  - Edited image data
  - Search history

### 🎨 Theme System
- **Light & Dark Modes**
  - Toggle between light and dark themes
  - Theme preference saved in localStorage
  - Smooth transitions between themes
  - Consistent styling across all pages
  - Optimized contrast for readability

### 📱 Responsive Design
- **Multi-Device Support**
  - Desktop (1920px+)
  - Tablet (768px - 1024px)
  - Mobile (320px - 767px)
  - Adaptive navigation menu
  - Responsive image grids
  - Touch-friendly interface

### 🎯 Additional Features
- **Progress Bar**
  - Scroll progress indicator
  - Visual feedback on page scroll

- **Toast Notifications**
  - User-friendly success/error messages
  - Non-intrusive notifications
  - Auto-dismiss after timeout

- **FAQ Section**
  - Accordion-style questions
  - Expandable answers
  - Smooth animations

- **Sidebar Navigation**
  - Collapsible sidebar menu
  - Quick access to categories
  - Smooth animations

---

## 🛠️ Technologies

### Frontend
- **HTML5**
  - Semantic markup
  - Accessibility features
  - SEO-friendly structure

- **CSS3**
  - Modern CSS features (Grid, Flexbox)
  - CSS animations and transitions
  - Custom properties (CSS variables)
  - Media queries for responsiveness
  - Optimized and organized code structure

- **JavaScript (ES6+)**
  - Vanilla JavaScript (no frameworks)
  - Modern ES6+ features
  - Async/await for API calls
  - Event delegation
  - DOM manipulation

- **jQuery 3.7.1**
  - DOM manipulation
  - Event handling
  - AJAX requests

- **Bootstrap 5.3.3**
  - Responsive grid system
  - UI components (modals, dropdowns, carousel)
  - Utility classes

### External Services
- **Unsplash API**
  - Image search functionality
  - Category-based image loading
  - High-quality stock photos
  - API key authentication

### Storage
- **LocalStorage API**
  - Client-side data persistence
  - User data storage
  - Favorites management
  - Ratings storage
  - Theme preferences

### Fonts
- **Google Fonts - Montserrat**
  - Modern, clean typography
  - Multiple font weights (300-700)

### Hosting
- **GitHub Pages**
  - Free static site hosting
  - Automatic deployment
  - HTTPS enabled

---

## 📁 Project Structure

```
Alternative-Pinterest-Final/
│
├── index.html              # Main page with image gallery
├── profile.html            # User profile page
├── detail.html             # Image detail page
├── upload.html             # Image upload page
├── about.html              # About us page
├── search.html             # Search results page
│
├── style.css               # Main stylesheet (optimized, no duplicates)
├── script.js               # Main JavaScript file (all functionality)
│
├── images/                 # Image assets
│   ├── Logo.png
│   ├── Anime*.jpg
│   ├── Art*.jpg
│   ├── Cars*.jpg
│   ├── Nature*.jpg
│   ├── Football*.jpg
│   ├── Tech*.jpg
│   └── [icons and assets]
│
├── sound/                 # Audio assets
│   └── click.wav
│
├── README.md              # This file
├── ИСПРАВЛЕНИЯ.md         # Fixes documentation (Russian)
├── ОЦЕНКА_ПРОЕКТА.md      # Project evaluation (Russian)
└── ФИНАЛЬНАЯ_ОЦЕНКА.md    # Final evaluation (Russian)
```

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for Unsplash API and CDN resources)
- A code editor (optional, for development)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/alixx21/Alternative-Pinterest-Final.git
   cd Alternative-Pinterest-Final
   ```

2. **Open the project**
   - Simply open `index.html` in your web browser
   - Or use a local development server:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```

3. **Access the application**
   - Open `http://localhost:8000` in your browser
   - Or directly open `index.html` file

### Configuration

The application uses Unsplash API for image search. The API key is already configured in the code. If you need to use your own API key:

1. Get a free API key from [Unsplash Developers](https://unsplash.com/developers)
2. Replace the API key in `script.js`:
   ```javascript
   const ACCESS_KEY = "YOUR_API_KEY_HERE";
   ```

---

## 📖 Usage

### For Users

1. **Registration**
   - Click "Log-in" button in the header
   - Switch to "Sign Up" tab
   - Fill in the registration form
   - Click "Sign Up" to create an account

2. **Login**
   - Click "Log-in" button
   - Enter your email and password
   - Click "Log In"

3. **Browse Images**
   - Scroll through the main gallery
   - Use category buttons to filter images
   - Use search bar to find specific images
   - Click on any image to view details

4. **Save Favorites**
   - Click the heart icon on any image
   - View saved images in your profile

5. **Rate Images**
   - Click on stars (1-5) below any image
   - Your rating will be saved and displayed

6. **Upload Images**
   - Navigate to "Upload" page
   - Fill in the upload form
   - Select an image file
   - Click "Upload Photo"

7. **Switch Theme**
   - Go to Settings dropdown
   - Click "Toggle Dark Mode"

### For Developers

#### Key Functions

**Authentication:**
- `initUsersStorage()` - Initialize user storage
- `saveUser(user)` - Save new user
- `getUserByEmail(email)` - Get user by email
- `setCurrentUser(user)` - Set current logged-in user
- `getCurrentUser()` - Get current user
- `logout()` - Log out current user

**Favorites:**
- `getUserFavorites(userId)` - Get user's favorites
- `addToUserFavorites(userId, imageData)` - Add to favorites
- `removeFromUserFavorites(userId, imageSrc)` - Remove from favorites
- `isInUserFavorites(userId, imageSrc)` - Check if in favorites

**Ratings:**
- `initRatingsStorage()` - Initialize ratings storage
- `saveRating(imageKey, rating, userId)` - Save rating
- `getRating(imageKey)` - Get rating data
- `getUserRating(imageKey, userId)` - Get user's rating
- `renderRatingStars(container, imageKey, currentRating, canRate)` - Render stars

**API:**
- `loadImages(category)` - Load images by category from Unsplash
- Search functionality integrated with Unsplash API

---

## 🔌 API Integration

### Unsplash API

The application integrates with [Unsplash API](https://unsplash.com/developers) to provide dynamic image content.

**Endpoints Used:**
- `https://api.unsplash.com/search/photos` - Search images by query

**Features:**
- Search images by keyword
- Load images by category
- Display up to 12 images per request
- Image metadata (description, author, URLs)

**Example Usage:**
```javascript
const ACCESS_KEY = "YOUR_API_KEY";
const url = `https://api.unsplash.com/search/photos?query=${query}&client_id=${ACCESS_KEY}&per_page=12`;
const res = await fetch(url);
const data = await res.json();
```

---

## 💾 Local Storage

The application uses browser's localStorage for data persistence:

### Storage Keys

- `users` - Array of all registered users
- `currentUser` - Currently logged-in user object
- `favorites_{email}` - User-specific favorites (e.g., `favorites_user@example.com`)
- `ratings` - Object containing all image ratings
- `theme` - Current theme preference (`light` or `dark`)
- `editedImages` - Customized image data

### Data Structure

**User Object:**
```javascript
{
  name: "John Doe",
  email: "john@example.com",
  phone: "+7 (XXX) XXX-XX-XX",
  password: "hashed_password",
  avatar: "path/to/avatar.jpg"
}
```

**Rating Object:**
```javascript
{
  "image_url": {
    ratings: [
      { userId: "user@example.com", rating: 5, date: "2025-01-01T00:00:00.000Z" }
    ],
    average: 4.5,
    count: 10
  }
}
```

---

## 📱 Responsive Design

The application is fully responsive and optimized for all device sizes:

### Breakpoints

- **Mobile**: < 768px
  - Single column layout
  - Collapsed navigation menu
  - Stacked buttons
  - Optimized image sizes

- **Tablet**: 768px - 1024px
  - Two-column layout
  - Expanded navigation
  - Medium-sized images

- **Desktop**: > 1024px
  - Three-column layout
  - Full navigation
  - Large images
  - Sidebar visible

### Responsive Features

- Flexible grid system
- Adaptive typography
- Touch-friendly buttons
- Optimized image loading
- Mobile-first approach

---

## 🌙 Dark Mode

The application features a comprehensive dark mode implementation:

### Features

- **Toggle Button**: Available in Settings dropdown
- **Persistence**: Theme preference saved in localStorage
- **Smooth Transitions**: Animated theme switching
- **Complete Coverage**: All pages support dark mode
- **Optimized Colors**: High contrast for readability

### Color Scheme

**Light Mode:**
- Background: #fafafa
- Cards: #ffffff
- Text: #222222

**Dark Mode:**
- Background: #121212
- Cards: #1e1e1e
- Text: #e0e0e0

---

## 👥 Team

**Team "Creatives"**

- **Meirzhan** - Frontend Developer
- **Alikhan** - Designer & UI

**Project Information:**
- **Institution**: AITU (Astana IT University)
- **Course**: Web Technologies
- **Project Type**: Final Exam Project
- **Year**: 2025

---

## 🚀 Deployment

### GitHub Pages

The application is deployed on GitHub Pages:

**Live URL:** [https://alixx21.github.io/Alternative-Pinterest-Final/](https://alixx21.github.io/Alternative-Pinterest-Final/)

**Deployment Steps:**

1. Push code to GitHub repository
2. Go to repository Settings
3. Navigate to Pages section
4. Select source branch (usually `main` or `master`)
5. Select root folder
6. Save changes
7. Wait for deployment (usually takes 1-2 minutes)

### Custom Domain (Optional)

You can also deploy to a custom domain:
1. Add `CNAME` file with your domain name
2. Configure DNS settings
3. Update GitHub Pages settings

---

## 📝 Form Validation

All forms include comprehensive validation:

### Sign Up Form
- ✅ Name: Required field
- ✅ Email: Required, format validation
- ✅ Phone: Optional, format validation (+7 format)
- ✅ Password: Required, minimum 8 characters
- ✅ Confirm Password: Required, must match password

### Login Form
- ✅ Email: Required, format validation
- ✅ Password: Required field

### Upload Form
- ✅ Name: Required
- ✅ Email: Required, format validation
- ✅ Password: Required, minimum 8 characters
- ✅ Confirm Password: Required, must match
- ✅ Title: Required
- ✅ Description: Required
- ✅ Image File: Required

### Contact Form
- ✅ Name: Required
- ✅ Email: Required, format validation
- ✅ Message: Required, minimum 10 characters

---

## 🎯 Key Features Summary

| Feature | Status | Description |
|---------|--------|-------------|
| Responsive Design | ✅ | Fully responsive across all devices |
| Light/Dark Mode | ✅ | Theme switching with persistence |
| User Authentication | ✅ | Sign Up and Log In functionality |
| User Profiles | ✅ | Profile page with user data |
| Image Gallery | ✅ | Category-based image display |
| Search Functionality | ✅ | Real-time search with autocomplete |
| Favorites System | ✅ | User-specific favorites storage |
| Rating System | ✅ | 1-5 star ratings with persistence |
| Image Upload | ✅ | Upload with preview and validation |
| External API | ✅ | Unsplash API integration |
| Form Validation | ✅ | Comprehensive validation on all forms |
| Local Storage | ✅ | Data persistence across sessions |

---

## 🔒 Security Notes

⚠️ **Important**: This is an educational project. For production use, consider:

- Server-side authentication
- Password hashing (bcrypt, argon2)
- HTTPS encryption
- CSRF protection
- Input sanitization
- Rate limiting
- API key security

---

## 📄 License

This project is created for educational purposes as part of the AITU Web Technologies course.

---

## 🤝 Contributing

This is an educational project. Contributions are welcome for learning purposes.

---

## 📧 Contact

- **GitHub**: [alixx21](https://github.com/alixx21)
- **Repository**: [Alternative-Pinterest-Final](https://github.com/alixx21/Alternative-Pinterest-Final)

---

## 🙏 Acknowledgments

- [Unsplash](https://unsplash.com) for providing free high-quality images
- [Bootstrap](https://getbootstrap.com) for the responsive framework
- [Google Fonts](https://fonts.google.com) for typography
- AITU for the educational opportunity

---

<div align="center">

**Made with ❤️ by Team "Creatives"**

⭐ Star this repo if you find it helpful!

</div>
