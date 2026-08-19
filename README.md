# Jordan Agriculture || Green Growth

## Description
**Jordan Agriculture** is an interactive, frontend-based educational platform dedicated to exploring and promoting the agricultural landscape of Jordan. The project provides comprehensive insights into various farming sectors, including fruits, vegetables, general crops, and modern techniques like vertical farming. It also features interactive data visualizations that highlight key agricultural statistics and trends within the country.

## Key Features
- **Interactive Animations:** A welcoming splash screen with CSS-based growing plant animations that transition smoothly into the main content.
- **Categorized Catalogs:** Dedicated pages exploring different types of agricultural outputs (`Fruit.html`, `crops.html`, `vegetables.html`, `plants.html`).
- **Modern Farming Techniques:** Insights into contemporary practices such as vertical farming (`vertical2.html`).
- **Data Visualization:** Integration with **Chart.js** to dynamically render agricultural statistics fetched from `data.json` (`statistic/sta.html`).
- **Responsive Design:** Pure HTML/CSS layouts built with CSS Flexbox/Grid and custom variables, ensuring a smooth experience across devices.

## Technologies Used
- **HTML5:** Semantic structure across multiple pages.
- **CSS3:** Custom animations, wave background gradients, splash screens, and responsive layouts without relying on heavy frameworks.
- **JavaScript (Vanilla):** DOM manipulation, handling splash screen timeouts, and asynchronous JSON data fetching.
- **Chart.js:** Used for rendering interactive graphs and charts in the statistics section.
- **Google Fonts:** Utilizing 'Poppins' for a clean, modern typographic scale.

## Project Structure
- `index.html`: The main landing page featuring the splash screen, hero section, and navigation portals.
- `Fruit.html`, `vegetables.html`, `crops.html`, `plants.html`: Informational pages detailing specific types of produce grown in Jordan.
- `vertical2.html`: Information on innovative vertical farming methods.
- `suggested.html`: Recommendations for optimal crops and farming techniques based on the local climate.
- `statistic/`: Contains `sta.html` and `data.json` which work together to display visual statistics using Chart.js.
- `images/`: Directory containing all the visual assets, SVG waves, and background images used across the site.

## Setup Instructions
Because this is a static frontend project, there are no complicated backend dependencies, environments, or databases to configure.

### Running Locally
1. Clone the repository or download the project files.
2. Open the project folder (`Jordan-Agriculture`).
3. You can run the website by simply double-clicking `index.html` to open it in your default web browser.

*Note: For the best experience (and to avoid CORS issues when fetching `data.json` for the statistics chart), it is recommended to serve the files using a local development server. For example:*

**Using Python:**
```bash
# Navigate to the project directory
cd Jordan-Agriculture

# Start a local HTTP server
python -m http.server 8000
```
Then open `http://localhost:8000` in your web browser.

**Using VS Code:**
Install the "Live Server" extension, right-click `index.html`, and select **"Open with Live Server"**.

## License
Please refer to the `LICENSE` file for more details regarding the distribution and usage of this project.