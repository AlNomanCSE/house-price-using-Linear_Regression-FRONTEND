# House Price Predictor - Frontend

[![Next.js](https://img.shields.io/badge/Next.js-14.0.0-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue.svg)](https://typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.3.0-38B2AC.svg)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A modern, responsive web application for predicting house prices using machine learning. Built with Next.js, TypeScript, and Tailwind CSS, this frontend provides an intuitive interface for real estate price predictions and data analytics.

## 🏠 Overview

This frontend application provides:
- **Interactive Price Prediction**: Input house features and get instant price estimates
- **Data Visualization**: Beautiful charts and graphs showing model performance
- **Model Analytics**: Detailed insights into the machine learning model
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Real-time Updates**: Live data fetching from the backend API

## 🔗 Related Repository

**Backend API**: [house-price-using-Linear_Regression-BACKEND](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND)

> ⚠️ **Important**: This frontend requires the backend API to be running. Please set up the backend first before using this application.

## ✨ Features

- **🎯 Price Prediction**: Easy-to-use form for inputting house characteristics
- **📊 Analytics Dashboard**: Model performance metrics and data insights
- **📈 Interactive Charts**: Visual representations of predictions and data patterns
- **🎨 Modern UI**: Clean, professional interface with smooth animations
- **📱 Mobile Responsive**: Optimized for all screen sizes
- **⚡ Fast Loading**: Built with Next.js for optimal performance
- **🔄 Real-time Data**: Live updates from the machine learning model

## 🛠️ Tech Stack

- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **HTTP Client**: Axios
- **Charts**: Recharts
- **Icons**: Lucide React
- **Build Tool**: Next.js built-in bundler

## 📋 Prerequisites

- Node.js 18 or higher
- npm, yarn, or pnpm
- Backend API running (see [backend repository](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND))

## 🚀 Installation

```bash
# Clone the repository
git clone git@github.com:AlNomanCSE/house-price-using-Linear_Regression-FRONTEND.git
cd house-price-using-Linear_Regression-FRONTEND

# Install dependencies
npm install
# or
yarn install
# or
pnpm install
```

## ⚙️ Configuration

### Environment Variables

Create a `.env.local` file in the root directory:

```env
# Backend API URL
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000

# Optional: Enable development mode
NODE_ENV=development
```

### API Configuration

The default API base URL is set to `http://localhost:5000`. If your backend is running on a different port or domain, update the `API_BASE_URL` constant in `app/page.tsx`:

```typescript
const API_BASE_URL = process.env.NEXT_PUBLIC_API_BASE_URL || 'http://localhost:5000';
```

## 🏃‍♂️ Running the Application

### Development Mode

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Production Build

```bash
# Build the application
npm run build

# Start the production server
npm run start
```

## 📱 Application Structure

```
house-price-frontend/
├── app/
│   ├── globals.css         # Global styles
│   ├── layout.tsx          # Root layout component
│   └── page.tsx           # Main application page
├── public/                # Static assets
├── package.json          # Dependencies and scripts
├── tailwind.config.js    # Tailwind CSS configuration
├── next.config.js        # Next.js configuration
├── tsconfig.json         # TypeScript configuration
└── README.md            # This file
```

## 🎯 Usage Guide

### 1. Setup Backend
First, ensure the backend API is running:
```bash
# In the backend repository
git clone git@github.com:AlNomanCSE/house-price-using-Linear_Regression-BACKEND.git
cd house-price-using-Linear_Regression-BACKEND
# Follow backend setup instructions
uv run python app.py
```

### 2. Start Frontend
```bash
# In this repository
npm run dev
```

### 3. Train the Model
1. Open [http://localhost:3000](http://localhost:3000)
2. Click "Train Model" to initialize the machine learning model
3. Wait for training completion

### 4. Make Predictions
1. Navigate to the "Predict Price" tab
2. Enter house details:
   - **Living Area**: Square footage of the house
   - **Bedrooms**: Number of bedrooms above ground
   - **Overall Quality**: Quality rating (1-10)
3. Click "Predict Price" to get the estimated value

### 5. View Analytics
1. Switch to the "Analytics" tab
2. View model performance metrics
3. Generate and explore various visualizations

## 🎨 Features Overview

### Price Prediction Interface
- **Input Form**: Intuitive form with validation
- **Real-time Results**: Instant price calculations
- **Error Handling**: Graceful error messages
- **Loading States**: Visual feedback during API calls

### Analytics Dashboard
- **Model Metrics**: RMSE, R² score, and other performance indicators
- **Dataset Overview**: Summary statistics of the training data
- **Feature Importance**: Visual representation of feature coefficients
- **Comparison Charts**: Actual vs predicted price visualizations

### User Experience
- **Responsive Design**: Works on all devices
- **Dark/Light Theme**: Modern color scheme
- **Smooth Animations**: Engaging user interactions
- **Accessibility**: WCAG compliant design

## 🔧 Customization

### Styling
The application uses Tailwind CSS for styling. Modify styles in:
- `app/globals.css` for global styles
- `tailwind.config.js` for theme customization
- Component files for component-specific styles

### API Integration
Update API endpoints in `app/page.tsx`:
```typescript
// Change base URL
const API_BASE_URL = 'https://your-api-domain.com';

// Add new endpoints
const endpoints = {
  train: '/train',
  predict: '/predict',
  metrics: '/metrics',
  // Add new endpoints here
};
```

### Adding New Features
1. Create new components in the `app/` directory
2. Add new API calls using Axios
3. Update the UI with new tabs or sections
4. Test the integration with the backend

## 📊 API Integration

This frontend integrates with the following backend endpoints:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/train` | POST | Train the ML model |
| `/predict` | POST | Get price predictions |
| `/metrics` | GET | Get model performance |
| `/plot/<type>` | GET | Generate visualizations |
| `/data-summary` | GET | Get dataset statistics |

For detailed API documentation, see the [backend repository](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND#-api-endpoints).

## 🚀 Deployment

### Vercel (Recommended)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/AlNomanCSE/house-price-using-Linear_Regression-FRONTEND)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Set environment variables in Vercel dashboard
NEXT_PUBLIC_API_BASE_URL=https://your-backend-api.com
```

### Netlify

```bash
# Build the application
npm run build

# Deploy to Netlify
# Upload the 'out' directory to Netlify
```

### Docker

```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000
CMD ["npm", "start"]
```

### Self-hosted

```bash
# Build for production
npm run build

# Start the server
npm start

# Or use PM2 for process management
pm2 start "npm start" --name house-price-frontend
```

## 🧪 Testing

### Manual Testing Checklist

- [ ] Model training works correctly
- [ ] Price predictions are accurate
- [ ] All charts load and display properly
- [ ] Responsive design works on mobile
- [ ] Error handling works for API failures
- [ ] Loading states display correctly

### API Testing

Test the backend connection:

```bash
# Check if backend is running
curl http://localhost:5000/

# Test model training
curl -X POST http://localhost:5000/train

# Test prediction
curl -X POST http://localhost:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"GrLivArea": 2000, "BedroomAbvGr": 3, "OverallQual": 7}'
```

## 🐛 Troubleshooting

### Common Issues

1. **"Network Error" when training model**
   - Check if backend is running on port 5000
   - Verify CORS is enabled in the backend
   - Check the API_BASE_URL configuration

2. **Plots not loading**
   - Ensure model is trained first
   - Check browser console for errors
   - Verify backend plot endpoints are working

3. **Styling issues**
   - Clear browser cache
   - Check if Tailwind CSS is properly configured
   - Verify all CSS files are loading

4. **TypeScript errors**
   - Run `npm run type-check` to check for type errors
   - Update type definitions if needed

### Debug Mode

Enable debug mode by setting:
```env
NODE_ENV=development
NEXT_PUBLIC_DEBUG=true
```

### Performance Issues

- Check Network tab in browser DevTools
- Monitor API response times
- Use Next.js built-in performance metrics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test thoroughly
5. Commit your changes (`git commit -m 'Add some amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Development Guidelines

- Follow TypeScript best practices
- Use Tailwind CSS for styling
- Ensure responsive design
- Add proper error handling
- Write clear commit messages

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Links

- **Backend Repository**: [house-price-using-Linear_Regression-BACKEND](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND)
- **Live Demo**: [Demo Link](https://your-deployment-url.vercel.app) *(Add your deployment URL)*
- **API Documentation**: [Backend API Docs](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND#-api-endpoints)

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-FRONTEND/issues)
- **Discussions**: [GitHub Discussions](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-FRONTEND/discussions)
- **Backend Issues**: [Backend Issues](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND/issues)

## 🙏 Acknowledgments

- **Frontend**: Built with [Next.js](https://nextjs.org/) and [React](https://reactjs.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) for beautiful, responsive design
- **Charts**: [Recharts](https://recharts.org/) for data visualization
- **Icons**: [Lucide React](https://lucide.dev/) for beautiful icons
- **Backend**: Powered by the [Flask ML API](https://github.com/AlNomanCSE/house-price-using-Linear_Regression-BACKEND)

## 📸 Screenshots

*Add screenshots of your application here to showcase the UI*

### Main Dashboard
![Main Dashboard](screenshots/dashboard.png)

### Price Prediction
![Price Prediction](screenshots/prediction.png)

### Analytics View
![Analytics](screenshots/analytics.png)

---

**Made with ❤️ by [AlNomanCSE](https://github.com/AlNomanCSE)**

> 💡 **Tip**: Star this repository if you found it helpful!