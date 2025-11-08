# Advanced Sentiment Analysis Dashboard

A futuristic sentiment analysis tool powered by TensorFlow.js that evaluates text sentiment, detects emotions, and extracts key phrases with cyberpunk aesthetics.

## 🚀 Features

### Core Analysis
- **📊 Real-time Sentiment Analysis** (Positive/Negative/Neutral scoring)
- **😊 Emotion Detection** (8 emotional dimensions: Joy, Anger, Sadness, Surprise, Fear, Confidence, Trust, Anticipation)
- **🔑 Key Phrase Extraction** (Automated keyword identification and ranking)
- **📈 Interactive Visualization** (Dynamic charts and confidence meters)

### User Experience
- **🎮 Dual Input Modes** (Text-based + Gesture-based drawing)
- **💾 Analysis History** (Local storage with timestamp tracking)
- **📱 Responsive Design** (Desktop & mobile optimized)
- **⚡ Real-time Processing** (Instant results with loading indicators)

### Cyberpunk UI
- **🌌 Neon Aesthetics** (Glowing effects and futuristic design)
- **🎯 Interactive Elements** (Hover effects and smooth animations)
- **🔮 Visual Analytics** (Confidence bars and emotion grids)

## 🛠️ Technologies Used

<div align="center">

| Category | Technologies |
|----------|--------------|
| **Frontend** | HTML5, CSS3 (Cyber Theme), Vanilla JavaScript (ES6+) |
| **AI/ML** | TensorFlow.js, Universal Sentence Encoder, NLP techniques |
| **Visualization** | Dynamic CSS animations, Interactive charts |
| **Storage** | Local Storage API, Session management |
| **Icons** | Font Awesome 6.4.0 |
| **Fonts** | Google Fonts (Orbitron, Rajdhani) |

</div>



## 🖥️ Local Installation

```bash
# Clone repository
git clone https://github.com/Sirisha026/sentiment-analysis.git

# Navigate to project directory
cd sentiment-analysis

# Open in browser (no build process required)
open index.html
# OR
python -m http.server 8000
```

**No dependencies required!** Runs directly in modern browsers.

## 🧠 How It Works

### 1. Text Input & Processing
```javascript
User Input → Text Processing → AI Analysis → Visualization
```

### 2. AI Processing Pipeline
- **Sentence Embedding**: Universal Sentence Encoder converts text to vectors
- **Sentiment Classification**: Rule-based algorithm with weighted dictionaries
- **Emotion Detection**: Keyword matching with confidence scoring
- **Keyword Extraction**: TF-IDF inspired phrase ranking

### 3. Visualization Engine
- **Real-time Charts**: Dynamic confidence meters and emotion grids
- **Interactive Elements**: Hover effects and animated transitions
- **Responsive Design**: Adapts to different screen sizes


## 🎮 Usage Examples

### Alphabetical Mode
```javascript
1. Enter: "I love this amazing product!"
2. Click: "Analyze Text"
3. Get: POSITIVE (85%), Joy (90%), ["love", "amazing", "product"]
```

### Sign Mode (Gesture Drawing)
```javascript
1. Switch to "Sign Mode"
2. Draw: ↗️ Upward gesture
3. Result: "happy" detected → Auto-inserted to text
```


</div>
