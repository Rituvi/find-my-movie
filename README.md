# Find My Movie 🎬

A modern web application for searching movies by title or cast members using The Movie Database (TMDb) API.

## ✨ Features

- **🔍 Movie Search**: Search for movies by title
- **👥 Cast Search**: Find movies featuring specific actors/actresses
- **📱 Responsive Design**: Works on desktop, tablet, and mobile
- **🎨 Modern UI**: Beautiful gradient design with smooth animations
- **⭐ Movie Details**: Comprehensive movie information including:
  - Plot summary
  - Ratings and reviews
  - Release date and runtime
  - Genres and language
  - High-quality poster images
- **🔑 API Key Management**: Secure local storage of API keys
- **⚡ Fast Performance**: Optimized for speed and user experience

## 🚀 Getting Started

### Prerequisites

- A modern web browser
- A free TMDb API key

### Installation

1. **Clone or download** this repository
2. **Open** `index.html` in your web browser
3. **Configure** your TMDb API key when prompted

### API Key Setup

1. Visit [TMDb API Settings](https://www.themoviedb.org/settings/api)
2. Create an account or log in
3. Request an API key
4. Copy your API key and paste it in the app

## 📖 How to Use

### Movie Search Page (`index.html`)

1. **Enter a movie title** in the search box
2. **Press Enter** or click the Search button
3. **Browse through the results**
4. **Click on any movie** to see detailed information

### Cast Search Page (`cast-search.html`)

1. **Enter an actor/actress name** in the search box
2. **Press Enter** or click the "Find Movies by Cast" button
3. **Browse through the movies** featuring that person
4. **Click on any movie** to see detailed information

### Navigation

- Use the **navigation links** in the header to switch between Movie Search and Cast Search
- The **API Key button** allows you to configure or change your API key

## 🛠️ Technical Details

### Built With

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (ES6+)**: Vanilla JavaScript with classes
- **TMDb API**: The Movie Database API for movie data

### File Structure

```
find-my-movie/
├── index.html              # Movie search page
├── cast-search.html        # Cast search page
├── styles.css              # Shared styling
├── movie-search.js         # Movie search functionality
├── cast-search.js          # Cast search functionality
└── README.md              # This file
```

### API Endpoints Used

- `/search/movie` - Search for movies by title
- `/search/person` - Search for people by name
- `/movie/{id}` - Get movie details
- `/person/{id}/movie_credits` - Get person's movie credits

## 🎯 Features Explained

### Movie Search
- **Real-time search**: Instant results as you type
- **Image previews**: High-quality movie posters
- **Responsive grid**: Adapts to different screen sizes

### Cast Search
- **Actor/actress lookup**: Find people by name
- **Filmography display**: Shows movies featuring the person
- **Chronological order**: Most recent movies first

### Movie Details Modal
- **Comprehensive info**: Everything about the movie
- **Ratings**: User ratings and vote counts
- **Genres**: Movie categories
- **Plot summary**: Detailed description

### API Key Management
- **Secure storage**: API keys stored locally in browser
- **Easy setup**: Step-by-step instructions
- **Validation**: Basic format checking

## 🔒 Security

### Data Protection
- **No server storage**: All data processed client-side
- **Local storage**: API keys stored in browser only
- **HTTPS ready**: Works with secure connections

### Privacy
- **No tracking**: No analytics or user tracking
- **No data collection**: Your searches stay private
- **Open source**: Transparent codebase

## 🌐 Browser Support

- **Chrome**: 60+
- **Firefox**: 55+
- **Safari**: 12+
- **Edge**: 79+

## 📱 Mobile Support

- **Responsive design**: Works on all screen sizes
- **Touch friendly**: Optimized for mobile interaction
- **Fast loading**: Optimized for mobile networks

## 🚀 Deployment

### Static Hosting
This app can be deployed to any static hosting service:

- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your GitHub repository
- **GitHub Pages**: Push to a GitHub repository
- **Firebase Hosting**: Use Firebase CLI

### Local Development
1. **Open** `index.html` in your browser
2. **No build process** required
3. **Live reload**: Refresh to see changes

## 🤝 Contributing

1. **Fork** the repository
2. **Create** a feature branch
3. **Make** your changes
4. **Test** thoroughly
5. **Submit** a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- **The Movie Database (TMDb)**: For providing the amazing API
- **Font Awesome**: For the beautiful icons
- **Google Fonts**: For the Inter font family

## 📞 Support

If you encounter any issues:

1. **Check** your API key is correct
2. **Verify** your internet connection
3. **Try** refreshing the page
4. **Check** the browser console for errors

## 🔗 Links

- **TMDb API**: https://developers.themoviedb.org/
- **Documentation**: https://developers.themoviedb.org/

### Endpoints Used
- `/search/movie` - Search for movies
- `/search/person` - Search for people
- `/movie/{id}` - Get movie details
- `/person/{id}/movie_credits` - Get person's movie credits

---

**Built with ❤️ using The Movie Database API**
