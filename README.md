# Van Gogh Gram: Digital Art Archive & Data Visualization

A curated digital journey through 50+ Van Gogh masterpieces. Explore color palettes, technical nuances, and psychological depth via data visualization.

데이터 시각화로 재해석한 반 고흐의 50여 걸작들. 붓터치 너머의 색채와 심리를 분석한 디지털 아카이브입니다.

## 🌟 Features

- **Interactive Art Archive**: Browse through 50+ Van Gogh masterpieces
- **Data Visualization**: 
  - Color palette analysis (5 dominant colors)
  - Color meaning analysis
  - Psychological mood meter
  - Period-based artwork statistics
- **Bilingual Support**: English and Korean (한국어)
- **Interactive Map**: Explore Van Gogh's journey across Europe
- **Color Studio**: Detailed analysis of each artwork's color psychology

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for CDN resources)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/vangoghmuseum/vangogh.git
cd vangogh
```

2. Open `index.html` in your web browser, or use a local server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js (http-server)
npx http-server
```

3. Navigate to `http://localhost:8000` in your browser

## 📁 Project Structure

```
van-gogh-museum/
├── index.html              # Main HTML file
├── script.js              # JavaScript logic
├── styles.css             # CSS styles
├── images/                # Image assets
│   ├── *.jpg             # Artwork images
│   ├── *.svg             # SVG graphics
│   ├── screenshot.jpg    # Open Graph image
│   └── sunflower.png     # Favicon
├── location.json          # Location data for map
├── period.json            # Period data
├── van_gogh_artwork_en.json  # English artwork data
└── van_gogh_artwork_kr.json  # Korean artwork data
```

## 🎨 Usage

1. **Welcome Page**: Click on the doors to enter
2. **Reception Page**: Choose your destination:
   - **Map of Van Gogh**: Interactive map showing Van Gogh's journey
   - **Colors Studio**: Explore artworks with detailed color analysis
3. **Navigation**: 
   - Click to explore
   - Drag to navigate
   - Hover to discover

## 🌐 GitHub Pages

This project is configured for GitHub Pages. To deploy:

1. Push to the `main` branch
2. Go to Settings > Pages in your GitHub repository
3. Select source branch (usually `main`)
4. Your site will be available at: `https://vangoghmuseum.github.io/vangogh/`

## 📊 Data Sources

- Artwork data: Curated from Van Gogh Museum archives
- Color analysis: Based on digital color extraction
- Psychological analysis: Interpreted from historical context

## 👥 Authors

- **Nguyen Vu Quynh Nhu** / **Yumi Won**
- Email: nv.quynhu26@gmail.com
- Instagram: [@nv.artista](https://instagram.com/nv.artista)

## 📝 License

This project is for educational and research purposes.

## 🙏 Acknowledgments

- Van Gogh Museum, Amsterdam
- Data visualization inspired by the works of Vincent van Gogh
- Built with D3.js for interactive visualizations

## 🔗 Links

- [Live Demo](https://vangoghmuseum.github.io/vangogh/)
- [GitHub Repository](https://github.com/vangoghmuseum/vangogh)

---

**Notice**: Best viewed on Desktop / PC에서 가장 잘 보입니다

