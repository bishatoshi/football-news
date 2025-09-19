# Football News Hub - Enhanced Version

A modern, responsive football news website with advanced features including multi-language support, PWA capabilities, and enhanced user interaction.

## 🚀 New Features

### ✅ Multi-Language Support (i18n)
- **6 Languages**: English, Arabic, Spanish, French, German, Portuguese
- **RTL Support**: Full right-to-left layout for Arabic
- **Settings Panel**: Easy language switching with gear icon
- **Persistent Settings**: Language preference saved in browser

### ✅ Enhanced Football News Filtering
- **Football-Only Content**: Advanced AI-powered filtering ensures only football/soccer news
- **Smart Exclusion**: Automatically filters out other sports (basketball, tennis, F1, etc.)
- **Team Recognition**: Recognizes major football clubs and players
- **League Detection**: Identifies Premier League, Champions League, La Liga, etc.

### ✅ Floating Support System
- **Draggable Support Button**: Green floating button that can be moved around the screen
- **Contact Form**: Complete support form with name, email, and message fields
- **File Upload**: Drag-and-drop file attachment support
- **Email Integration**: Sends support requests to footballnews111234@gmail.com

### ✅ Updated Social Media Footer
- **WhatsApp Channel**: https://whatsapp.com/channel/0029Vb600Ig23n3h0MUyRt46
- **TikTok Channel**: https://www.tiktok.com/@football.news2533
- **Clean Design**: Removed all other social platforms as requested

### ✅ Progressive Web App (PWA)
- **Installable**: Can be installed on mobile devices and desktop
- **Offline Support**: Basic caching for offline reading
- **App-like Experience**: Runs in standalone mode when installed
- **Custom Icons**: Uses provided Football News logo

## 📁 File Structure

```
football_news_final/
├── index.html              # Main HTML file with all features
├── app.py                  # Enhanced Flask backend with filtering
├── translations.js         # Multi-language translation system
├── manifest.json          # PWA manifest file
├── sw.js                  # Service worker for PWA functionality
├── requirements.txt       # Python dependencies
├── icon-192x192.png      # PWA icon (192x192)
├── icon-512x512.png      # PWA icon (512x512)
├── logo.jpg              # Original Football News logo
└── README.md             # This file
```

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.11 or higher
- Internet connection for news API

### Quick Start
1. **Extract Files**: Unzip the project files to your desired directory
2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the Application**:
   ```bash
   python app.py
   ```
4. **Open Browser**: Navigate to `http://localhost:5000`

### For Development
```bash
# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run in development mode
python app.py
```

## 🌐 Deployment Options

### Option 1: Heroku
1. Create a `Procfile`:
   ```
   web: python app.py
   ```
2. Deploy using Heroku CLI or GitHub integration

### Option 2: Railway
1. Connect your GitHub repository
2. Railway will automatically detect Flask app
3. Set environment variables if needed

### Option 3: PythonAnywhere
1. Upload files to your account
2. Configure WSGI file to point to `app.py`
3. Set up web app in dashboard

### Option 4: DigitalOcean App Platform
1. Create new app from GitHub
2. Select Flask preset
3. Configure build and run commands

## ⚙️ Configuration

### API Key
The NewsAPI key is embedded in `app.py`. For production:
1. Move to environment variable: `NEWS_API_KEY`
2. Update code to use: `os.getenv('NEWS_API_KEY')`

### Email Support
To enable actual email sending:
1. Uncomment SMTP configuration in `app.py`
2. Set up Gmail app password or other SMTP service
3. Update credentials in the code

### Customization
- **Colors**: Modify CSS variables in `index.html`
- **Logo**: Replace icon files with your own
- **Languages**: Add new languages in `translations.js`
- **News Sources**: Adjust queries in `app.py`

## 🎯 Features Overview

### Language System
- **Automatic Detection**: Detects browser language on first visit
- **Manual Selection**: Settings panel for language switching
- **Complete Translation**: All UI elements translated
- **Date Formatting**: Dates formatted according to selected language

### News Filtering Algorithm
- **Keyword Matching**: Searches for football-specific terms
- **Team Recognition**: Identifies major football clubs
- **Player Detection**: Recognizes famous football players
- **League Identification**: Detects major football competitions
- **Smart Exclusion**: Filters out non-football sports
- **Scoring System**: Uses weighted scoring for relevance

### Support System
- **Floating Button**: Always accessible support button
- **Drag Functionality**: Can be moved to any screen position
- **Form Validation**: Client-side and server-side validation
- **File Uploads**: Supports image and document attachments
- **Email Integration**: Sends formatted emails to support address

### PWA Features
- **Manifest**: Complete PWA manifest with icons and metadata
- **Service Worker**: Caches resources for offline access
- **Install Prompt**: Shows install button when available
- **Responsive**: Works on all device sizes

## 🔧 Technical Details

### Backend (Flask)
- **CORS Enabled**: Allows cross-origin requests
- **Error Handling**: Comprehensive error handling
- **File Upload**: Secure file handling with temporary storage
- **API Endpoints**: RESTful API design

### Frontend (Vanilla JS)
- **Modern ES6+**: Uses modern JavaScript features
- **Responsive Design**: Mobile-first approach
- **Accessibility**: ARIA labels and keyboard navigation
- **Performance**: Optimized loading and caching

### Security
- **Input Validation**: Server-side validation for all inputs
- **File Type Checking**: Validates uploaded file types
- **XSS Protection**: Escaped output and sanitized inputs
- **CORS Configuration**: Properly configured cross-origin requests

## 📱 Browser Support

- **Chrome/Chromium**: Full support including PWA features
- **Firefox**: Full support with limited PWA features
- **Safari**: Full support on iOS/macOS
- **Edge**: Full support including PWA features
- **Mobile Browsers**: Optimized for mobile experience

## 🐛 Troubleshooting

### Common Issues

1. **News Not Loading**
   - Check internet connection
   - Verify API key is valid
   - Check browser console for errors

2. **Language Not Changing**
   - Clear browser cache
   - Check if JavaScript is enabled
   - Verify translations.js is loaded

3. **Support Form Not Working**
   - Check network tab for API errors
   - Verify backend is running
   - Check server logs for errors

4. **PWA Not Installing**
   - Use HTTPS in production
   - Check manifest.json is accessible
   - Verify service worker registration

### Debug Mode
To enable debug mode, change in `app.py`:
```python
app.run(host='0.0.0.0', port=5000, debug=True)
```

## 📄 License

This project is provided as-is for educational and demonstration purposes.

## 🤝 Support

For technical support or questions about this implementation, please use the built-in support form in the application.

---

**Version**: 2.0 Enhanced  
**Last Updated**: September 2025  
**Compatibility**: Python 3.11+, Modern Browsers

