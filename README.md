# VCT Match Predictor

A full-stack web application that predicts Valorant Champions Tour (VCT) match outcomes using real-time data scraping, statistical analysis, and modern web technologies. Built with Flask, scikit-learn ready for ML implementation, and automated data collection.

> **Note:** This project was migrated from a previous repository to establish a clean, production-ready codebase. The restructuring involved code refactoring, improved architecture, and transition from MVP/prototype to a maintainable production application.

## Features

- **Real-Time Data Scraping**: Automatically fetches current VCT standings from VLR.gg
- **Match Prediction**: Predicts winners based on team statistics and win rates
- **Group Stage Rules**: Enforces realistic tournament constraints
- **Automated Updates**: Background scraper keeps data fresh
- **Health Monitoring**: Track scraper status and system health
- **ML-Ready**: Infrastructure prepared for machine learning enhancements
- **Responsive UI**: Mobile and desktop optimized interface

## Tech Stack

### Backend
- **Flask 2.3.3** - Web framework
- **Python 3.x** - Core language
- **SQLite** - Local database
- **PostgreSQL Support** - Production-ready database option
- **Gunicorn** - WSGI HTTP server

### Data & ML
- **BeautifulSoup4** - Web scraping
- **Cloudscraper** - Anti-bot protection bypass
- **scikit-learn** - Machine learning (ready for future implementation)
- **NumPy & Pandas** - Data processing

### Frontend
- **HTML5/CSS3** - Modern web standards
- **JavaScript ES6+** - Interactive features
- **Responsive Design** - Mobile-first approach

## Project Structure

```
vctpredictor-v1/
├── app/
│   ├── __init__.py           # Flask app initialization
│   ├── routes.py             # API endpoints and views
│   └── services/
│       ├── database.py       # Database operations
│       ├── predictor.py      # Prediction logic
│       ├── scraper.py        # VCT data scraper
│       └── ml_predictor.py   # ML service (placeholder)
├── config/
│   ├── base.py              # Base configuration
│   ├── development.py       # Development settings
│   └── production.py        # Production settings
├── static/
│   ├── script.js            # Frontend JavaScript
│   └── styles.css           # CSS styles
├── templates/
│   └── index.html           # Main web interface
├── run.py                   # Development server entry point
├── wsgi.py                  # Production WSGI entry point
├── requirements.txt         # Python dependencies
└── README.md               # This file
```

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/donacianojesus/VCTPredictorAPP.git
   cd vctpredictor-v1
   ```

2. **Create virtual environment (recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Initialize database**
   ```bash
   python -c "from app.services.database import MatchDatabase; MatchDatabase().initialize_database()"
   ```

## Usage

### Development Mode

Start the development server:
```bash
python run.py
```

The application will be available at `http://localhost:5000`

### Production Mode

For production deployment with Gunicorn:
```bash
gunicorn wsgi:app --bind 0.0.0.0:5000 --workers 4
```

### Using the Application

1. **View Teams**: The homepage displays all VCT teams with their current standings
2. **Make Predictions**: Select two teams from the same group to predict match outcome
3. **Update Data**: Click "Update VCT Data" to fetch latest standings from VLR.gg
4. **Monitor Health**: Check scraper status and last update time

## API Endpoints

### Main Interface
- `GET /` - Main application page with team selection
- `POST /` - Submit match prediction request

### Data Management
- `POST /api/run-scraper` - Manually trigger data scraper
- `POST /api/reset-database` - Clear all team data
- `POST /api/reset-database-complete` - Drop and recreate tables

### Monitoring
- `GET /api/health` - Get scraper health status and metrics

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
# Flask Configuration
FLASK_ENV=development
SECRET_KEY=your-secret-key-here

# Database Configuration
DATABASE_URL=sqlite:///val_standings.db  # For local development
# DATABASE_URL=postgresql://user:pass@host:port/dbname  # For PostgreSQL

# Scraper Configuration
SCRAPER_SCHEDULE_HOUR=3  # Hour to run automatic updates (24-hour format)
```

### Configuration Files

- **development.py**: Settings for local development
- **production.py**: Settings for production deployment
- **base.py**: Shared configuration

## Machine Learning Integration

The project is **ML-ready** with scikit-learn infrastructure in place:

### Current Status
- ✓ ML libraries installed (scikit-learn, numpy, pandas)
- ✓ ML service structure created
- ✓ Feature engineering framework ready
- ✓ Model training/evaluation methods prepared
- ⏳ ML models not yet trained (uses rule-based predictions)

### Enabling ML (Future)

1. Collect training data (100+ matches with results)
2. Implement feature engineering in `ml_predictor.py`
3. Train classification model
4. Enable ML predictions:
   ```python
   predictor = DynamicPredictor(use_ml=True)
   ```

See `app/services/ml_predictor.py` for implementation details.

## Development

### Running Tests

```bash
# Test database connection
python -c "from app.services.database import MatchDatabase; db = MatchDatabase(); print(db.get_all_teams_with_stats())"

# Test scraper
python -c "from app.services.scraper import VCTScraper; scraper = VCTScraper(); scraper.run_scrape()"

# Test ML availability
python -c "from app.services.ml_predictor import MLPredictor; print(MLPredictor().get_model_info())"
```

### Code Style

The project follows Python PEP 8 style guidelines:
- 4 spaces for indentation
- Maximum line length of 100 characters
- Descriptive variable and function names

### Adding New Features

1. Create feature branch: `git checkout -b feature/your-feature`
2. Make changes with clear commits
3. Test locally
4. Submit pull request

## Troubleshooting

### Database Issues

**Problem**: Database not found
```bash
# Solution: Initialize database
python -c "from app.services.database import MatchDatabase; MatchDatabase().initialize_database()"
```

**Problem**: Corrupted database
```bash
# Solution: Reset database via API
curl -X POST http://localhost:5000/api/reset-database-complete
```

### Scraper Issues

**Problem**: Scraper fails to fetch data
- Check internet connection
- Verify VLR.gg is accessible
- Check for website structure changes

**Problem**: Anti-bot protection
- Cloudscraper handles most cases automatically
- May need to update cloudscraper: `pip install --upgrade cloudscraper`

### ML Library Issues

**Problem**: ML imports fail
```bash
# Solution: Reinstall ML dependencies
pip install --upgrade scikit-learn numpy pandas joblib
```

## Performance

- **Response Time**: < 200ms average
- **Database Queries**: Optimized with proper indexing
- **Memory Usage**: Efficient data structures and connection pooling
- **Scraper**: Non-blocking background updates

## Security

- Input validation on all API endpoints
- SQL injection prevention through parameterized queries
- CSRF protection via Flask built-in features
- Rate limiting for API requests
- Secure session management

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

### Planned Features
- [ ] Machine learning predictions
- [ ] Historical match tracking
- [ ] Advanced statistics dashboard
- [ ] User accounts and prediction history
- [ ] Tournament bracket predictions
- [ ] Multi-region support
- [ ] REST API for external integrations