# Automata Theory Simulator

## Overview

The **Automata Theory Simulator** is an interactive web-based project designed to visualize the working of **Pushdown Automata (PDA)**. The simulator helps students understand how PDAs process strings using stack operations and state transitions.

The project provides real-time stack visualization, transition logs, and acceptance/rejection results for different context-free language examples.

---

## About Automata Theory

Automata Theory is a branch of Computer Science that studies abstract computational machines and the problems they can solve. It forms the theoretical foundation of compiler design, programming languages, formal verification, and language processing systems.

### Pushdown Automata (PDA)

A Pushdown Automaton (PDA) is a computational model that extends finite automata by adding a **stack**. The stack allows PDAs to recognize **Context-Free Languages (CFLs)** that cannot be recognized by regular finite automata.

Examples include:

* Balanced Parentheses
* Palindromes
* aⁿbⁿ Language

---

## Features

✅ Modern Blue User Interface

✅ Interactive Stack Visualization

✅ Transition Log Table

✅ Acceptance/Rejection Detection

✅ Multiple PDA Simulations

✅ Responsive Design

✅ Educational and Easy to Understand

---

## Supported Languages

### 1. Balanced Parentheses PDA

Accepts strings with properly balanced parentheses.

Examples:

Accepted:

* ()
* (())
* (()())

Rejected:

* (()
* ())
* ((()

---

### 2. aⁿbⁿ PDA

Accepts strings where the number of **a's** equals the number of **b's**.

Examples:

Accepted:

* ab
* aabb
* aaabbb

Rejected:

* aab
* abb
* aaabb

---

### 3. Palindrome PDA

Accepts strings in the format:

abc$cba

Examples:

Accepted:

* abc$cba
* aa$aa
* abba$abba

Rejected:

* abc$abc
* ab$ba

---

## Technologies Used

* HTML5
* CSS3
* JavaScript (ES6)

No external libraries or frameworks are required.

---

## Project Structure

```text
Automata-Theory-Simulator/
│
├── index.html
├── README.md
│
└── Assets (optional)
```

---

## How to Run

### Method 1: Open Directly

1. Download or clone the repository.
2. Open `index.html` in any modern browser.
3. Start testing PDA inputs.

### Method 2: Using VS Code

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

---

## User Interface

The simulator includes:

* Title Panel
* Automata Theory Information Section
* Input Section
* Stack Visualization Panel
* Transition Log Panel
* Acceptance/Rejection Result Display
* Student Information Panel

---

## Educational Objectives

This project helps students:

* Understand Context-Free Languages
* Learn PDA stack operations
* Visualize push and pop actions
* Analyze transition sequences
* Strengthen Automata Theory concepts

---

## Future Improvements

* NFA Simulator
* DFA Simulator
* Turing Machine Simulator
* State Diagram Visualization
* Custom PDA Builder
* Export Simulation Results

---

## Author

**Bisma Fatima**

**Roll Number:** f24605036

---

## License

This project is developed for educational and academic purposes.
Use, modify, and distribute freely with proper attribution.
