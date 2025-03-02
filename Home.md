# **GuessTheNumber-Enhanced Wiki**

Welcome to the official wiki for the **GuessTheNumber-Enhanced in C++**! This wiki will provide in-depth explanations of how the game works, how to customize it, and any advanced features you can explore.

---

### **Table of Contents**

1. [[Game Overview](https://chatgpt.com/c/67c3d3cc-c294-8013-8302-dfd393f47edb#game-overview)](#game-overview)
2. [[Features](https://chatgpt.com/c/67c3d3cc-c294-8013-8302-dfd393f47edb#features)](#features)
3. [[How to Play](https://chatgpt.com/c/67c3d3cc-c294-8013-8302-dfd393f47edb#how-to-play)](#how-to-play)
4. [[Game Customization](https://chatgpt.com/c/67c3d3cc-c294-8013-8302-dfd393f47edb#game-customization)](#game-customization)
5. [[Frequently Asked Questions (FAQ)](https://chatgpt.com/c/67c3d3cc-c294-8013-8302-dfd393f47edb#frequently-asked-questions)](#frequently-asked-questions)
6. [[Troubleshooting](https://chatgpt.com/c/67c3d3cc-c294-8013-8302-dfd393f47edb#troubleshooting)](#troubleshooting)
7. [[Contributing](https://chatgpt.com/c/67c3d3cc-c294-8013-8302-dfd393f47edb#contributing)](#contributing)

---

### **Game Overview**

The **GuessTheNumber-Enhanced** is a simple yet interactive C++ game where the user tries to guess a randomly selected number within a given number of attempts. The game features multiple difficulty levels, a leaderboard, best score tracking, and the ability to save and load progress. 

It also provides hints based on how close the guess is to the correct number, and measures how quickly you can guess the number with a timer.

---

### **Features**

- **Multiple Difficulty Levels**: Players can choose from Easy, Medium, or Hard difficulty, which impacts the range of numbers.
- **Leaderboard**: Tracks and displays the top 5 best scores, encouraging players to compete and improve.
- **Best Score Tracking**: Remembers your best score and saves it for later comparison.
- **Progress Saving**: Allows players to save their game progress and pick up where they left off.
- **Hints**: Provides helpful hints on how close your guess is to the correct number.
- **Timer**: Measures how much time you take to guess the correct number.
- **Input Validation**: Ensures valid number inputs are received, with proper handling for invalid entries.

---

### **How to Play**

1. **Start the Game**:
    - When the game starts, you will be prompted to choose a difficulty level. 
    - The available options are Easy, Medium, and Hard. The range of numbers will change based on the difficulty:
      - Easy: 1–50
      - Medium: 1–100
      - Hard: 1–200

2. **Guess the Number**:
    - You will be asked to input a guess. The game will give you feedback on whether your guess is too high, too low, or correct.
    - You will have a limited number of attempts (based on the difficulty) to guess the correct number.

3. **Hints**:
    - The game will provide hints based on your proximity to the target number. 
    - For example: “You’re getting close!” or “You’re still far away!”

4. **Timer**:
    - The game will also measure how much time you take to guess the correct number. This is useful for trying to improve your speed.

5. **End of Game**:
    - The game ends either when you guess the number correctly or exceed the maximum allowed attempts.

6. **Leaderboard and Score Tracking**:
    - After each game, your performance will be recorded and added to the leaderboard, so you can track your progress.

---

### **Game Customization**

You can customize the following features in the game:

- **Difficulty Levels**: 
    - The game allows you to set a range of numbers (1–50 for Easy, 1–100 for Medium, and 1–200 for Hard).
  
- **Attempts Limit**:
    - The game has a default of 10 attempts, but you can adjust the number of attempts based on your preference.

- **Timer Settings**:
    - The game tracks how long it takes for you to guess the correct number, but this feature can be adjusted or removed for different game styles.

- **Saving Progress**:
    - The game saves your progress so you can continue later without losing any data.

---

### **Frequently Asked Questions (FAQ)**

#### **Q1: How do I reset my best score?**
- You can reset your best score by selecting option 3 in the main menu, which will reset your best score to zero.

#### **Q2: How do I view the leaderboard?**
- You can view the top 5 best scores by selecting option 2 in the main menu.

#### **Q3: The game keeps asking for a number after I enter a string. What should I do?**
- The game is designed to handle invalid inputs. If you enter a string instead of a number, the program will prompt you again until a valid number is entered.

#### **Q4: How do I save my progress?**
- The game automatically saves your progress every time you guess correctly or exceed the maximum attempts. If you exit the game and return later, you can resume from where you left off.

---

### **Troubleshooting**

#### **1. My game doesn't save progress.**
- Ensure that the `game_progress.txt` file is present and has proper write permissions. This file stores the progress of your current game.

#### **2. The leaderboard isn't updating.**
- Check if the `leaderboard.txt` file is accessible and not read-only. This file stores the top 5 scores.

#### **3. My attempts aren't resetting when I start a new game.**
- This could happen if you're loading progress. When you start a new game, ensure that you're not inadvertently loading old data. You can reset the game progress by deleting the `game_progress.txt` file.

---

### **Contributing**

We welcome contributions from everyone! If you want to enhance the game or fix any bugs, feel free to fork the repository and submit a pull request. Here are a few ways you can contribute:

- **Bug Fixes**: Identify and fix any issues in the game.
- **New Features**: Add new features like additional difficulty levels, scoring systems, or UI improvements.
- **Code Optimization**: Help improve the code’s performance and readability.

To contribute, please fork the repository and create a pull request with your changes.

---

### **License**

This project is open-source and available under the MIT License.
