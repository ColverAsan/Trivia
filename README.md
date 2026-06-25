# Trivia Quest

A responsive browser-based trivia game built with **HTML, CSS, and JavaScript**. Players can choose from multiple categories and answer 10 questions per category while tracking their score in real time.

## Features

* Three trivia categories:

  * Science
  * History
  * Entertainment
* 10 questions per category
* Real-time score tracking
* Instant answer feedback
* Progress indicator
* Responsive design for desktop and mobile devices
* Category completion summary screen
* Modern glassmorphism-inspired user interface

## Technologies Used

* HTML5
* CSS3
* Vanilla JavaScript (No external libraries)

## How to Run

1. Download the project files.
2. Save the code as `index.html`.
3. Open `index.html` in any modern web browser.

No installation or dependencies are required.

## Game Rules

1. Select a category.
2. Answer each question by clicking one of the available choices.
3. Each correct answer earns **1 point**.
4. After answering, click **Next Question** to continue.
5. After completing all 10 questions, a summary screen displays your final score.
6. Choose another category to play again.

## Project Structure

```text
index.html
├── HTML Structure
├── CSS Styling
└── JavaScript Game Logic
```

## Main Components

### User Interface

* Hero section with game title and instructions
* Score tracker
* Category selector
* Question display area
* Answer buttons
* Feedback messages
* Completion summary screen

### Game State

The application tracks:

```javascript
const state = {
  categoryKey: null,
  questionIndex: 0,
  score: 0,
  locked: false
};
```

### Categories Included

#### Science

Questions covering:

* Planets
* Human anatomy
* Physics
* Chemistry
* Biology

#### History

Questions covering:

* United States history
* Ancient civilizations
* World events
* Historical figures

#### Entertainment

Questions covering:

* Movies
* Television
* Books
* Music
* Pop culture

## Key Functions

### renderCategoryButtons()

Creates category selection buttons dynamically.

### startCategory(categoryKey)

Initializes a new quiz session for the selected category.

### renderQuestion()

Displays the current question and answer choices.

### handleAnswer()

Validates answers, updates score, and displays feedback.

### nextQuestion()

Moves the player to the next question.

### finishCategory()

Displays the final score and completion summary.

### resetToCategorySelect()

Returns the user to the category selection screen.

## Responsive Design

The application automatically adapts to:

* Desktop screens
* Tablets
* Mobile devices

Responsive behavior is implemented using CSS media queries.

## Future Enhancements

Potential improvements include:

* Timer-based questions
* Difficulty levels
* Randomized question order
* High-score leaderboard
* Local storage for score persistence
* Additional trivia categories
* Sound effects and animations
* Multiplayer mode

## License

This project is open-source and available for personal and educational use.

## Author

Created as a JavaScript trivia game demonstration project.
