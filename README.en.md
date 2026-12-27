# Watermelon Slicing Game

<a href="README.md"><img src="docs/lang-tr-off.svg" alt="Türkçe" height="28"></a> <a href="README.en.md"><img src="docs/lang-en-on.svg" alt="English" height="28"></a>

A desktop game where you click falling watermelons to slice them within 30 seconds. Written in
C++ and Qt.

<img src="KarpuzApp.gif" width="600" alt="Recording of the game, falling watermelons are sliced with clicks">

The interface is in Turkish.

[Demo video](https://www.youtube.com/watch?v=IJ7QwbOhyuI) · [Medium article, in Turkish](https://medium.com/@nazli_unay/qt-ve-c-ile-karpuz-kesme-oyunu-geli%C5%9Ftirdim-4907308bf75a)

## How do you play?

- A watermelon appears every half second and falls.
- Clicking one slices it and scores a point. One that leaves the screen counts as missed.
- The score is saved when time runs out, and the highest score is shown in the next game.

## How does it work?

Four `QTimer`s run the game: creating watermelons, moving them, the countdown and the end of the
game. An event filter catches the clicks. Starting positions are read from `konumlar.txt`, and
invalid lines are skipped. Scores are written to `skorlar.txt`.

## Running it

You need a C++17 compiler and [Qt](https://www.qt.io/download) 5. Open `KarpuzKesmeOyunu.pro` in
Qt Creator and run it. Images and positions are embedded in the program, so there is nothing to
copy.

## Built with

C++17, Qt Widgets

Developed for a visual programming course.

[LinkedIn](https://www.linkedin.com/in/serife-nazli-unay/) · [Medium](https://medium.com/@nazli_unay)
