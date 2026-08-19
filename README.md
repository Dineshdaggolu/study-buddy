# 📚 Study Buddy

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Play%20Now-success?style=for-the-badge)](https://dineshdaggolu.github.io/study-buddy/)

Study Buddy is a lightning-fast, zero-dependency flashcard and quiz application built entirely in a single file. It runs directly in the browser and uses `localStorage` to save your decks, cards, and quiz statistics locally.

## ✨ Features

- **No Setup Required**: Simply open `index.html` in any browser. No servers, no build steps, no databases.
- **Deck Management**: Create, switch, and delete multiple study decks.
- **Bulk Import**: Quickly paste a list of questions and answers to generate dozens of cards instantly. 
- **Quiz Mode**: Test your knowledge! Cards are shuffled, and the app tracks your progress, grades your answers, and saves your high scores.
- **Dark/Light Mode**: Beautiful, responsive themes that automatically respect your system preferences.
- **Offline First**: Because it uses `localStorage`, it works perfectly without an internet connection.

## 🛠️ Technical Design Decisions

**Why no backend?**  
In a time-boxed build sprint, adding a backend server and database introduces significant risk (hosting, downtime, complex state management). I made the deliberate engineering decision to heavily scope down the architecture to use the browser's native `localStorage`. 

This trade-off (sacrificing cross-device sync) allowed me to build a highly polished, unbreakable frontend. I used the time saved on infrastructure to add user-centric features like error-handling on bulk imports, friendly empty states, and a dark/light mode toggle. *A small thing that works perfectly beats an ambitious thing that breaks.*

## 📸 Screenshots

### Flashcard View
![Flashcard view](screenshot-cards.png)

### Bulk Import
![Bulk import](screenshot-import.png)

### Active Quiz
![Active Quiz](screenshot-quiz-active.png)

### Quiz Results
![Quiz Results](screenshot-quiz-complete.png)

### Creating a New Deck
![New Deck](screenshot-new-deck.png)

## 🚀 How to Run

You can run this app locally by following these steps:
1. Clone or download this repository.
2. Double-click `index.html` to open it in your web browser.

**OR**, you can skip the download and just try the live version directly in your browser here:  
👉 **[https://dineshdaggolu.github.io/study-buddy/](https://dineshdaggolu.github.io/study-buddy/)**
