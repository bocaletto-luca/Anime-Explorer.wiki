<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Anime Explorer | WebAPP | Free API</title>
  </head>
  <body style="font-family: Arial, sans-serif; background-color: #f4f4f4; margin: 0; padding: 0;">

    <!-- Header -->
    <header style="background-color: #333; color: #fff; padding: 20px; text-align: center;">
      <h1 style="margin: 0; font-size: 2em;">Anime Explorer | WebAPP | Free API</h1>
      <h3 style="margin: 5px 0 15px 0; font-weight: normal;">Author: Bocaletto Luca</h3>
      <div>
        <a href="https://developer.mozilla.org/en-US/docs/Web/HTML" style="text-decoration:none;">
          <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" style="vertical-align: middle;" />
        </a>
        <a href="https://developer.mozilla.org/en-US/docs/Web/CSS" style="text-decoration:none;">
          <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3" alt="CSS3" style="vertical-align: middle;" />
        </a>
        <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" style="text-decoration:none;">
          <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" style="vertical-align: middle;" />
        </a>
        <a href="https://getbootstrap.com" style="text-decoration:none;">
          <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap 5" style="vertical-align: middle;" />
        </a>
        <a href="https://www.chartjs.org" style="text-decoration:none;">
          <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chart.js&logoColor=white" alt="Chart.js" style="vertical-align: middle;" />
        </a>
        <a href="https://jikan.moe" style="text-decoration:none;">
          <img src="https://img.shields.io/badge/Jikan_API-0D0D0D?style=for-the-badge" alt="Jikan API" style="vertical-align: middle;" />
        </a>
        <a href="https://bocaletto-luca.github.io/Anime-Explorer/" style="text-decoration:none;">
          <img src="https://img.shields.io/badge/Online-Demo-blue?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Online Demo" style="vertical-align: middle;" />
        </a>
      </div>
    </header>

    <!-- Main Content -->
    <main style="padding: 20px; max-width: 960px; margin: auto;">
      <!-- Description -->
      <section id="description" style="background-color: #fff; padding: 20px; border-radius: 5px; margin-bottom: 20px;">
        <h2 style="color: #333;">Description</h2>
        <p style="color: #555; line-height: 1.6;">
          Anime Explorer is a one-page web application that leverages the free 
          <a href="https://jikan.moe" style="color: #0066cc; text-decoration: none;">Jikan API</a>
          to help users explore anime data in a rich and interactive format. The app displays results as uniformly sized cards (4 per row, 20 per page) that include key details such as the title, score, episode count, and a short synopsis. When you click <strong>Read more...</strong>, a fullscreen modal opens with the anime’s full details— including an image, genres, and a comprehensive synopsis—along with a clear <strong>Close</strong> button to return to the list.
        </p>
        <p style="color: #555; line-height: 1.6;">
          Additional features include robust sorting (by score, title, or number of episodes), search functionality, a dynamic Chart.js bar chart displaying the Top 10 anime by score, and a theme toggle (Day/Night) for a personalized user experience. Anime Explorer retrieves live data via the Jikan API, showcasing up to approximately 400 anime results.
        </p>
      </section>

      <!-- Features -->
      <section id="features" style="background-color: #fff; padding: 20px; border-radius: 5px; margin-bottom: 20px;">
        <h2 style="color: #333;">Features</h2>
        <ul style="color: #555; line-height: 1.6;">
          <li><strong>Uniform Grid Layout:</strong> Anime are displayed as cards in a 4-column grid with pagination (20 results per page).</li>
          <li><strong>Detailed Modal:</strong> Clicking <strong>Read more...</strong> opens a fullscreen modal that reveals additional information including an image, genres, and full synopsis.</li>
          <li><strong>Sorting Options:</strong> Easily sort anime by score, title, or episode count.</li>
          <li><strong>Search Functionality:</strong> Quickly filter anime with a search box.</li>
          <li><strong>Dynamic Analytics:</strong> A Chart.js bar chart visualizes the Top 10 anime by score in real time.</li>
          <li><strong>Theme Toggle:</strong> Switch between Day and Night themes for a customizable experience.</li>
          <li><strong>API Integration:</strong> Retrieves live anime data from the Jikan API.</li>
        </ul>
      </section>

      <!-- Technologies Used -->
      <section id="technologies" style="background-color: #fff; padding: 20px; border-radius: 5px; margin-bottom: 20px;">
        <h2 style="color: #333;">Technologies Used</h2>
        <ul style="color: #555; line-height: 1.6;">
          <li>HTML5</li>
          <li>CSS3</li>
          <li>JavaScript</li>
          <li>Bootstrap 5</li>
          <li>Chart.js</li>
          <li><a href="https://jikan.moe" style="color: #0066cc; text-decoration: none;">Jikan API</a></li>
        </ul>
      </section>

      <!-- Installation & Usage -->
      <section id="installation" style="background-color: #fff; padding: 20px; border-radius: 5px; margin-bottom: 20px;">
        <h2 style="color: #333;">Installation &amp; Usage</h2>
        <p style="color: #555; line-height: 1.6;">
          Anime Explorer is a fully static web application—no backend runtime is required.
        </p>
        <h3 style="color: #333;">Installation</h3>
        <ol style="color: #555; line-height: 1.6;">
          <li>
            <strong>Clone the repository:</strong>
            <pre style="background-color: #eee; padding: 10px; border-radius: 5px; overflow-x: auto;">git clone https://github.com/bocaletto-luca/anime-explorer.git</pre>
          </li>
          <li>
            <strong>Open the Application:</strong>
            <p style="margin: 0;">Navigate to the project directory and open the <code>index.html</code> file in your preferred web browser (Chrome, Firefox, Safari, or Edge).</p>
          </li>
        </ol>
        <p style="color: #555; line-height: 1.6;">
          <strong>Note:</strong> A stable internet connection is required to fetch data from the Jikan API.
        </p>
        <h3 style="color: #333;">Using Anime Explorer</h3>
        <ul style="color: #555; line-height: 1.6;">
          <li><strong>Browse Anime:</strong> Scroll through the grid of anime cards.</li>
          <li><strong>View Details:</strong> Click <strong>Read more...</strong> on any card to open a fullscreen modal displaying detailed information.</li>
          <li><strong>Sort &amp; Search:</strong> Utilize the sorting options and search box to refine your list.</li>
          <li><strong>Analytics:</strong> Check out the dynamic Chart.js bar chart that displays the Top 10 anime by score.</li>
          <li><strong>Theme Toggle:</strong> Switch between Day and Night themes as desired.</li>
        </ul>
      </section>

      <!-- Architecture & Design -->
      <section id="architecture" style="background-color: #fff; padding: 20px; border-radius: 5px; margin-bottom: 20px;">
        <h2 style="color: #333;">Architecture &amp; Design</h2>
        <p style="color: #555; line-height: 1.6;">
          Anime Explorer is built as a single-page application focused on speed, simplicity, and usability.
        </p>
        <ul style="color: #555; line-height: 1.6;">
          <li><strong>HTML5:</strong> Provides the semantic structure for content.</li>
          <li><strong>CSS3 &amp; Bootstrap 5:</strong> Deliver a modern, responsive design that works seamlessly on various devices.</li>
          <li><strong>JavaScript:</strong> Powers interactive elements and handles API requests, DOM manipulation, and user events.</li>
          <li>
            <strong>Data Flow:</strong>
            <ol style="margin-left: 20px;">
              <li>On launch, JavaScript sends a request to the Jikan API to fetch anime data.</li>
              <li>The application processes the response and renders it as a grid of anime cards.</li>
              <li>User interactions such as sorting, searching, or clicking <strong>Read more...</strong> update the view in real time.</li>
              <li>A dynamic Chart.js bar chart displays the Top 10 anime by score.</li>
            </ol>
          </li>
        </ul>
      </section>

      <!-- Contributing -->
      <section id="contributing" style="background-color: #fff; padding: 20px; border-radius: 5px; margin-bottom: 20px;">
        <h2 style="color: #333;">Contributing</h2>
        <p style="color: #555; line-height: 1.6;">
          Contributions are welcome! If you'd like to help improve Anime Explorer, please follow these steps:
        </p>
        <ol style="color: #555; line-height: 1.6;">
          <li><strong>Fork the repository:</strong> Click the "Fork" button at the top right of the repository page.</li>
          <li>
            <strong>Create a new branch:</strong>
            <pre style="background-color: #eee; padding: 10px; border-radius: 5px; overflow-x: auto;">git checkout -b feature/your-feature-name</pre>
          </li>
          <li><strong>Implement your changes:</strong> Ensure your code follows the established style and includes clear comments.</li>
          <li><strong>Submit a Pull Request:</strong> Provide a detailed description of your changes and the improvements they bring.</li>
        </ol>
        <p style="color: #555; line-height: 1.6;">
          For bug reports or feature suggestions, please open an 
          <a href="https://github.com/bocaletto-luca/anime-explorer/issues" style="color: #0066cc; text-decoration: none;">Issue</a>.
        </p>
      </section>

      <!-- FAQ & Troubleshooting -->
      <section id="faq" style="background-color: #fff; padding: 20px; border-radius: 5px; margin-bottom: 20px;">
        <h2 style="color: #333;">FAQ &amp; Troubleshooting</h2>
        <p style="color: #555; line-height: 1.6;">
          <strong>Q:</strong> Why aren’t any anime displayed?<br>
          <strong>A:</strong> Ensure you have an active internet connection and are using an up-to-date web browser. Also, check your browser’s developer console for errors related to the Jikan API.
        </p>
        <p style="color: #555; line-height: 1.6;">
          <strong>Q:</strong> What if the fullscreen modal doesn’t open correctly?<br>
          <strong>A:</strong> Verify that your browser supports modern JavaScript features. If the issue persists, please open an 
          <a href="https://github.com/bocaletto-luca/anime-explorer/issues" style="color: #0066cc; text-decoration: none;">Issue</a> with a detailed description.
        </p>
        <p style="color: #555; line-height: 1.6;">
          <strong>Q:</strong> How do I suggest new features or improvements?<br>
          <strong>A:</strong> Open an 
          <a href="https://github.com/bocaletto-luca/anime-explorer/issues" style="color: #0066cc; text-decoration: none;">Issue</a> in the repository with your suggestions.
        </p>
      </section>

      <!-- License & Credits -->
      <section id="license" style="background-color: #fff; padding: 20px; border-radius: 5px;">
        <h2 style="color: #333;">License &amp; Credits</h2>
        <p style="color: #555; line-height: 1.6;">
          <strong>License:</strong> Anime Explorer is distributed under the 
          <a href="./LICENSE" style="color: #0066cc; text-decoration: none;">GPL-3.0</a> license.
        </p>
        <p style="color: #555; line-height: 1.6;">
          <strong>Credits:</strong><br>
          Bocaletto Luca: Developer and Maintainer.<br>
          Jikan API: Provides free, up-to-date anime data.<br>
          Special thanks to the teams behind HTML5, CSS3, JavaScript, Bootstrap 5, and Chart.js.
        </p>
      </section>
    </main>

    <!-- Footer -->
    <footer style="background-color: #333; color: #fff; text-align: center; padding: 10px;">
      <p style="margin: 0;">Enjoy exploring Anime Explorer and dive into the vibrant world of anime like never before!</p>
    </footer>

  </body>
</html>
