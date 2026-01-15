# 🎬 MovieSuggester

## Objective / Abstract
**MovieSuggester** is a modern React-based web application designed to help users discover popular movies, search for titles in real time, and manage a personalized list of favorites. 

The application leverages **The Movie Database (TMDB) API** to fetch up-to-date movie information, providing a smooth and responsive user experience.

---

## 📱 Application Summary
Built with **React (Vite)**, the app follows a clean, modular architecture. It allows users to:
* Browse trending movies.
* Perform searches across the TMDB database.
* Save favorite movies that persist across sessions using **LocalStorage**.

---

## ✨ Key Features

### 🎞️ Movie Browsing
* Displays popular movies fetched directly from TMDB.
* Shows essential metadata: movie poster, title, and release year.

### 🔍 Search Functionality
* Real-time search by title using the TMDB Search API.
* Loading and error state handling for a better UX.
* Automatic input clearing after submission.

### ❤️ Favorites System
* Toggle movies in and out of your favorites list.
* Visual indicators (heart icons) for favorited items.
* **Data Persistence:** Uses `localStorage` to ensure your list remains after a page refresh.

### 🧭 Navigation
* **Home Page:** Discovery and search hub.
* **Favorites Page:** A dedicated view for your saved movies.
* Powered by `react-router-dom` for seamless transitions.

---

## 🏗️ Project Structure

```text
MovieSuggester/
│
├── src/
│   ├── components/     # Reusable UI elements (MovieCard, NavBar)
│   ├── context/        # MovieContext for global state management
│   ├── css/            # Custom styling
│   ├── pages/          # Page views (Home, Favourites)
│   ├── services/       # API integration logic (api.js)
│   ├── App.jsx         # Main application routing
│   └── main.jsx        # Entry point
│
├── package.json
└── vite.config.js

🚀 Installation & Setup
1. Clone the Repository
Bash

git clone [https://github.com/YOUR_USERNAME/MovieSuggester.git](https://github.com/YOUR_USERNAME/MovieSuggester.git)
cd MovieSuggester
2. Install Dependencies
Bash

npm install
3. Configure Environment Variables
Create a .env file in the root directory and add your TMDB API key:

Code snippet

VITE_TMDB_API_KEY=your_api_key_here
4. Run the Application
Bash

npm run dev
💡 Future Enhancements
[ ] Movie Details Page: Deep-dive into plot summaries and cast info.

[ ] Ratings & Reviews: Integrated user feedback.

[ ] Infinite Scrolling: Dynamic pagination for the home feed.

[ ] Toast Notifications: Feedback for adding/removing favorites.

📚 Resources
TMDB API Documentation

React Documentation

Vite Documentation
