# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a modern, responsive resume website template built with vanilla HTML, CSS, and JavaScript. It's a static website designed for easy customization and deployment, featuring dark/light themes, smooth animations, print optimization, and accessibility features.

## Common Development Commands

### Local Development
```bash
# Start development server (method 1 - using serve)
npm run start

# Start development server (method 2 - using Python)
npm run dev

# Alternative Python server commands
python3 -m http.server 8000
python -m http.server 8000
```

### Validation and Quality
```bash
# Run basic validation (placeholder command)
npm run test

# Lint code (placeholder command)
npm run lint
```

### Deployment
```bash
# Deploy command (placeholder)
npm run deploy

# Build command (no build process needed for static site)
npm run build
```

## Architecture and Code Structure

### Core Technologies
- **HTML5**: Semantic structure with accessibility considerations
- **CSS3**: Modern features including CSS Grid, Flexbox, and CSS Custom Properties (CSS Variables)
- **Vanilla JavaScript**: No frameworks, modular ES6+ code with proper error handling
- **Font Awesome**: Icon library via CDN

### File Organization
- `index.html` - Single-page application with all content sections
- `styles.css` - Complete styling with theme system and responsive design
- `script.js` - All interactive functionality organized into modules

### CSS Architecture
The CSS uses a **CSS Custom Properties (CSS Variables) system** for theming:
- Light/dark theme support via `[data-theme]` attribute
- Color system defined in `:root` and overridden for dark theme
- Consistent spacing, shadows, and transitions through variables
- Mobile-first responsive design with breakpoints at 768px and 480px

### JavaScript Architecture
The JavaScript is organized into **initialization modules**:
- `initializeTheme()` - Theme toggle and persistence
- `initializeNavigation()` - Smooth scrolling and active state management
- `initializePrintFunctionality()` - Print optimization
- `initializeScrollAnimations()` - Intersection Observer for scroll-based animations
- `initializeContactInfo()` - Copy-to-clipboard functionality
- `initializeKeyboardNavigation()` - Accessibility features

### Key Features Implementation

**Theme System**: Uses `localStorage` for persistence and CSS custom properties for styling
**Navigation**: Throttled scroll listening with smooth scrolling and active state management
**Print Optimization**: Dynamic style injection for print-friendly layouts
**Animations**: Intersection Observer API for performance-optimized scroll animations
**Accessibility**: Keyboard navigation, semantic HTML, and ARIA considerations

## Development Guidelines

### Customization Workflow
1. **Content Updates**: Modify placeholder content in `index.html`
2. **Styling**: Update CSS custom properties in `:root` for color scheme changes
3. **Functionality**: Extend JavaScript modules for additional features

### Theme Customization
To modify colors, edit the CSS custom properties in `styles.css`:
```css
:root {
    --primary-color: #2c5282;      /* Main brand color */
    --secondary-color: #4a90e2;    /* Secondary accent */
    --accent-color: #3182ce;       /* Hover states */
    /* ... other variables */
}
```

### Adding New Sections
1. Add HTML structure to `index.html` following existing patterns
2. Add corresponding styles in `styles.css`
3. Update navigation links in the `<nav>` section
4. Test responsive behavior across breakpoints

### JavaScript Extension Points
- **Event Listeners**: Add to the `DOMContentLoaded` event handler
- **Theme Integration**: Use existing CSS custom properties
- **Animation System**: Use the existing Intersection Observer for new elements
- **Navigation**: Extend the smooth scroll system for new sections

### Performance Considerations
- **CSS**: Uses CSS transforms and opacity for animations (hardware accelerated)
- **JavaScript**: Throttled scroll events and Intersection Observer for performance
- **Images**: Placeholder images should be replaced with optimized assets
- **Loading**: No external dependencies beyond Font Awesome CDN

### Browser Support
Designed for modern browsers with fallbacks:
- CSS Grid with Flexbox fallbacks
- CSS Custom Properties (IE11+ with PostCSS if needed)
- Intersection Observer (polyfill available for older browsers)
- Modern JavaScript features (consider Babel for wider support)

### Print Optimization
The site includes comprehensive print styles:
- Navigation and interactive elements are hidden
- Colors optimized for printing
- Page break controls for better PDF generation
- Dynamic print style injection via JavaScript

## Keyboard Shortcuts
- `Alt + T`: Toggle dark/light theme
- `Alt + P`: Print/save as PDF
- `Alt + ↑/↓`: Navigate between sections

## Deployment Notes
This is a static website that can be deployed to any static hosting service:
- GitHub Pages
- Netlify
- Vercel
- Surge.sh
- Any web server with static file serving

No build process is required - the files can be deployed as-is.