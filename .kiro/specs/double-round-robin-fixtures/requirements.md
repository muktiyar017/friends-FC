# Requirements Document

## Introduction

The current fixture generation algorithm in the Family and Friends FC Games application only creates a single round-robin tournament where each player plays every other player once. This enhancement will implement a proper double round-robin system where each player plays every other player twice - once as the "home" team and once as the "away" team, creating a more comprehensive and fair tournament structure.

## Requirements

### Requirement 1

**User Story:** As a tournament organizer, I want each player to play every other player exactly twice (home and away), so that the tournament is more comprehensive and fair with balanced fixtures.

#### Acceptance Criteria

1. WHEN fixtures are generated THEN each pair of players SHALL have exactly two fixtures created
2. WHEN two fixtures are created for a pair of players THEN one fixture SHALL have Player A as player1 (home) and Player B as player2 (away)
3. WHEN two fixtures are created for a pair of players THEN the second fixture SHALL have Player B as player1 (home) and Player A as player2 (away)
4. WHEN fixtures are displayed THEN the home/away designation SHALL be clearly indicated in the UI
5. WHEN calculating total fixtures THEN the system SHALL generate n*(n-1) fixtures where n is the number of players

### Requirement 2

**User Story:** As a tournament organizer, I want the home and away fixtures for the same pair of players to be scheduled in different weeks, so that players don't face each other twice in the same week.

#### Acceptance Criteria

1. WHEN organizing fixtures into weeks THEN home and away fixtures between the same two players SHALL NOT be scheduled in the same week
2. WHEN a home fixture between Player A and Player B is assigned to week X THEN the away fixture between the same players SHALL be assigned to a different week
3. WHEN the scheduling algorithm runs THEN it SHALL prioritize separating home/away fixtures for the same player pairs across different weeks
4. IF scheduling constraints prevent separation THEN the system SHALL still ensure no player exceeds the maximum matches per week limit

### Requirement 3

**User Story:** As a tournament participant, I want to see clear indication of home and away fixtures in the interface, so that I understand the tournament structure and my role in each match.

#### Acceptance Criteria

1. WHEN viewing fixtures THEN each fixture card SHALL clearly indicate which player is "home" and which is "away"
2. WHEN displaying fixture information THEN the home player SHALL be visually distinguished (e.g., positioned first, different styling)
3. WHEN entering match results THEN the score input SHALL maintain the home/away order consistently
4. WHEN viewing completed results THEN the home/away designation SHALL remain visible in the results display

### Requirement 4

**User Story:** As a tournament organizer, I want the weekly scheduling algorithm to work efficiently with double the number of fixtures, so that the tournament remains manageable across reasonable number of weeks.

#### Acceptance Criteria

1. WHEN organizing double round-robin fixtures THEN the algorithm SHALL still respect the maximum 3 matches per player per week constraint
2. WHEN calculating tournament duration THEN the system SHALL efficiently distribute the increased number of fixtures
3. WHEN displaying tournament overview THEN the system SHALL show accurate total fixture count and estimated duration
4. WHEN generating fixtures THEN the algorithm SHALL complete within reasonable time even with larger player counts

### Requirement 5

**User Story:** As a user with existing tournament data, I want the system to handle the transition from single to double round-robin gracefully, so that I can upgrade without losing current progress.

#### Acceptance Criteria

1. WHEN regenerating fixtures on existing tournaments THEN the system SHALL warn about resetting current progress
2. WHEN confirming fixture regeneration THEN all existing results SHALL be cleared and player statistics reset
3. WHEN the new algorithm is applied THEN it SHALL work correctly regardless of previous fixture generation method
4. WHEN displaying the regeneration confirmation THEN it SHALL clearly indicate the change from single to double round-robin format