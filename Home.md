# Anime Explorer | WebAPP | Free API

#### Author: Bocaletto Luca

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)  
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3)](https://developer.mozilla.org/en-US/docs/Web/CSS)  
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)  
[![Bootstrap 5](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com)  
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chart.js&logoColor=white)](https://www.chartjs.org)  
[![Jikan API](https://img.shields.io/badge/Jikan_API-0D0D0D?style=for-the-badge)](https://jikan.moe)  

[![Online Demo](https://img.shields.io/badge/Online-Demo-blue?style=for-the-badge&logo=google-chrome&logoColor=white)](https://bocaletto-luca.github.io/Anime-Explorer/)

---

## Description

Anime Explorer is a one-page web application that leverages the free [Jikan API](https://jikan.moe) to help users explore anime data in a rich and interactive format. The app displays results as uniformly sized cards (4 per row, 20 per page) that include key details such as the title, score, episode count, and a short synopsis. When you click **Read more...**, a fullscreen modal opens with the anime’s full details— including an image, genres, and a comprehensive synopsis—along with a clear **Close** button to return to the list.

Additional features include robust sorting (by score, title, or number of episodes), search functionality, a dynamic [Chart.js](https://www.chartjs.org) bar chart displaying the Top 10 anime by score, and a theme toggle (Day/Night) for a personalized user experience. Anime Explorer retrieves live data via the Jikan API, showcasing up to approximately 400 anime results.

---

## Features

- **Uniform Grid Layout:** Displays anime as cards arranged in a 4-column grid with pagination (20 results per page).
- **Detailed Modal:** Clicking **Read more...** opens a fullscreen modal with additional details including an image, genres, and full synopsis.
- **Sorting Options:** Easily sort anime by score, title, or episode count.
- **Search Functionality:** Quickly filter anime using a search box.
- **Dynamic Analytics:** A Chart.js bar chart visualizes the Top 10 anime by score in real time.
- **Theme Toggle:** Switch between Day and Night themes for a customizable experience.
- **API Integration:** Retrieves live anime data from the Jikan API.

---

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- Chart.js
- [Jikan API](https://jikan.moe)

---

## Installation & Usage

Anime Explorer is a fully static web application—no backend runtime is required.

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/bocaletto-luca/anime-explorer.git

2. Start ServerWeb and open index file in BrowserWeb

### Using Anime Explorer

- **Browse Anime:** Scroll through the grid of anime cards.
- **View Details:** Click **Read more...** on any card to open a fullscreen modal displaying detailed information.
- **Sort & Search:** Utilize the sorting options and search box to refine your anime list.
- **Analytics:** Check out the dynamic Chart.js bar chart that displays the Top 10 anime by score.
- **Theme Toggle:** Switch between Day and Night themes as desired.

---

## Architecture & Design

Anime Explorer is built as a single-page application focused on speed, simplicity, and usability.

- **HTML5:** Provides the semantic structure for content.
- **CSS3 & Bootstrap 5:** Deliver a modern, responsive design that works seamlessly on various devices.
- **JavaScript:** Powers interactive elements; handles API requests, DOM manipulation, and event handling.

**Data Flow:**

1. On launch, JavaScript sends a request to the Jikan API to fetch anime data.
2. The application processes the response and renders it as a grid of anime cards.
3. User interactions (sorting, searching, clicking **Read more...**) update the view in real time.
4. A dynamic Chart.js bar chart displays the Top 10 anime by score.

---

## Contributing

Contributions are welcome! If you'd like to help improve Anime Explorer, please follow these steps:

1. **Fork the repository:** Click the "Fork" button at the top right of the repository page.
2. **Create a new branch:**

   ```bash
   git checkout -b feature/your-name/

- **Implement your changes:** Make sure your code follows the established style and includes clear comments.
- **Submit a Pull Request:** Provide a detailed description of your changes and the improvements they bring.
- **For bug reports or feature suggestions, please open an Issue.**

## License & Credits

**License:** Anime Explorer is distributed under the GPL v3.
#### Enjoy exploring Anime Explorer and immerse yourself in the vibrant world of anime!