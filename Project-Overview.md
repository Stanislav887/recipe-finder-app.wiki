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

## 📸 Screenshot

<img width="1152" height="738" alt="homePage" src="https://github.com/user-attachments/assets/6054f4ee-ca72-4b28-b144-cb2403cc248c" />



---

### 🍗 Beef / Chicken / Seafood Pages
- Fetch recipes from API by category
- Display recipes in responsive card layout
- Each card includes:
  - Meal image
  - Meal name
  - Subtitle (“Tap to view details”)
- Click card → navigates to Details page

## 📸 Screenshots

<img width="1152" height="735" alt="chickenPage" src="https://github.com/user-attachments/assets/0df4fd01-b5c2-4acf-9d1c-936124c6bd64" />

<img width="1152" height="741" alt="beefPage" src="https://github.com/user-attachments/assets/7aaaa777-ae53-472f-bdca-9111c5c04980" />

<img width="1152" height="736" alt="seafoodPage" src="https://github.com/user-attachments/assets/47d9fd20-d06c-4f98-982f-9f19703dc9af" />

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

## 📸 Screenshot

<img width="1152" height="740" alt="detailsPage" src="https://github.com/user-attachments/assets/e511ba5e-3281-468e-a955-a37929d9bb98" />

---

### ⭐ Favourites Page
- Stores favourite recipes locally using Ionic Storage
- Displays saved meals in card format
- Allows removal of favourites
- Shows empty state when no favourites exist

## 📸 Screenshot

<img width="1152" height="735" alt="favouritesPage" src="https://github.com/user-attachments/assets/5b8f84b9-71e6-420c-9bf6-0e2a1f3e126d" />

---

### ⚙ Settings Page
- Uses Capacitor Device plugin to access device information  
- Displays device-related details such as model, platform, and OS version  
- Demonstrates use of a native mobile feature that works on:  
  - 📱 Mobile devices  
  - 💻 Windows desktop

## 📸 Screenshot
  
<img width="1152" height="740" alt="settingsPage" src="https://github.com/user-attachments/assets/0271a80e-1976-49b5-9689-0a94f07b68d7" />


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