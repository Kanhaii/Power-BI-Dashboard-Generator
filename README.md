# AI Power BI Dashboard Generator

A complete AI-powered web application that automatically generates interactive Power BI-style dashboards by analyzing uploaded datasets.

## 🎯 Features

### Core Functionality
- **Automatic Data Analysis**: Intelligent detection of data types, patterns, correlations, and trends
- **Smart Chart Generation**: AI-powered recommendations for optimal chart types based on data characteristics
- **Interactive Dashboard**: Responsive grid layout with filters, drill-downs, and real-time updates
- **AI-Generated Insights**: Natural language business intelligence insights
- **Professional UI**: Modern, premium, enterprise-grade dashboard interface

### Supported Chart Types
- Line Charts (Time series, trends)
- Bar Charts (Category comparison)
- Pie/Donut Charts (Proportions)
- Scatter Plots (Correlations)
- Histograms (Distributions)
- Heatmaps (Intensity, correlation matrices)
- Area Charts (Cumulative trends)
- Box Plots (Statistical distributions)

### Data Support
- CSV files
- Excel (.xlsx, .xls)
- Up to 50MB file size
- Automatic format validation

## 🚀 Getting Started

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL (optional, for database)
- Docker & Docker Compose (optional)

### Quick Start (Local Development)

#### 1. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Create .env file
cp .env.example .env

# Configure your OpenAI API key in .env
# OPENAI_API_KEY=your-key-here

# Run the server
python main.py
```

Backend will be available at `http://localhost:8000`
API documentation: `http://localhost:8000/api/docs`

#### 2. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Create environment file
echo "VITE_API_URL=http://localhost:8000/api/v1" > .env.local

# Run development server
npm run dev
```

Frontend will be available at `http://localhost:3000`

### Docker Deployment

```bash
# Build and run with Docker Compose
docker-compose up --build

# Backend: http://localhost:8000
# Frontend: http://localhost:3000
```

## 📋 Project Structure

```
Power BI Dashboard Generator/
├── backend/                    # FastAPI backend
│   ├── app/
│   │   ├── api/               # API routes
│   │   ├── services/          # Business logic
│   │   │   ├── data_analyzer.py
│   │   │   ├── chart_recommender.py
│   │   │   └── ai_insights.py
│   │   ├── utils/             # Helper functions
│   │   └── config.py          # Configuration
│   ├── uploads/               # User file uploads
│   ├── main.py               # FastAPI app entry
│   ├── requirements.txt       # Python dependencies
│   └── Dockerfile            # Docker configuration
│
├── frontend/                  # React frontend
│   ├── src/
│   │   ├── components/        # Reusable components
│   │   ├── pages/            # Page components
│   │   ├── services/         # API services
│   │   ├── hooks/            # Custom React hooks
│   │   ├── styles/           # Global styles
│   │   ├── App.jsx           # Main app component
│   │   └── main.jsx          # Entry point
│   ├── public/               # Static assets
│   ├── package.json          # Node dependencies
│   ├── vite.config.js        # Vite configuration
│   ├── tailwind.config.js    # Tailwind CSS config
│   └── Dockerfile            # Docker configuration
│
├── docker-compose.yml        # Docker orchestration
└── README.md                 # This file
```

## 🔧 API Endpoints

### Upload & Analysis
- `POST /api/v1/upload/upload` - Upload and analyze dataset
  - Request: Multipart form with file
  - Response: Analysis results, charts, insights

### Dashboard Operations
- `GET /api/v1/dashboard/data/{file_id}` - Get dataset preview
- `GET /api/v1/dashboard/filter` - Filter dataset
- `POST /api/v1/dashboard/export/pdf` - Export as PDF

### Health Check
- `GET /api/v1/upload/health` - Server health status

## 🎨 UI/UX Features

### Design
- Modern, clean interface with glassmorphism effects
- Dark/Light mode support
- Responsive grid layout (mobile, tablet, desktop)
- Smooth animations with Framer Motion
- Professional color palette (Blue, Purple, White)

### Interactions
- Drag-and-drop file upload
- Real-time chart updates
- Dynamic filtering and search
- Hover tooltips and animations
- Export dashboards as PDF/PNG

## 🤖 AI Features

### Data Analysis
- Automatic data type detection
- Missing value analysis
- Outlier detection
- Correlation analysis
- Trend identification

### Insight Generation
- Statistical insights
- Business intelligence
- Trend analysis
- Anomaly detection
- Actionable recommendations

### Chart Recommendations
- Context-aware chart selection
- Optimal layout generation
- KPI identification
- Responsive grid positioning

## 📦 Technology Stack

### Backend
- **Framework**: FastAPI
- **Language**: Python 3.11
- **Data Processing**: Pandas, NumPy, Scikit-learn
- **AI/ML**: OpenAI API
- **Visualization**: Plotly
- **Database**: PostgreSQL (optional)
- **Auth**: JWT

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS, ShadCN UI
- **Animations**: Framer Motion
- **Charts**: Recharts, Plotly
- **Icons**: Lucide React

### DevOps
- **Containerization**: Docker
- **Orchestration**: Docker Compose
- **Deployment**: Vercel, Render, Railway, AWS, Azure

## 🔐 Security Features

- JWT authentication
- CORS configuration
- File validation and sanitization
- Rate limiting ready
- Environment variable management
- Secure API endpoints

## 📈 Advanced Features

### Dashboard Generation
- Automatic layout optimization
- Responsive grid system
- Chart prioritization
- KPI card generation
- Insight placement

### Data Handling
- Large file support (up to 50MB)
- Multiple file format support
- Data preview and exploration
- Real-time filtering
- Data validation

### Export Options
- PDF reports
- PNG chart exports
- CSV data export
- Dashboard snapshots
- Scheduled reports (planned)

## 🚀 Deployment

### Vercel (Frontend)
```bash
cd frontend
vercel deploy
```

### Render (Backend)
```bash
# Connect your GitHub repository to Render
# Set environment variables
# Deploy
```

### AWS EC2
```bash
# SSH into instance
# Clone repository
# Run docker-compose up
```

### Azure Container Instances
```bash
# Push Docker images to Azure Container Registry
# Create container instances
# Configure networking
```

## 📊 Sample Data

To test the application, use sample CSV files with:
- Sales data (dates, amounts, categories)
- Customer information (demographics, regions)
- Product inventory (quantities, prices, categories)
- Performance metrics (KPIs, trends)

## 🔮 Future Enhancements

- [ ] Multi-user support with authentication
- [ ] Saved dashboards and templates
- [ ] Real-time data connections
- [ ] Custom dashboard builder
- [ ] Scheduled report generation
- [ ] Advanced predictive analytics
- [ ] Natural language querying ("Chat with Data")
- [ ] Power BI API integration
- [ ] Mobile app
- [ ] Collaborative features

## 🐛 Troubleshooting

### Backend not responding
```bash
# Check if service is running
curl http://localhost:8000/api/v1/upload/health

# Check logs
docker logs powerbi-backend
```

### Frontend build errors
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
npm run build
```

### File upload fails
- Check file size (max 50MB)
- Verify file format (CSV, XLSX, XLS)
- Ensure backend is running
- Check CORS configuration

## 📝 License

This project is licensed under the MIT License.

## 👨‍💻 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Built with ❤️ using React, FastAPI, and AI**
