# 💱 Currency Converter Dashboard

A modern, real-time currency converter built with Streamlit that provides instant currency conversion with live exchange rates.

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![API](https://img.shields.io/badge/API-ExchangeRate--API-green?style=for-the-badge)

## 🌟 Features

- **Real-time Exchange Rates**: Live currency conversion using ExchangeRate-API
- **160+ Supported Currencies**: Convert between major and minor world currencies
- **Intuitive Interface**: Clean, user-friendly Streamlit dashboard
- **Caching System**: Smart caching with TTL to optimize API calls and improve performance
- **Instant Conversion**: No button clicking required - updates automatically
- **Visual Metrics**: Beautiful metric displays with conversion arrows

## 🚀 Quick Start

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd "Currency Converter_Streamlit Dashboard"
   ```

2. **Install required dependencies**
   ```bash
   pip install streamlit requests cachetools
   ```

3. **Run the application**
   ```bash
   streamlit run src/app.py
   ```

4. **Open your browser**
   - The app will automatically open at `http://localhost:8501`
   - If it doesn't open automatically, manually navigate to the URL shown in your terminal

## 📁 Project Structure

```
Currency Converter_Streamlit Dashboard/
├── src/
│   ├── app.py                 # Main Streamlit application
│   ├── currency_converter.py  # Currency conversion logic with API integration
│   └── constants.py          # Supported currencies list
└── README.md                 # This file
```

## 🔧 How It Works

### Core Components

1. **`app.py`** - Main Streamlit interface
   - Creates the user interface with dropdowns and input fields
   - Handles user interactions and displays results
   - Shows conversion metrics with visual indicators

2. **`currency_converter.py`** - Conversion engine
   - Integrates with ExchangeRate-API for real-time rates
   - Implements caching system (TTL: 5 minutes) to reduce API calls
   - Handles error cases and API failures gracefully

3. **`constants.py`** - Currency definitions
   - Contains list of 160+ supported currency codes
   - Easy to extend with additional currencies

### API Integration

The application uses the **ExchangeRate-API** service:
- **Endpoint**: `https://v6.exchangerate-api.com/v6/{API_KEY}/latest/{base_currency}`
- **Caching**: 5-minute TTL cache to optimize performance
- **Error Handling**: Graceful fallback for API failures

## 💡 Usage

1. **Select Base Currency**: Choose the currency you want to convert from
2. **Select Target Currency**: Choose the currency you want to convert to
3. **Enter Amount**: Input the amount you want to convert
4. **View Results**: The conversion happens automatically and displays:
   - Current exchange rate
   - Original amount in base currency
   - Converted amount in target currency

## 🌍 Supported Currencies

The application supports 160+ currencies including:

- **Major Currencies**: USD, EUR, GBP, JPY, CAD, AUD, CHF, CNY
- **Regional Currencies**: AED, INR, BRL, RUB, ZAR, KRW, SGD
- **And many more**: Complete list available in `src/constants.py`

## ⚙️ Configuration

### API Key Setup

The application currently uses a demo API key. For production use:

1. Sign up at [ExchangeRate-API](https://www.exchangerate-api.com/)
2. Get your free API key
3. Replace the API key in `src/currency_converter.py` line 8:
   ```python
   url=f"https://v6.exchangerate-api.com/v6/YOUR_API_KEY/latest/{base_currency}"
   ```

### Customization Options

- **Cache Duration**: Modify TTL in `currency_converter.py` (currently 300 seconds)
- **Supported Currencies**: Add/remove currencies in `constants.py`
- **UI Styling**: Customize Streamlit components in `app.py`

## 🛠️ Development

### Running in Development Mode

```bash
# Run with auto-reload
streamlit run src/app.py --server.runOnSave true
```

### Testing the Converter Module

```bash
# Run the standalone converter
python src/currency_converter.py
```

## 📊 Performance Features

- **Smart Caching**: Reduces API calls with 5-minute TTL cache
- **Error Handling**: Graceful degradation when API is unavailable
- **Responsive Design**: Works on desktop and mobile devices
- **Fast Loading**: Optimized for quick currency conversions

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Streamlit](https://streamlit.io/) for the amazing web framework
- [ExchangeRate-API](https://www.exchangerate-api.com/) for providing reliable exchange rate data
- [cachetools](https://github.com/tkem/cachetools) for efficient caching functionality

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/your-repo/issues) page
2. Create a new issue with detailed description
3. Include error messages and steps to reproduce

---

**Happy Converting! 💱✨**
