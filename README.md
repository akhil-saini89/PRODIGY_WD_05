# PRODIGY_WD_05
 Blue Gradient Square Circle with gradient Blue Gradient Square Circle with gradient Blue Gradient Square Build a web page that fetches weather data from a weather API based on the user's location or a user-inputted location. Display the current weather conditions, temperature, and other relevant information.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Weather App</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: linear-gradient(to bottom right, #4facfe, #00f2fe);
      color: white;
      text-align: center;
      padding: 40px;
    }
    h1 {
      font-size: 2.5rem;
      margin-bottom: 20px;
    }
    .weather-box {
      background-color: rgba(255, 255, 255, 0.15);
      padding: 30px;
      border-radius: 15px;
      display: inline-block;
      min-width: 300px;
    }
    input[type="text"] {
      padding: 10px;
      font-size: 1em;
      border: none;
      border-radius: 8px;
      margin-right: 10px;
    }
    button {
      padding: 10px 15px;
      font-size: 1em;
      border: none;
      border-radius: 8px;
      background-color: #ffffff;
      color: #007bff;
      cursor: pointer;
    }
    .info {
      margin-top: 20px;
    }
    img {
      width: 80px;
    }
  </style>
</head>
<body>
  <h1>🌦️ Weather Finder</h1>
  <div class="weather-box">
    <input type="text" id="cityInput" placeholder="Enter city name" />
    <button onclick="getWeather()">Search</button>
    <button onclick="getLocationWeather()">📍 Current Location</button>

    <div id="weatherInfo" class="info"></div>
  </div>

  <script>
    const apiKey = "YOUR_API_KEY"; // Replace with your OpenWeatherMap API key

    function getWeather() {
      const city = document.getElementById("cityInput").value.trim();
      if (!city) {
        alert("Please enter a city name.");
        return;
      }
      fetchWeatherData(`https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`);
    }

    function getLocationWeather() {
      if (navigator.geolocation) {
        navigator.geolocation.getCurrentPosition(
          position => {
            const { latitude, longitude } = position.coords;
            fetchWeatherData(`https://api.openweathermap.org/data/2.5/weather?lat=${latitude}&lon=${longitude}&appid=${apiKey}&units=metric`);
          },
          () => alert("Location access denied.")
        );
      } else {
        alert("Geolocation not supported.");
      }
    }

    function fetchWeatherData(url) {
      fetch(url)
        .then(response => {
          if (!response.ok) throw new Error("Weather data not found.");
          return response.json();
        })
        .then(data => {
          const weatherDiv = document.getElementById("weatherInfo");
          const { name, sys, main, weather } = data;
          const iconUrl = `https://openweathermap.org/img/wn/${weather[0].icon}@2x.png`;

          weatherDiv.innerHTML = `
            <h2>${name}, ${sys.country}</h2>
            <img src="${iconUrl}" alt="${weather[0].description}" />
            <p><strong>${weather[0].main}</strong> - ${weather[0].description}</p>
            <p>🌡️ Temperature: ${main.temp} °C</p>
            <p>💧 Humidity: ${main.humidity}%</p>
          `;
        })
        .catch(error => {
          document.getElementById("weatherInfo").innerHTML = `<p style="color: #ffdddd;">${error.message}</p>`;
        });
    }
  </script>
</body>
</html>
