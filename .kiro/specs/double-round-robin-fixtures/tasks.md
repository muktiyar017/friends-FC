# Implementation Plan

- [x] 1. Update fixture generation algorithm for double round-robin
  - Modify the `generateFixtures()` function to create n*(n-1) fixtures instead of n*(n-1)/2
  - Remove the `i < j` constraint in the nested loop to create both home and away fixtures
  - Ensure proper player1 (home) and player2 (away) assignment for each fixture pair
  - _Requirements: 1.1, 1.2, 1.3, 1.5_

- [ ] 2. Enhance weekly scheduling algorithm
  - [ ] 2.1 Modify `organizeFixturesIntoWeeks()` to separate home/away fixtures
    - Add logic to track reciprocal fixtures between the same player pairs
    - Implement conflict detection to avoid scheduling home/away fixtures in the same week
    - Maintain existing 3-matches-per-week constraint while handling doubled fixture count
    - _Requirements: 2.1, 2.2, 2.3, 4.1, 4.2_

  - [ ]* 2.2 Add fixture conflict detection helper function
    - Create utility function to identify if two fixtures are reciprocal (same players, opposite home/away)
    - Implement efficient lookup for existing week assignments when scheduling fixtures
    - _Requirements: 2.2, 2.3_

- [ ] 3. Update fixture display UI for home/away indication
  - [x] 3.1 Modify `updateFixturesDisplay()` to show home/away designations
    - Add visual indicators for home team (player1) and away team (player2)
    - Update fixture card layout to emphasize home team positioning
    - Ensure consistent home/away labeling across all fixture cards
    - _Requirements: 3.1, 3.2_

  - [x] 3.2 Update `updateResultsDisplay()` for home/away clarity
    - Maintain home/away order in score input fields
    - Add visual cues to distinguish home and away teams in results entry
    - Ensure completed results display preserves home/away designation
    - _Requirements: 3.2, 3.3, 3.4_

- [ ] 4. Update tournament overview and statistics
  - [ ] 4.1 Modify fixture count calculations and displays
    - Update tournament overview to show correct total fixture count (n*(n-1))
    - Adjust estimated tournament duration calculations for doubled fixtures
    - Update progress indicators to reflect new fixture totals
    - _Requirements: 1.5, 4.3_

  - [ ] 4.2 Enhance fixture regeneration warnings
    - Update confirmation dialog to mention double round-robin format
    - Clearly communicate the change from single to double round-robin
    - Maintain existing data reset warnings for user awareness
    - _Requirements: 5.1, 5.2, 5.4_

- [ ]* 5. Add validation and error handling
  - Create validation function to verify correct fixture generation (exactly 2 fixtures per player pair)
  - Add error handling for edge cases in weekly scheduling with increased fixture density
  - Implement graceful degradation when optimal home/away separation cannot be achieved
  - _Requirements: 2.4, 4.4_

- [ ]* 6. Performance optimization for larger tournaments
  - Optimize weekly scheduling algorithm for handling doubled fixture count efficiently
  - Ensure UI rendering performance remains smooth with increased fixture density
  - Add safeguards against infinite loops in scheduling algorithm with complex constraints
  - _Requirements: 4.1, 4.2, 4.4_