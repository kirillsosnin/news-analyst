# 🚀 Venture Analyst Bot

An AI-powered venture analyst bot that scans news, analyzes company performance, and generates business insights for investment decision-making.

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## ✨ Features

- 📰 **Multi-source news aggregation** from 15+ financial news APIs
- 🧠 **AI-powered sentiment analysis** with financial context understanding
- 📊 **Quarterly performance scoring** with 7 key business indicators
- 📈 **Stock data integration** with real-time price and market data
- 📋 **Automated reporting** in multiple formats (JSON, HTML, PDF)
- 🔔 **Alert system** for significant business developments
- 🌐 **REST API** for programmatic access
- 📱 **Web dashboard** for visual analysis

## 🚀 Quick Start

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Free API keys (NewsAPI, Alpha Vantage)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/venture-analyst-bot.git
   cd venture-analyst-bot
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   python -m textblob.corpora.download
   ```

3. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys
   ```

4. **Run your first analysis**
   ```bash
   python scripts/run_analysis.py --company "Apple Inc" --ticker AAPL
   ```

### Docker Setup (Alternative)
```bash
docker-compose up --build
```

## 📖 Usage

### Command Line Interface
```bash
# Analyze single company
python scripts/run_analysis.py --company "Tesla" --ticker TSLA

# Batch analysis
python scripts/run_analysis.py --config config.yaml

# Start monitoring mode
python scripts/daily_monitor.py --companies AAPL,TSLA,MSFT
```

### Python API
```python
from src.analyzer import CompanyNewsAnalyzer

analyzer = CompanyNewsAnalyzer()
analysis = analyzer.analyze_company("Microsoft", "MSFT")
report = analyzer.generate_report(analysis)
print(report)
```

### REST API
```bash
# Start the API server
python src/api/app.py

# Make requests
curl -X POST "http://localhost:8000/analyze" \
     -H "Content-Type: application/json" \
     -d '{"company": "Apple Inc", "ticker": "AAPL"}'
```

### Web Dashboard
```bash
# Serve the web interface
python -m http.server 8080 --directory web
# Open http://localhost:8080
```

## 📊 Sample Output

```
=== VENTURE ANALYST REPORT ===
Company: Tesla
Business Health Score: 78/100
Overall Sentiment: Positive (0.34)

Key Developments (Q3 2024):
✅ Record quarterly deliveries (+15% QoQ)
✅ Gigafactory expansion ahead of schedule  
⚠️  Supply chain challenges in Asia
✅ New Model Y variants launched
```

## 🔧 Configuration

### Environment Variables (.env)
```bash
NEWSAPI_KEY=your_newsapi_key_here
ALPHA_VANTAGE_KEY=your_alphavantage_key_here
DATABASE_URL=sqlite:///venture_analyst.db
LOG_LEVEL=INFO
```

### Company Configuration (config.yaml)
```yaml
companies:
  - name: "Apple Inc"
    ticker: "AAPL"
    industry: "Technology"
    priority: "high"
  - name: "Tesla Inc"
    ticker: "TSLA"
    industry: "Automotive"
    priority: "medium"

analysis:
  days_back: 30
  min_articles: 5
  sentiment_threshold: 0.1
```

## 🧪 Testing

```bash
# Run all tests
python -m pytest tests/

# Run specific test
python -m pytest tests/test_analyzer.py -v

# Run with coverage
python -m pytest --cov=src tests/
```

## 📚 Documentation

- [API Documentation](docs/api_documentation.md) - REST API endpoints and parameters
- [User Guide](docs/user_guide.md) - Detailed usage instructions and examples
- [Development Setup](docs/development_setup.md) - Contributing and development guidelines

## 🛠️ Development

### Local Development Setup
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install development dependencies
pip install -r requirements-dev.txt

# Install pre-commit hooks
pre-commit install

# Run tests before committing
python -m pytest
```

### Code Quality
- **Black** for code formatting
- **isort** for import sorting  
- **flake8** for linting
- **mypy** for type checking
- **pre-commit** hooks for automated checks

## 📈 Roadmap

### Phase 1 (Current)
- [x] Basic news fetching and sentiment analysis
- [x] Company performance scoring
- [x] JSON and text report generation
- [ ] Web dashboard
- [ ] Docker containerization

### Phase 2 (Next 2 months)
- [ ] Real-time news streaming
- [ ] Machine learning model training
- [ ] Email alert system
- [ ] Historical trend analysis
- [ ] Competitor comparison

### Phase 3 (3-6 months)
- [ ] Multi-language support
- [ ] Advanced NLP with transformers
- [ ] Portfolio-level analysis
- [ ] Integration with trading platforms
- [ ] Mobile app

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md).

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- 📖 [Documentation](docs/)
- 🐛 [Report Issues](https://github.com/yourusername/venture-analyst-bot/issues)
- 💬 [Discussions](https://github.com/yourusername/venture-analyst-bot/discussions)
- 📧 Email: your-email@example.com

## 🙏 Acknowledgments

- NewsAPI for news data
- Yahoo Finance for stock market data
- TextBlob for sentiment analysis
- The open-source community for various libraries

## ⚖️ Disclaimer

This tool is for informational and educational purposes only. It should not be considered as financial advice. Always consult with qualified financial professionals before making investment decisions.

---

**Star ⭐ this repo if you find it useful!**