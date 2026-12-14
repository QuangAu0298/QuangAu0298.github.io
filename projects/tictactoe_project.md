---
layout: project
type: project
image: img/tic_tac_toe_stock.png
title: "Dynamic Tic Tac Toe on a Webpage"
date: 2026-11
published: true
labels:
  - Software Development
  - Game
  - ICS 314
summary: "A simple implementation of the tic-tac-toe game, with a changable board size and a somewhat smart bot opponent to play against or play for you"
---

![Tic-Tac-Toe Game](../img/tictactoe_game.jpg)

[Tic-Tac-Toe Project Repository](https://github.com/QuangAu0298/react-tic-tac-toe)

# Learning to React
This small project was a simple extra credit assignment for my Fall 2026 ICS 316 (Introduction to Software Engineering) class that unexpectedly captured my attention. I had expected to work on the assignment for a quick hour or two since it seemed like I only had to follow the instructions on the [React tutorial page](https://react.dev/learn/tutorial-tic-tac-toe). However, the extra credit tasks involved deeper research and intensive debugging that were so enthralling I decided to ignore all other assignments and plans I had for the rest of the day. 

# Project Overview
The project started as a very simple implementation of a React webpage that hosted a game of tic-tac-toe that could be played by two people or one person against a simple bot that chose random moves. The user interface was simplistic but did well in demonstrating the general coding structure developers would employ on bigger projects.

The project became much more interesting with the implementation of a much more sophisticated bot algorithm that identifies the best move for a given board configuration. It is able to play on any m x n grid, meaning instead of just 3x3 squares, a game could be played on 3 by 4, 6 by 10, or even a 99 by 99 grid.

# Experiencing Big-O Runtime
Among the seven different features and modifications posed in the extra credit assignment, the dynamic grid and smart bot opponent features were the most difficult and, by consequence, the most rewarding to complete. As much as I struggled, there was a potent sense of accomplishment once the tic-tac-toe board was done and working.

For the smart bot opponent in particular, implementing the minimax algorithm was the hardest part and taught me the most about coding and runtime analysis. In simple terms, the minimax algorithm explores every option available during a given player’s turn. For example, if there are seven slots where a player could play X or O, the algorithm plays through a game where the first slot is chosen, infers how the other player would respond, and repeats the process until a loss, victory, or tie is found. From all those games played and tested, the algorithm assigns a highly weighted value to moves that result in victories and chooses the best path if victory or a tie is possible.

In runtime analysis, this algorithm grows at an absurdly quick rate. For simple 3x3 games, the bot is able to choose a slot almost instantly, but the moment an extra row or column is added, I found myself waiting minutes for the bot to respond. I originally mistook this extreme delay for a bug in my algorithm, but in reality, it was working as designed. It was just an inherently inefficient process for large grids. Experiencing a runtime of this magnitude for the first time taught me how important runtime analysis really is to programming because without that knowledge, I would have undoubtedly spent hours searching for an error in my code where none was actually present. I did spend far longer than I would like to admit waiting for the bot to calculate its next move, only to realize I would probably be waiting until the next morning.

# Lessons learned
Aside from the blunder with the inefficient algorithm, this project gave me an opportunity to familiarize myself with TypeScript and the React framework, both of which would prove essential to my final project, (LittNebula)[https://github.com/littnebula/littnebulaapp]. 

---

## AI Usage
Gemini was used to fix any capitalization errors, misspellings, and improper grammar. All content was authored by Au Quang.