# Design Document

## Overview

This design implements a double round-robin tournament system for the Family and Friends FC Games application. The enhancement modifies the existing fixture generation algorithm to create two fixtures for each pair of players (home and away), improves the weekly scheduling algorithm to handle the increased fixture count, and updates the UI to clearly indicate home/away designations.

## Architecture

### Core Algorithm Changes

The fixture generation will be modified from the current single round-robin approach to a double round-robin system:

**Current Algorithm:**
- For each pair of players (i, j) where i < j, create one fixture
- Results in n*(n-1)/2 total fixtures

**New Algorithm:**
- For each pair of players (i, j) where i ≠ j, create one fixture with i as home and j as away
- Results in n*(n-1) total fixtures (exactly double the current count)

### Weekly Scheduling Enhancement

The existing `organizeFixturesIntoWeeks()` function will be enhanced to:
1. Prioritize separating home/away fixtures between the same players across different weeks
2. Maintain the existing constraint of maximum 3 matches per player per week
3. Handle the increased fixture density efficiently

## Components and Interfaces

### Modified Functions

#### `generateFixtures()`
- **Current Behavior:** Creates single round-robin fixtures
- **New Behavior:** Creates double round-robin fixtures with home/away designation
- **Changes:** 
  - Remove the `i < j` constraint in the nested loop
  - Create fixtures for both (i,j) and (j,i) combinations
  - Ensure proper player1/player2 assignment for home/away semantics

#### `organizeFixturesIntoWeeks()`
- **Current Behavior:** Distributes fixtures across weeks with player match limits
- **New Behavior:** Enhanced to separate home/away fixtures between same players
- **Changes:**
  - Add logic to track and avoid scheduling reciprocal fixtures in the same week
  - Maintain existing player match count constraints
  - Implement conflict detection for same-player-pair fixtures

#### `updateFixturesDisplay()` and `updateResultsDisplay()`
- **Current Behavior:** Shows fixtures without home/away distinction
- **New Behavior:** Clearly indicates home (player1) and away (player2) roles
- **Changes:**
  - Add visual indicators for home/away status
  - Modify fixture card layout to emphasize home team positioning
  - Update styling to differentiate home/away players

### Data Model Changes

#### Fixture Object
No changes to the core fixture data structure required. The existing model already supports the home/away concept:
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

The semantic interpretation changes:
- `player1` = Home team
- `player2` = Away team
- `score1` = Home team score
- `score2` = Away team score

## Error Handling

### Fixture Generation Validation
- Verify that exactly n*(n-1) fixtures are created for n players
- Ensure each player pair has exactly 2 fixtures (one home, one away)
- Validate that no duplicate fixtures exist

### Weekly Scheduling Constraints
- Handle cases where home/away separation is impossible due to scheduling constraints
- Maintain graceful degradation when optimal scheduling cannot be achieved
- Ensure no player exceeds maximum matches per week even with increased fixture density

### UI Error States
- Display appropriate warnings when regenerating fixtures will reset existing data
- Show clear messaging about the double round-robin format change
- Handle edge cases in fixture display when data is inconsistent

## Testing Strategy

### Unit Testing Approach
- **Fixture Generation Tests:**
  - Verify correct fixture count: n*(n-1) for n players
  - Confirm each player pair has exactly 2 fixtures
  - Validate home/away assignment correctness
  
- **Weekly Scheduling Tests:**
  - Test separation of home/away fixtures across weeks
  - Verify player match count constraints are maintained
  - Test edge cases with small and large player counts

- **UI Display Tests:**
  - Confirm home/away visual indicators are present
  - Verify fixture cards display correct player positioning
  - Test responsive behavior with increased fixture count

### Integration Testing
- **End-to-End Tournament Flow:**
  - Generate fixtures → Schedule weeks → Enter results → View standings
  - Test with various player counts (3, 4, 6, 8 players)
  - Verify statistics calculation remains accurate with double fixtures

### Performance Considerations
- **Algorithm Efficiency:** The doubled fixture count should not significantly impact generation time
- **UI Rendering:** Weekly organization should handle increased fixture density smoothly
- **Memory Usage:** Doubled fixture arrays should remain manageable for typical player counts

## Implementation Notes

### Backward Compatibility
- The change is breaking for existing tournaments (requires regeneration)
- Clear user communication about the format change is essential
- Existing player statistics will be reset when fixtures are regenerated

### Visual Design Updates
- Home team positioning: Always display home team first/left
- Visual indicators: Consider using icons (🏠 for home, ✈️ for away) or styling
- Fixture card layout: Maintain existing card structure while adding home/away clarity

### Algorithm Optimization
- The weekly scheduling algorithm may need optimization for larger player counts
- Consider implementing fixture conflict detection to improve scheduling efficiency
- Maintain the existing 3-matches-per-week constraint as a hard limit