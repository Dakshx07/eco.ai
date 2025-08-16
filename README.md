# 🌍 EcoPredict AI - Climate Intelligence Platform

A modern, AI-powered frontend application for climate risk prediction and sustainable living. Built with React, TypeScript, Tailwind CSS, and cutting-edge data visualization libraries.

![EcoPredict AI](https://img.shields.io/badge/EcoPredict-AI-green) ![React](https://img.shields.io/badge/React-18.2.0-blue) ![TypeScript](https://img.shields.io/badge/TypeScript-5.2.2-blue) ![Tailwind](https://img.shields.io/badge/Tailwind-3.3.0-38B2AC)

## ✨ Features

### 🎯 **Core Functionality**
- **Climate Risk Predictions** - AI-powered forecasts for floods, droughts, heatwaves, and storms
- **Interactive Climate Maps** - Leaflet.js integration with risk zone visualization
- **What-If Simulator** - Real-time scenario modeling with adjustable climate parameters
- **Eco Tips & Gamification** - Sustainable action recommendations with achievement system
- **Community Contributions** - Data submission forms and leaderboard
- **Personalized Profiles** - Progress tracking and personalized recommendations

### 🎨 **Design & UX**
- **Modern UI/UX** - Clean, responsive design with glassmorphism effects
- **Smooth Animations** - Framer Motion powered transitions and micro-interactions
- **Eco-Friendly Theme** - Green and blue color palette with nature-inspired design
- **Responsive Design** - Optimized for desktop, tablet, and mobile devices
- **Accessibility** - WCAG compliant with proper contrast and keyboard navigation

### 📊 **Data Visualization**
- **Chart.js Integration** - Line, bar, area, and doughnut charts for climate data
- **Interactive Maps** - Leaflet.js with custom markers and risk zone polygons
- **Real-time Updates** - Live data simulation with mock climate predictions
- **Risk Analysis** - Visual representation of climate risk factors

## 🚀 Technology Stack

### **Frontend Framework**
- **React 18.2.0** - Latest React with hooks and modern patterns
- **TypeScript 5.2.2** - Type-safe development with interfaces
- **Next.js 14.0.0** - React framework with app router

### **Styling & UI**
- **Tailwind CSS 3.3.0** - Utility-first CSS framework
- **Custom Design System** - Eco-friendly color palette and components
- **Responsive Grid** - CSS Grid and Flexbox layouts

### **Animation & Interactions**
- **Framer Motion 10.16.4** - Production-ready motion library
- **Custom Animations** - Staggered animations and micro-interactions
- **Smooth Transitions** - Page transitions and component animations

### **Data Visualization**
- **Chart.js 4.4.0** - Flexible charting library
- **React-Chartjs-2 5.2.0** - React wrapper for Chart.js
- **Leaflet.js 1.9.4** - Interactive maps and geospatial data
- **React-Leaflet 4.2.1** - React components for Leaflet

### **Icons & UI Elements**
- **Lucide React 0.292.0** - Beautiful, customizable icons
- **Custom Components** - Reusable UI components with consistent design

## 📁 Project Structure

```
ecopredictAI/
├── components/          # Reusable React components
│   └── Layout.tsx      # Main layout with navigation
├── pages/              # Next.js pages
│   ├── index.tsx       # Dashboard
│   ├── map.tsx         # Climate risk map
│   ├── predictions.tsx # AI climate forecasts
│   ├── simulator.tsx   # What-if scenario simulator
│   ├── tips.tsx        # Eco tips & achievements
│   ├── contributions.tsx # Data submission & community
│   └── profile.tsx     # User profile & progress
├── data/               # Mock data and interfaces
│   └── mockData.ts     # Climate data, tips, achievements
├── lib/                # Utility functions
│   └── utils.ts        # Helper functions and constants
├── styles/             # Global styles
│   └── globals.css     # Tailwind CSS and custom styles
├── package.json        # Dependencies and scripts
├── tailwind.config.js  # Tailwind configuration
├── tsconfig.json       # TypeScript configuration
└── README.md           # Project documentation
```

## 🛠️ Installation & Setup

### **Prerequisites**
- Node.js 18+ 
- npm or yarn package manager

### **1. Clone the Repository**
```bash
git clone <repository-url>
cd ecopredictAI
```

### **2. Install Dependencies**
```bash
npm install
# or
yarn install
```

### **3. Run Development Server**
```bash
npm run dev
# or
yarn dev
```

### **4. Open in Browser**
Navigate to `http://localhost:3000` to view the application.

## 🎯 Key Pages & Features

### **🏠 Dashboard (`/`)**
- Climate risk overview with live updates
- User statistics and progress tracking
- Interactive charts for climate trends
- Quick action buttons for eco-friendly activities

### **🗺️ Climate Map (`/map`)**
- Interactive Leaflet.js map with risk zones
- Custom markers for different climate risks
- Risk level visualization with color coding
- Detailed popups with risk information

### **🔮 AI Predictions (`/predictions`)**
- Multi-timeframe climate forecasts (7, 30, 90 days)
- Temperature, rainfall, and risk predictions
- Interactive charts with Chart.js
- AI-powered insights and recommendations

### **🎮 What-If Simulator (`/simulator`)**
- Real-time parameter adjustment (CO₂, temperature, rainfall, wind)
- Predefined climate scenarios
- Live chart updates based on parameters
- Risk impact analysis and recommendations

### **💡 Eco Tips (`/tips`)**
- Categorized sustainable action recommendations
- Progress tracking and completion system
- Achievement badges and gamification
- CO₂ offset calculations

### **🤝 Contributions (`/contributions`)**
- Climate data submission forms
- Community leaderboard
- Data validation and processing
- Community impact statistics

### **👤 User Profile (`/profile`)**
- Personal achievement tracking
- Progress visualization with charts
- CO₂ offset history
- Personalized eco recommendations

## 🎨 Design System

### **Color Palette**
- **Eco Green** (`#22c55e`) - Primary brand color
- **Ocean Blue** (`#0ea5e9`) - Secondary accent
- **Earth Yellow** (`#eab308`) - Warning and highlights
- **Neutral Grays** - Text and backgrounds

### **Typography**
- **Inter Font** - Modern, readable sans-serif
- **Hierarchical Scale** - Consistent heading sizes
- **Responsive Text** - Adaptive font sizing

### **Components**
- **Cards** - Rounded corners with subtle shadows
- **Buttons** - Gradient backgrounds with hover effects
- **Forms** - Clean inputs with focus states
- **Charts** - Custom styling for data visualization

## 📱 Responsive Design

### **Breakpoints**
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

### **Mobile-First Approach**
- Touch-friendly interactions
- Optimized navigation for small screens
- Responsive charts and maps
- Adaptive layouts and typography

## 🚀 Performance Features

### **Optimizations**
- **Code Splitting** - Lazy loading of components
- **Image Optimization** - Next.js image optimization
- **Bundle Analysis** - Optimized dependency management
- **Lazy Loading** - Charts and maps loaded on demand

### **Animations**
- **Hardware Acceleration** - GPU-accelerated animations
- **Reduced Motion** - Respects user preferences
- **Performance Monitoring** - Smooth 60fps animations

## 🔧 Customization

### **Theming**
- Easy color scheme modification in `tailwind.config.js`
- Custom CSS variables for consistent theming
- Component-level style customization

### **Data Integration**
- Replace mock data with real API endpoints
- Customize chart configurations
- Add new climate risk types

### **Component Extension**
- Modular component architecture
- Reusable utility functions
- Consistent prop interfaces

## 🧪 Testing & Quality

### **Code Quality**
- **TypeScript** - Static type checking
- **ESLint** - Code linting and formatting
- **Prettier** - Consistent code formatting

### **Browser Support**
- **Modern Browsers** - Chrome, Firefox, Safari, Edge
- **Mobile Browsers** - iOS Safari, Chrome Mobile
- **Progressive Enhancement** - Graceful degradation

## 📈 Future Enhancements

### **Planned Features**
- **Real-time Data** - Live climate data integration
- **User Authentication** - Login and user management
- **Advanced Analytics** - Machine learning insights
- **Mobile App** - React Native companion app
- **API Integration** - Backend service connectivity

### **Technical Improvements**
- **PWA Support** - Progressive web app features
- **Offline Capability** - Service worker implementation
- **Performance Monitoring** - Analytics and error tracking
- **Accessibility** - Enhanced screen reader support

## 🤝 Contributing

### **Development Guidelines**
1. Follow TypeScript best practices
2. Use consistent component patterns
3. Maintain responsive design principles
4. Add proper error handling
5. Include accessibility features

### **Code Style**
- Use functional components with hooks
- Implement proper TypeScript interfaces
- Follow Tailwind CSS conventions
- Maintain consistent naming conventions

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **Climate Data** - Mock data inspired by real climate patterns
- **Design Inspiration** - Modern eco-friendly design principles
- **Open Source** - Built with amazing open-source libraries
- **Community** - Feedback and contributions from users

---

**Built with ❤️ for a sustainable future**

*EcoPredict AI - Empowering climate intelligence through technology*
# eco.ai
