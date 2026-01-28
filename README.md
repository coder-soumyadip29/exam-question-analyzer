# 📊 Exam Question Pattern Analyzer

![Project Banner](https://img.shields.io/badge/NLP-Analysis-blue) ![Status](https://img.shields.io/badge/Status-Active-success) ![License](https://img.shields.io/badge/License-MIT-green)

An intelligent software system that uses **Natural Language Processing (NLP)** and **Data Analytics** to analyze previous years' examination question papers, identify recurring topics, track question trends, and predict high-weightage topics for upcoming exams.

## 🌟 Features

### Core Capabilities
- 📄 **Multi-format Support**: Upload PDF, TXT, and DOCX question papers
- 🔍 **NLP Processing**: Advanced text analysis with tokenization, stemming, and keyword extraction
- 📈 **Pattern Recognition**: Identify frequently repeated topics and question patterns
- 📊 **Visual Analytics**: Interactive charts and graphs for data visualization
- 🎯 **Topic Ranking**: Intelligent importance scoring based on frequency and recurrence
- 🔮 **AI Predictions**: Machine learning-based predictions for upcoming exam topics
- 📉 **Trend Analysis**: Year-wise comparison and trend tracking
- 💾 **Data Persistence**: Store and retrieve analysis results

### Technical Features
- **TF-IDF Vectorization**: Term frequency-inverse document frequency analysis
- **N-gram Extraction**: Bi-gram and tri-gram topic identification
- **Stop-word Filtering**: Enhanced text preprocessing
- **Statistical Analysis**: Comprehensive frequency and pattern analysis
- **Responsive Design**: Mobile-friendly interface

## 🎯 Use Cases

- 📚 **Students**: Smart exam preparation with data-driven insights
- 👨‍🏫 **Educators**: Understand question paper patterns and trends
- 🏫 **Institutions**: Analyze curriculum effectiveness
- 📖 **Test Prep Companies**: Create targeted study materials

## 🚀 Live Demo

[Click here to view live demo](#) *(Add your GitHub Pages link here)*

## 📸 Screenshots

### Dashboard View
![Dashboard](screenshots/dashboard.png)

### Analysis Results
![Analysis](screenshots/analysis.png)

### Predictions
![Predictions](screenshots/predictions.png)

## 🛠️ Technology Stack

### Frontend
- **HTML5** - Structure and content
- **CSS3** - Modern styling with gradients and animations
- **JavaScript (ES6+)** - Application logic and interactivity

### Libraries & APIs
- **Chart.js** - Data visualization
- **PDF.js** - PDF file processing (Mozilla)

### NLP & Analytics
- Custom JavaScript NLP implementation
- TF-IDF algorithm
- Statistical analysis modules
- Pattern recognition algorithms

## 📋 Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No server setup required - runs entirely in browser
- Internet connection (for CDN resources)

## 💻 Installation & Setup

### Option 1: Direct Download

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/exam-question-analyzer.git
cd exam-question-analyzer
```

2. **Open the application**
```bash
# Simply open the HTML file in your browser
open exam_analyzer.html
# OR
# Double-click exam_analyzer.html
```

### Option 2: GitHub Pages

1. Fork this repository
2. Go to Settings → Pages
3. Select main branch as source
4. Your site will be live at: `https://yourusername.github.io/exam-question-analyzer/`

### Option 3: Local Server (Optional)

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Then open: http://localhost:8000/exam_analyzer.html
```

## 📖 Usage Guide

### Step 1: Upload Question Papers
- Click on the upload area
- Select PDF, TXT, or DOCX files
- Multiple files can be uploaded at once

### Step 2: Configure Analysis
- Enter the **Subject** name
- Select **Exam Type** (Semester, Mid-term, Final, etc.)
- Specify **Year Range** (e.g., 2019-2024)

### Step 3: Analyze
- Click "Analyze Question Papers" button
- Wait for NLP processing to complete

### Step 4: View Results
- **Statistics Dashboard**: Overview metrics
- **Topic Frequency Chart**: Most common topics
- **Trend Analysis**: Year-wise patterns
- **Important Topics Table**: Ranked by importance
- **AI Predictions**: Probable topics for next exam

## 🏗️ Project Architecture

```
exam-question-analyzer/
│
├── exam_analyzer.html          # Main application file
├── README.md                   # Project documentation
├── LICENSE                     # MIT License
├── .gitignore                 # Git ignore rules
│
├── screenshots/               # Application screenshots
│   ├── dashboard.png
│   ├── analysis.png
│   └── predictions.png
│
└── docs/                      # Additional documentation
    ├── ARCHITECTURE.md
    ├── NLP_ALGORITHMS.md
    └── CONTRIBUTING.md
```

## 🧠 NLP Algorithms Implemented

### 1. Tokenization
Breaks text into individual words and removes punctuation.

### 2. Stop-word Removal
Filters common words that don't carry significant meaning.

### 3. Stemming
Reduces words to their root form (e.g., "running" → "run").

### 4. TF-IDF Calculation
```
TF-IDF(term) = TF(term) × IDF(term)
where:
- TF = Term Frequency
- IDF = log(Total Documents / Documents containing term)
```

### 5. N-gram Extraction
Identifies phrase patterns (bi-grams and tri-grams).

### 6. Frequency Analysis
Statistical analysis of topic occurrence patterns.

## 📊 Analysis Outputs

### Quantitative Metrics
- Total questions analyzed
- Unique topics identified
- Number of papers processed
- Average questions per year

### Visual Insights
- Bar charts for topic frequency
- Line graphs for year-wise trends
- Pie charts for topic distribution
- Probability bars for predictions

### Predictive Analytics
- AI-powered topic predictions
- Probability scoring (0-100%)
- Reasoning for each prediction
- Historical pattern analysis

## 🔮 Future Enhancements

- [ ] Backend integration (Flask/Django)
- [ ] Real PDF/DOCX parsing
- [ ] Database storage (SQLite/MySQL)
- [ ] Advanced ML models (BERT, GPT)
- [ ] Multi-language support
- [ ] Question difficulty classification
- [ ] Export reports (PDF/Excel)
- [ ] User authentication
- [ ] Collaborative features
- [ ] Mobile app (React Native)
- [ ] API for third-party integration

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

See [CONTRIBUTING.md](docs/CONTRIBUTING.md) for detailed guidelines.

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Profile](https://linkedin.com/in/yourprofile)
- Email: your.email@example.com

## 🙏 Acknowledgments

- Chart.js for beautiful data visualizations
- Mozilla PDF.js for PDF processing
- The open-source community for inspiration
- All contributors and users

## 📞 Support

If you have any questions or need help:
- 📧 Email: support@example.com
- 💬 Open an [Issue](https://github.com/yourusername/exam-question-analyzer/issues)
- 📖 Check the [Wiki](https://github.com/yourusername/exam-question-analyzer/wiki)

## ⭐ Star History

If you find this project useful, please consider giving it a star!

---

<div align="center">
Made with ❤️ by [Your Name]

**Star ⭐ this repository if you find it helpful!**
</div>
