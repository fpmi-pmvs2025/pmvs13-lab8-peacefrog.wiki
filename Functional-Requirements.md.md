# Functional Requirements

## Main Functionality

### 1. Game Features
- Display random car logos one at a time
- Show four possible brand names for each logo
- Track and display current score
- End game when player makes a mistake
- Save high scores with player names
- Show high score leaderboard

### 2. User Interface
- Main menu with start game option
- Game screen with:
  - Car logo display
  - Four answer buttons
  - Current score
  - Progress indicator
- High scores screen
- Game over screen with:
  - Final score
  - Name input for high score
  - Option to play again

### 3. Data Management
- Load car data from local JSON file
- Store data in Room database
- Cache images for quick loading
- Save and retrieve high scores
- Work offline without internet

## Use Case Diagram (in development) 


## Usage Scenarios

### Scenario 1: Starting the Game
1. Launch application
2. System loads car data from JSON
3. System displays the first car logo
4. System shows four brand options
5. Player can start guessing

### Scenario 2: Game Process
1. Player sees a car logo
2. Player selects one of four brand names
3. System checks if answer is correct
4. If correct:
   - Score increases
   - Next logo is shown
5. If incorrect:
   - Game ends
   - Final score is shown

### Scenario 3: Game End
1. Player makes incorrect guess
2. System shows final score
3. Player enters name for high score
4. System saves the score
5. Player can:
   - View high scores
   - Start new game
   - Return to main menu 