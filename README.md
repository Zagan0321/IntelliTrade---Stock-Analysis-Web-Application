# IntelliTrade - Stock Analysis Web Application

IntelliTrade is a sleek, lightweight, client-side web application designed to track real-time market data, generate critical financial indicators, and provide automated price trend projections for stocks. 

Built with vanilla JavaScript and styled with a clean, responsive layout, it interfaces directly with the Twelve Data API to provide traders with up-to-date visual data streams without requiring heavy backend servers.

---

## Features

* **Smart Ticker Search Auto-Complete:** Dynamically queries available stock assets as you type with built-in debouncing (300ms) to optimize API call overhead.
* **Real-Time Dashboards:** Displays current close prices, daily percentage change indicators color-coded by performance (green for gains, red for losses), and exact tracking timestamps.
* **Advanced Multi-Axis Visualization:** Multi-layered stock chart displaying prices, moving averages, relative strength, trend lines, and volume bars simultaneously.
* **Interactive Chart Controls:** Supports dynamic mouse-wheel zooming and touch/drag panning along the timeline with a native reset option.

---

## Technical Analysis & Mathematical Indicators

The application reads the previous 100 daily trading records to calculate and plot three key market metrics:

### 1. 20-Day Moving Average (MA20)
* **Purpose:** Smooths out short-term price fluctuations to expose underlying long-term support levels.
* **Formula:** The mathematical mean calculated over a rolling 20-day timeframe window:
  $$\text{MA20} = \frac{1}{20}\sum_{i=1}^{20} \text{Price}_i$$

### 2. Relative Strength Index (RSI - 14 Period)
* **Purpose:** Tracks momentum to identify overbought (>70) and oversold (<30) thresholds on an isolated secondary axis.
* **Formula:** Compares the magnitude of recent gains against recent losses over a 14-day history split:
  $$\text{RSI} = 100 - \frac{100}{1 + \left(\frac{\text{Sum of Gains}}{\text{Sum of Losses}}\right)}$$

### 3. Linear Regression Trend Prediction
* **Purpose:** Plots a predictive linear best-fit trajectory modeling the historic price direction across the current dataset frame.
* **Formula:** Computed via ordinary least squares estimation:
  $$y = mx + b$$
  Where the slope ($m$) and intercept ($b$) are evaluated using total price arrays mapped across sequential daily integers ($x$).

---

## Built With

* **HTML5:** Structures the interface semantic layout, asset canvas, and query sections.
* **CSS3:** Custom styles emphasizing clean margins, responsive view containers, and an intuitive layout.
* **JavaScript (ES6+):** Executes asynchronous fetch processes, handle DOM injections, and processes financial calculations.
* **Chart.js (v4):** Powering the core canvas visualizations.
* **chartjs-plugin-zoom:** Injects interactive panning and zooming capabilities directly onto the Chart.js grid.
* **Twelve Data API:** Third-party real-time financial market data source.

---

## Project Directory Map
```text
├── index.html     # Semantic user interface setup and external CDN integrations
├── style.css      # Core component layout styles and responsive styling configurations
└── script.js      # Core logic handling API configurations, parsing formulas, and rendering engines

## Getting Started
Since this is a client-side architecture relying purely on native browser runtimes, you do not need to install complex local servers or databases.

1. Clone the Workspace
Bash
git clone [https://github.com/YOUR_USERNAME/IntelliTrade.git](https://github.com/YOUR_USERNAME/IntelliTrade.git)
cd IntelliTrade
2. Run the Application
Simply double-click the index.html file to run it inside any modern web browser, or launch it through a simple local server extension like VS Code's Live Server.

3. Usage Instructions
Start typing a stock ticket symbol (e.g., AAPL, TSLA, GOOGL) inside the search panel.

Click on the correct company match from the drop-down auto-complete recommendations.

The dashboard will automatically update with calculated charts and data streams.

Scroll your mouse wheel directly over the chart area to zoom in, click and drag to pan through timelines, and use the Reset Zoom button to return to the original view.

⚠️ API Configuration Note
The application currently runs on a built-in Twelve Data API Key. If you experience rate limit warnings or plan to scale production deployments, consider signing up for a personal key at Twelve Data and update the constant variable at the top of your script.js file:

JavaScript
const API_KEY = 'YOUR_PERSONAL_API_KEY'; // Replace with your key
🤝 License & Contributions
Contributions are welcome. Feel free to open an issue tracker or submit a code pull request to suggest extensions like additional technical indicators or dark mode layout styles.
