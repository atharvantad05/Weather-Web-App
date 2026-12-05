# 🌦️ AeroPulse — Real-Time Weather Forecast Web Application

A modern, responsive weather dashboard built with **HTML5**, **CSS3**, and **Vanilla JavaScript (ES6+)**. Powered by a live REST Weather API, it delivers real-time weather conditions, multi-day forecasts, and automatic geolocation detection with dynamic UI updates.

---

## ✨ Features

- **Real-Time Weather Data:** Fetches live temperature, "feels like" temperature, humidity, wind speed, and atmospheric pressure via REST API.
- **Global City Search:** Search weather conditions for any city worldwide with instant results and graceful error handling for invalid city names.
- **Auto Geolocation:** Detects the user's current location using the browser's Geolocation API to display local weather upon load.
- **Dynamic UI & Icons:** Automatically updates weather icons and background themes based on current weather conditions (sunny, rainy, cloudy, night, etc.).
- **Unit Conversion:** Easily toggle between **Celsius (°C)** and **Fahrenheit (°F)**.
- **Responsive Design:** Mobile-first layout built with CSS Grid and Flexbox for seamless viewing on desktops, tablets, and smartphones.

---

## 🛠️ Tech Stack

- **HTML5** — Semantic structure and accessible form controls
- **CSS3** — Custom properties, Flexbox/Grid layouts, glassmorphism/card styling, and responsive media queries
- **JavaScript (ES6+)** — Asynchronous `Fetch API` (`async/await`), Geolocation API, dynamic DOM manipulation, and error handling
- **Weather API** — OpenWeatherMap API (or WeatherAPI)

---

## 📂 Project Structure

```text
weather-app/
├── index.html      # Main HTML structure
├── style.css       # Styling, themes, and responsive layout
├── script.js       # API fetching, geolocation, and DOM updates
└── README.md       # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
You will need a free API key from [OpenWeatherMap](https://openweathermap.org) (or your chosen weather provider).

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate to the project directory:**
   ```bash
   cd your-weather-repo
   ```
3. **Add your API key:**
   Open `script.js` and replace the placeholder with your actual API key:
   ```javascript
   const API_KEY = "YOUR_API_KEY_HERE";
   ```
4. **Launch the app:**
   Open `index.html` in your browser or run it via the **VS Code Live Server** extension.

---

## 💡 Future Enhancements

- [ ] 5-day / hourly forecast interactive chart
- [ ] Air Quality Index (AQI) and UV index metrics
- [ ] Search history saved in `LocalStorage`
- [ ] Search autocomplete suggestions

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

##  📬 Contact
- LinkedIn: www.linkedin.com/in/atharvantad
- GitHub: https://github.com/atharvantad05
