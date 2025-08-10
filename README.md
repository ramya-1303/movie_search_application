Movie Search Application 🎬
A simple and user-friendly Movie Search Application built with HTML, CSS, and JavaScript, designed to let users search for movies and view details such as title, release year, genre, plot, and poster image.
The application uses the OMDb API to fetch real-time movie data.

📌 Features
Core Features
Search Movies by Title – Users can type a movie name and get results instantly.

Display Movie Details – Shows poster, title, year, genre, and plot.

Error Handling – Alerts when a search is empty or no results are found.

Responsive Design – Works seamlessly on desktop and mobile.

Optional Features Added
Placeholder Image – Displays a default image when a poster is unavailable.

🖼 Layout Structure
The application is divided into three main sections:

Header Section – Displays the app title and search bar.

Search Results Section – Shows movie cards with posters and details.

Error/Empty State Section – Displays a message if no results are found.

📂 Project Structure
bash
Copy
Edit
📁 Movie-Search-Application
│── index.html       # HTML structure
│── style.css        # Styling
│── script.js        # Application logic and API calls
│── placeholder.jpg  # Default poster for missing images
│── README.md        # Project documentation
⚙ How to Use the Application
Clone or Download the Project

git clone https://github.com/ramya-1303/movie-search-application.git
cd movie-search-application
Get an API Key
Go to OMDb API

Sign up and obtain your free API key.

Update the API Key in script.js
javascript

const apiKey = "YOUR_API_KEY_HERE";
Open the Application
Simply open index.html in your browser.

Searching for a Movie
Enter a movie title in the search bar.

Click the Search button or press Enter.

💻 Technologies Used
HTML5 – Page structure

CSS3 – Styling and layout

JavaScript (ES6) – Application logic and DOM manipulation

OMDb API – Movie data provider

🚀 Future Enhancements
Add filter options (year, genre, rating).

Implement pagination for large result sets.

Add a favorites list using Local Storage.

Show detailed movie info on click.

📜 License
This project is open-source and free to use.