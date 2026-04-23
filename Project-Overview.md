# 🍽 Recipe Finder App

## 📌 Overview
The Recipe Finder App is a cross-platform Ionic + Angular application that allows users to browse, view, and save cooking recipes. Recipes are fetched from an external API and displayed in a clean, responsive mobile-first UI.

The app runs on:
- 📱 Mobile devices  
- 💻 Desktop (Windows / browser)

---

## 🧱 Tech Stack
- Angular (Standalone Components)
- Ionic Framework
- TypeScript
- Ionic Storage
- Angular Router
- HTTP Client (Observables)
- External API (TheMealDB)

---

## 🎯 Features

### 🏠 Home Page
- Displays recipe categories:
  - Chicken 🍗
  - Beef 🥩
  - Seafood 🐟
  - Favourites ⭐
- Each category navigates to a dedicated recipe list page

---

### 🍗 Beef / Chicken / Seafood Pages
- Fetch recipes from API by category
- Display recipes in responsive card layout
- Each card includes:
  - Meal image
  - Meal name
  - Subtitle (“Tap to view details”)
- Click card → navigates to Details page

---

### 📄 Details Page
- Displays full recipe information:
  - Meal image
  - Ingredients list
  - Cooking instructions
- Toggle sections (show/hide ingredients and instructions)
- Add/remove favourites using Ionic Storage
- Toast notification feedback:
  - “Added to favourites ❤️”
  - “Removed from favourites 💔”
- Navigation back to previous category page using router query params

---

### ⭐ Favourites Page
- Stores favourite recipes locally using Ionic Storage
- Displays saved meals in card format
- Allows removal of favourites
- Shows empty state when no favourites exist

---

### ⚙ Settings Page
- Uses Capacitor Device plugin to access device information  
- Displays device-related details such as model, platform, and OS version  
- Demonstrates use of a native mobile feature that works on:  
  - 📱 Mobile devices  
  - 💻 Windows desktop  

---

## 🔄 Navigation System
The app uses Angular Router for navigation:

- `/home` → Home page  
- `/chicken` → Chicken recipes  
- `/beef` → Beef recipes  
- `/seafood` → Seafood recipes  
- `/favourites` → Saved recipes  
- `/details/:id` → Recipe details  

### Example:
```ts
this.router.navigate(['/details', id], {
  queryParams: { returnUrl: '/chicken' }
});