# 🛠️ Local Development Setup

This guide will help you set up the Classic Cushion furniture store for local development after extracting from Lovable/Copilot.

## 📋 Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- Modern web browser (Chrome, Firefox, Safari, Edge)

## 🚀 Quick Start

### 1. **Install Dependencies**
```bash
# Navigate to your project directory
cd ar-furnish-you-2712c9b8-main

# Install all dependencies
npm install
```

### 2. **Start Development Server**
```bash
# Start the development server
npm start
```

The application will be available at: `http://localhost:5173`

## 📁 Project Structure

```
ar-furnish-you-2712c9b8-main/
├── src/
│   ├── components/
│   │   ├── ui/              # Shadcn/ui components
│   │   ├── admin/           # Admin panel components
│   │   └── layout/          # Layout components
│   ├── contexts/              # React state management
│   ├── data/                 # Static data and types
│   ├── pages/                # Route components
│   └── lib/                 # Utility functions
├── public/                    # Static assets
├── dist/                      # Build output (auto-generated)
└── package.json               # Dependencies and scripts
```

## 🔧 Development Features

### ✅ **What's Included:**
- **Hot Module Replacement (HMR)** - Instant updates during development
- **TypeScript Support** - Full type checking and IntelliSense
- **ESLint Integration** - Code quality and consistency
- **Tailwind CSS** - Utility-first styling with JIT compilation
- **React Router** - Client-side routing
- **Context API** - State management
- **Shadcn/ui Components** - Professional UI library

### 🛠️ **Admin Panel Features:**
- 📊 **Analytics Dashboard** - Sales trends and reporting
- 👥 **User Management** - Complete CRUD operations
- 📦 **Product Management** - Full product lifecycle
- 📋 **Inventory Management** - Stock tracking and alerts
- 🚚 **Order Management** - Status updates and tracking
- 🎫 **Support Tickets** - Customer service system
- ⚙️ **Settings** - Store configuration

## 🎯 Available Scripts

```bash
# Development
npm start              # Start development server
npm run dev            # Same as npm start

# Building
npm run build          # Build for production
npm run build:dev      # Build in development mode

# Code Quality
npm run lint           # Run ESLint
npm run type-check      # Run TypeScript type checking

# Testing
npm run test           # Run tests
npm run test:watch     # Run tests in watch mode
npm run test:coverage  # Run tests with coverage
```

## 🔍 Development Workflow

### 1. **Daily Development**
```bash
# Start development server
npm start

# The server will:
# - Start at http://localhost:5173
# - Auto-open in your default browser
# - Support hot reloading for all file changes
# - Show TypeScript errors in console
# - Provide fast refresh with HMR
```

### 2. **Code Quality Checks**
```bash
# Check for TypeScript errors
npm run type-check

# Check for linting issues
npm run lint

# Both checks combined
npm run type-check && npm run lint
```

### 3. **Testing**
```bash
# Run all tests
npm run test

# Run tests in watch mode during development
npm run test:watch

# Check test coverage
npm run test:coverage
```

## 🎨 Customization

### **Environment Variables**
Create a `.env.local` file for local development:
```env
# API Configuration
VITE_API_URL=http://localhost:3001
VITE_API_TIMEOUT=10000

# Feature Flags
VITE_ENABLE_ADMIN=true
VITE_ENABLE_ANALYTICS=false

# Development Settings
VITE_DEV_MODE=true
```

### **Custom Port**
To use a different port than 5173:
```bash
# Windows
set PORT=3001 && npm start

# macOS/Linux
PORT=3001 npm start
```

## 🔧 Troubleshooting

### Common Issues & Solutions

1. **Port Already in Use**
   ```bash
   # Find what's using the port
   netstat -ano | findstr :5173
   
   # Kill the process (Windows)
   taskkill /PID <process_id> /F
   
   # Kill the process (macOS/Linux)
   kill -9 <process_id>
   
   # Or use a different port
   PORT=3001 npm start
   ```

2. **Module Not Found Errors**
   ```bash
   # Clear node_modules and package-lock.json
   rm -rf node_modules package-lock.json
   
   # Reinstall dependencies
   npm install
   ```

3. **TypeScript Errors**
   ```bash
   # Check for type errors
   npm run type-check
   
   # Common fixes:
   # - Missing imports
   # - Interface mismatches
   # - Type assertions
   ```

4. **Build Failures**
   ```bash
   # Clear build cache
   rm -rf dist
   
   # Rebuild
   npm run build
   ```

## 🚀 Production Deployment

When ready for production:

1. **Build the project:**
   ```bash
   npm run build
   ```

2. **Deploy to your preferred platform:**
   - Vercel: `vercel --prod`
   - Netlify: `netlify deploy --prod --dir=dist`
   - GitHub Pages: See `DEPLOYMENT.md`

## 📞 Support

### Getting Help
- 📖 [README.md](./README.md) - Full project documentation
- 🚀 [DEPLOYMENT.md](./DEPLOYMENT.md) - Deployment guide
- 🐛 [GitHub Issues](https://github.com/yourusername/ar-furnish-you/issues) - Report bugs
- 💬 [Discussions](https://github.com/yourusername/ar-furnish-you/discussions) - Ask questions

---

**Happy coding! 🎉 Your furniture store is ready for local development!**
