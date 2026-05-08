# Calculator App

A simple calculator application built using HTML, CSS, and JavaScript.


## Features

- Basic arithmetic operations
- Interactive UI
- Responsive design
- Clear button

## Built With

- HTML
- CSS
- JavaScript


## Concepts Used

- DOM Manipulation
- Event Listeners
- Loops
- Input Handling
- eval()


## Learning Outcome

- Learned calculator logic
- Practiced JavaScript events
- Improved DOM manipulation skills

## Logic Explained

- Select All Buttons: 
document.querySelectorAll("button")

Gets all calculator buttons.

- Loop Through Buttons: 
buttons.forEach()

Runs code for every button.

- Add Click Event: 
button.addEventListener("click")

When user clicks button → run function.

- Get Button Value: 
button.textContent

Example:

7
+
=
- Perform Calculation : eval(display.value)

- Example:

5+5

- Output: 10

## Important Note

eval() is okay for beginner projects but:

In real applications:

it can be unsafe
developers usually build custom logic instead

- Solution: 

use eval() for simplicity/ for practice, but in production applications custom parsing logic is preferred for security and better control.


## Important Theory
1) What is querySelectorAll()?

querySelectorAll() selects multiple HTML elements matching a CSS selector and returns a NodeList.

Example: document.querySelectorAll("button")

2) What does eval() do?

eval() executes a string as JavaScript code.

Example: eval("5+5")

Output: 10