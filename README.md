# Book Recommender System

A collaborative filtering-based book recommendation system built with Flask, pandas, and scikit-learn. This system provides personalized book recommendations based on user ratings and similarities between books.

## 🚀 Features

- **Top 50 Popular Books Display**: Shows the most popular books with ratings, votes, and cover images
- **Personalized Recommendations**: Get book recommendations based on a specific book you like
- **Web Interface**: Clean, responsive UI built with Flask and Bootstrap
- **Collaborative Filtering**: Uses cosine similarity on user-book ratings matrix
- **Real-time Search**: Instant book search with error handling

## 🛠️ Technology Stack

- **Backend**: Flask (Python web framework)
- **Data Processing**: Pandas, NumPy
- **Machine Learning**: Scikit-learn (cosine similarity)
- **Frontend**: HTML, Bootstrap CSS
- **Deployment**: Gunicorn (production server)

## 📁 Project Structure

```
book-recommender-system/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── Procfile              # Heroku deployment configuration
├── templates/            # HTML templates
│   ├── index.html        # Home page with popular books
│   └── recommend.html    # Recommendation page
├── book-recommender-system.ipynb  # Data processing and model training
├── books.pkl             # Processed books data
├── popular.pkl           # Top 50 popular books data
├── pt.pkl                # Pivot table (user-book ratings matrix)
└── similarity_scores.pkl # Cosine similarity matrix
```

## 📊 Dataset

The system uses the Book-Crossing dataset containing:
- **Books**: 271,360 books with titles, authors, and cover images
- **Users**: 278,858 users with demographic information
- **Ratings**: 1,149,780 user-book ratings (0-10 scale)

## 🧠 Algorithm Overview

### Collaborative Filtering Approach

1. **Data Preprocessing**:
   - Filter users with >200 ratings and books with >50 ratings
   - Merge datasets to create comprehensive book information

2. **Pivot Table Creation**:
   - Create user-book ratings matrix where rows = books, columns = users
   - Fill missing values with 0 (no rating)

3. **Similarity Calculation**:
   - Compute cosine similarity between books based on user ratings
   - Generate similarity scores matrix (708x708 for filtered dataset)

4. **Recommendation Logic**:
   - Find index of input book in pivot table
   - Get similarity scores for that book
   - Sort by similarity (descending) and return top 4 recommendations
   - Exclude the input book itself from recommendations

## 🚀 Installation & Setup

### Prerequisites
- Python 3.7+
- pip package manager

### Local Setup

1. **Clone the repository**:
```bash
git clone <repository-url>
cd book-recommender-system
```

2. **Create virtual environment**:
```bash
python -m venv venv
# On Windows
venv\Scripts\activate
# On Unix/MacOS
source venv/bin/activate
```

3. **Install dependencies**:
```bash
pip install -r requirements.txt
```

4. **Run the application**:
```bash
python app.py
```

5. **Access the application**:
Open your browser and navigate to `http://127.0.0.1:5000`

## 🌐 Deployment

### Heroku Deployment

1. **Install Heroku CLI** and login:
```bash
heroku login
```

2. **Create Heroku app**:
```bash
heroku create your-app-name
```

3. **Deploy**:
```bash
git add .
git commit -m "Initial deploy"
git push heroku main
```

The `Procfile` is already configured for Heroku deployment with Gunicorn.

## 📱 Usage Guide

### Home Page
- Displays the top 50 most popular books
- Shows book cover, title, author, number of votes, and average rating
- Navigate to recommendation page using the "Recommend" link

### Recommendation Page
1. Enter a book name in the search box
2. Click "Submit" to get recommendations
3. View 4 similar books with cover images and details
4. Error handling for books not found in the database

## 🔧 API Endpoints

- `GET /` - Home page displaying popular books
- `GET /recommend` - Recommendation search page
- `POST /recommend_books` - Process book recommendation request

## 📈 Performance Metrics

- **Dataset Size**: ~1.1M ratings from ~279K users on ~271K books
- **Filtered Dataset**: 708 popular books with sufficient ratings
- **Similarity Matrix**: 708×708 cosine similarity matrix
- **Response Time**: <1 second for recommendations
- **Memory Usage**: ~50MB for precomputed similarity scores

## 🐛 Troubleshooting

### Common Issues

1. **Book not found error**:
   - Check spelling of the book title
   - Ensure the book exists in the filtered dataset (708 books)
   - Try searching for partial titles or author names

2. **Application won't start**:
   - Verify all pickle files exist in the root directory
   - Check Python version compatibility (3.7+ recommended)
   - Ensure all dependencies are installed

3. **Memory issues**:
   - The similarity matrix is precomputed and loaded from pickle
   - For larger datasets, consider using sparse matrices or dimensionality reduction

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 Future Enhancements

- [ ] User authentication and personal profiles
- [ ] Content-based filtering hybrid approach
- [ ] Real-time rating updates
- [ ] Mobile app development
- [ ] Machine learning model optimization
- [ ] Advanced search filters (genre, author, year)
- [ ] Social features (friend recommendations)

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Book-Crossing dataset provided by the Institute for Information Systems at the University of Applied Sciences Northwestern Switzerland
- Flask web framework for the backend infrastructure
- Scikit-learn for machine learning algorithms
- Bootstrap for responsive UI components

## 📞 Contact

For questions, suggestions, or issues, please create an issue in the repository or contact the project maintainer.

---

**Happy Reading! 📚**
