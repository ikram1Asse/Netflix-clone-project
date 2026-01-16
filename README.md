# Netflix Clone

A React-based Netflix clone web application built as a class project. This project demonstrates modern React development with components, state management, API integration, and responsive design.

## 🚀 Features

- **Dynamic Hero Section**: Featured movie display with backdrop and details
- **Movie Rows**: Categorized movie listings with horizontal scrolling
- **Search Functionality**: Search through movies with real-time results
- **Movie Modals**: Detailed movie information with trailers and ratings
- **Random Movie Selector**: Discover random movies from the collection
- **Responsive Design**: Optimized for desktop and mobile viewing
- **Poster Management**: Automated scripts for downloading movie posters

## 🛠️ Technologies Used

- **React 18**: Modern React with hooks and functional components
- **Axios**: HTTP client for API requests
- **CSS Modules**: Scoped styling for components
- **Create React App**: Build setup and development server
- **The Movie Database (TMDB)**: Movie data and image sources

## 📦 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/netflix-clone.git
   cd netflix-clone
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Download movie posters (optional but recommended):**
   ```bash
   npm run download-posters
   ```

4. **Download favicon (optional):**
   ```bash
   npm run download-favicon
   ```

## 🚀 Usage

1. **Start the development server:**
   ```bash
   npm start
   ```

2. **Open your browser:**
   Navigate to [http://localhost:3000](http://localhost:3000)

3. **Explore the app:**
   - Browse movie categories in the rows
   - Use the search bar to find specific movies
   - Click on movies to view details in modals
   - Try the random movie feature

## 📁 Project Structure

```
netflix-clone/
├── public/
│   ├── films/           # Movie posters
│   ├── filmshoriz/      # Movie backdrops
│   ├── movies.json      # Movie data
│   └── index.html
├── src/
│   ├── components/      # React components
│   │   ├── Header.js    # Navigation header
│   │   ├── Hero.js      # Hero section
│   │   ├── Row.js       # Movie rows
│   │   ├── SearchBar.js # Search functionality
│   │   └── MovieModal.js # Movie details modal
│   ├── utils/
│   │   └── movieUtils.js # Utility functions
│   ├── App.js           # Main app component
│   └── index.js         # App entry point
├── scripts/
│   ├── download-posters.js  # Poster download script
│   └── download-favicon.js  # Favicon download script
└── package.json
```

## 📜 Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run download-posters` - Downloads missing movie posters
- `npm run download-favicon` - Downloads favicon

## 🎯 Key Components

- **Header**: Navigation with Netflix logo and search
- **Hero**: Featured movie display with play button
- **Row**: Horizontal scrolling movie lists by category
- **SearchBar**: Movie search with results display
- **MovieModal**: Detailed movie information popup
- **RandMovie**: Random movie selection feature

## 🤝 Contributing

This is a class project for learning purposes. Feel free to fork and experiment with the code!

## 📄 License

This project is for educational purposes only.

---

Built with ❤️ using React and Create React App

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
