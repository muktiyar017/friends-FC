# Technology Stack & Architecture

## Tech Stack

### Frontend
- **HTML5**: Semantic markup with modern web standards
- **CSS3**: Custom CSS with CSS Variables for theming
- **Vanilla JavaScript**: No external dependencies, pure ES6+ JavaScript
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox

### Design System
- **Perplexity Design System**: Comprehensive design tokens and component library
- **CSS Variables**: Extensive use of custom properties for consistent theming
- **Dark/Light Mode**: Automatic theme switching based on system preferences
- **Typography**: FKGroteskNeue font family with fallbacks

### Architecture Pattern
- **Single Page Application (SPA)**: Tab-based navigation without page reloads
- **Client-side State Management**: In-memory JavaScript objects for data storage
- **Component-based Structure**: Modular functions for different UI sections
- **Event-driven Updates**: DOM manipulation triggered by user interactions

## Build System

### Development
- **No Build Process**: Direct file serving - open `index.html` in browser
- **No Dependencies**: Zero npm packages or external libraries required
- **Hot Reload**: Manual browser refresh for changes

### Testing
- **Manual Testing**: Browser-based testing across different devices
- **Cross-browser Compatibility**: Modern browsers (Chrome, Firefox, Safari, Edge)

### Deployment
- **Static Hosting**: Can be deployed to any static file server
- **CDN Ready**: Single HTML file with embedded CSS/JS
- **No Server Required**: Fully client-side application

## Common Commands

Since this is a static HTML application, there are no build commands. Development workflow:

```bash
# Development
open index.html  # macOS
# or simply double-click the file

# Testing on local server (optional)
python -m http.server 8000  # Python 3
# or
python -m SimpleHTTPServer 8000  # Python 2

# Deployment
# Simply upload index.html to any web server or static hosting service
```

## Code Organization

- **Single File Architecture**: All code contained in `index.html`
- **Embedded Styles**: CSS within `<style>` tags in document head
- **Embedded Scripts**: JavaScript within `<script>` tags before closing body
- **Modular Functions**: Well-organized JavaScript functions by feature area