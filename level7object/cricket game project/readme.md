# 🏏 Bat Ball Stump Game

A simple and interactive cricket-inspired game built using **HTML**, **CSS**, and **JavaScript**. Players compete against the computer by choosing **Bat**, **Ball**, or **Stump**. The game keeps track of wins, losses, and ties using **Local Storage**, so scores persist even after refreshing the page.

---

## 🚀 Features

* Choose between Bat, Ball, and Stump
* Random computer moves
* Instant game results
* Score tracking (Wins, Losses, Ties)
* Persistent score storage using Local Storage
* Reset score functionality
* Responsive and modern user interface

---

## 📂 Project Structure


```text
Bat-Ball-Stump-Game/
│
├── index.html
├── cricket3.css
├── images/
│   ├── bat.png
│   ├── ball.png
│   └── stump.png
└── README.md
```

---

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)
* Local Storage API

---

## 🎮 Game Rules

### User Wins

* Bat beats Ball
* Ball beats Stump
* Stump beats Bat

### Computer Wins

* Ball beats Bat
* Stump beats Ball
* Bat beats Stump

### Tie

* Both user and computer choose the same option.

---

## 📋 How to Play

1. Click on one of the three choices:

   * 🏏 Bat
   * ⚾ Ball
   * 🪵 Stump

2. The computer will randomly select its move.

3. The game result will be displayed:

   * User Won
   * Computer Won
   * Tie

4. The score board updates automatically.

5. Click the **Reset** button to clear all scores and start over.

---

## 💾 Score Storage

The game uses the browser's Local Storage to save scores.

Example stored data:

```javascript
{
  "win": 5,
  "lost": 3,
  "tie": 2
}
```

Scores remain available even after refreshing or reopening the browser.

---

## 🎨 User Interface

* Circular game buttons with hover effects
* Interactive animations
* Responsive layout
* Clean and modern design
* Visual feedback for user actions

---

### Author

**Adarsh Kumar**

Aspiring Software Developer | Open Source Contributor | Learning Web Development and JavaScript
