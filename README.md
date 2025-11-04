How the Game Works

The board is displayed before every turn

Player X always goes first

Each player enters:

Row number (0–2)

Column number (0–2)

If a player tries to play in a spot that is already taken or out of bounds, they must try again

The game checks for:

  Horizontal wins

  Vertical wins

  Diagonal wins

  A tie when the board is full

How to Run in VS Code

  Open the file: TicTacToe.java

  Make sure Java extensions are installed

  Click Run Java at the top OR use:

  javac TicTacToe.java
  java TicTacToe


The game will start directly in the terminal.

Java Concepts Used

This project demonstrates:

  2D arrays for the board

  Loops for game repetition

  Conditional statements for moves and results

  Method organization for clean structure

  User input with Scanner
  
  Player switching logic (X ↔ O)

Features
Feature	Description
Turn-based play	Alternates between X and O
Input validation	Prevents invalid board selections
Win detection	Checks rows, columns, and diagonals
Tie detection	Ends game when board is full
Console UI	Prints board after each move

File Structure
TicTacToe.java


This single file contains the full implementation.

Author: Shahd Abulaila

Developed in Visual Studio Code
Language: Java
