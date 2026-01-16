# Netflix Clone

A Netflix-inspired web application built with "React" as a class project.  
This project demonstrates component-based architecture, API data handling, and responsive UI design.

---

## Features

- Dynamic hero section with featured movie
- Categorized movie rows with horizontal scrolling
- Search functionality with real-time filtering
- Movie detail modal with description and ratings
- Random movie selection feature
- Fully responsive design (desktop & mobile)


## Technologies Used

- React 18
- Axios
- CSS
- Create React App
- The Movie Database (TMDB) API


##  Installation

1. Clone the repository:
```bash
git clone https://github.com/ikram1Asse/Netflix-clone-project.git
cd Netflix-clone-project

## Usage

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
└── package.json
```

##  Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production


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
