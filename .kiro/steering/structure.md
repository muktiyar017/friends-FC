# Project Structure & Organization

## File Structure

```
/
├── index.html          # Main application file (contains HTML, CSS, JS)
├── .vscode/
│   └── settings.json   # VSCode configuration
└── .kiro/
    └── steering/       # AI assistant guidance documents
        ├── product.md  # Product overview and features
        ├── tech.md     # Technology stack and architecture
        └── structure.md # This file - project organization
```

## Code Organization within index.html

### HTML Structure
- **Document Head**: Meta tags, title, embedded CSS styles
- **App Header**: Branding and description section
- **Navigation Tabs**: Main application navigation (Players, Fixtures, Results, League Table)
- **Tab Content Sections**: Four main functional areas organized as tab panels

### CSS Organization
- **Design System Variables**: Comprehensive CSS custom properties for colors, typography, spacing
- **Base Styles**: HTML element defaults and typography
- **Component Styles**: Reusable UI components (buttons, forms, cards, tables)
- **Layout Utilities**: Flexbox, grid, and spacing utilities
- **Responsive Design**: Mobile-first media queries
- **Theme Support**: Light/dark mode variables and overrides

### JavaScript Organization

#### Global State
- `players[]` - Array of player objects with stats
- `fixtures[]` - Array of fixture objects with match details
- `weeklyFixtures[]` - Organized fixture data by week
- `nextId` - Auto-incrementing ID counter

#### Core Functions by Feature Area

**Player Management**
- `addPlayer()` - Add new player to roster
- `removePlayer(id)` - Remove player and related fixtures
- `updatePlayersDisplay()` - Refresh player list UI

**Fixture Generation**
- `generateFixtures()` - Create double round-robin tournament (each player plays every other player twice)
- `organizeFixturesIntoWeeks()` - Optimized weekly scheduling (max 3 matches per player per week)
- `updateFixturesDisplay()` - Render fixture cards with weekly organization and home/away indicators

**Results Management**
- `submitResult(fixtureId)` - Record match scores
- `updateResultsDisplay()` - Show pending matches by week
- `recalculateStandings()` - Update all player statistics

**League Table**
- `updateLeagueTable()` - Sort and display current standings
- `updateStatistics()` - Calculate tournament overview stats

**Utility Functions**
- `switchTab(tabName)` - Handle navigation between sections
- `showMessage(type, message)` - Display success/error notifications
- `toggleWeek(weekNumber)` - Collapsible week sections

## Data Models

### Player Object
```javascript
{
  id: number,           // Unique identifier
  name: string,         // Player name
  mp: number,           // Matches played
  w: number,            // Wins
  d: number,            // Draws
  l: number,            // Losses
  gf: number,           // Goals for
  ga: number,           // Goals against
  gd: number,           // Goal difference
  pts: number           // Points (3 for win, 1 for draw)
}
```

### Fixture Object
```javascript
{
  id: number,           // Unique identifier
  player1: number,      // Home player ID
  player2: number,      // Away player ID
  week: number,         // Assigned week number
  score1: number|null,  // Home player score
  score2: number|null,  // Away player score
  completed: boolean    // Match completion status
}
```

## UI Component Patterns

- **Card Layout**: Primary container for content sections
- **Tab Navigation**: Main application navigation pattern
- **Grid Layouts**: Responsive grids for fixtures and statistics
- **Collapsible Sections**: Weekly organization with expand/collapse
- **Form Controls**: Consistent input styling and validation
- **Status Messages**: Success/error feedback system