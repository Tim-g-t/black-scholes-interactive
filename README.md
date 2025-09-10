# Black-Scholes Interactive Suite

An interactive web-based Black-Scholes option pricing calculator with advanced visualizations for educational and professional use.

## Features

### 🎯 Interactive Modules
- **Geometric Brownian Motion**: Real-time stock price path simulation
- **Option Pricing**: 3D surface visualization of call/put values
- **Greeks Analysis**: Delta, Gamma, Vega, Theta, Rho with interactive charts
- **Dynamic Hedging**: Delta-neutral portfolio simulation with P&L tracking

### 📊 Visualizations
- Animated GBM paths with configurable parameters
- 3D option value surfaces using Plotly.js
- Real-time Greeks sensitivity analysis
- Hedging strategy performance comparison

### 🎛️ Interactive Controls
- Adjustable spot price, strike, volatility, time to maturity
- Real-time parameter updates with instant recalculation
- Multiple simulation paths and scenarios
- Professional dark-themed interface

## Usage

1. Open `black-scholes-interactive copy.html` in a web browser
2. Navigate between tabs to explore different features
3. Adjust parameters using the sliders and inputs
4. Observe real-time updates to calculations and visualizations

## Technical Details

### Mathematical Implementation
- Custom normal CDF approximation (Abramowitz & Stegun method)
- Complete Black-Scholes formula for European options
- All Greeks calculated analytically
- Monte Carlo simulation for GBM paths

### Technology Stack
- React 18 for interactive UI
- Plotly.js for advanced 3D visualizations
- Babel for JSX transformation
- Pure JavaScript mathematical calculations

## Known Issues

⚠️ **Mathematical Issues Identified:**
1. Random number generation uses uniform distribution instead of normal
2. GBM simulation uses drift instead of risk-free rate for risk-neutral paths
3. P&L calculation in hedging simulation needs correction
4. Greeks scaling factors need standardization

## Educational Use

Perfect for:
- Finance courses covering derivatives pricing
- Risk management education
- Quantitative finance demonstrations
- Interactive learning about option Greeks

## Files

- `black-scholes-interactive copy.html` - Main interactive application
- `black-scholes-standalone.html` - Simplified version without external dependencies
- Local JavaScript libraries for offline use

## License

Educational use - see individual library licenses for React, Plotly.js components.

---
*Generated with Claude Code - Interactive financial education tool*