# JavaScript Course for Termux - README.md

```markdown
# 📚 Complete JavaScript Course for Termux

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-Required-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Termux](https://img.shields.io/badge/Termux-Compatible-000000?style=for-the-badge&logo=android&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

**A fully interactive, terminal-based JavaScript course designed for Termux on Android.**

*Learn JavaScript from zero to project-ready — no browser required.*

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Usage](#-usage)
- [Course Curriculum](#-course-curriculum)
- [Gamification System](#-gamification-system)
- [Project Structure](#-project-structure)
- [Screenshots](#-screenshots)
- [FAQ](#-faq)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

This is a **complete, self-contained JavaScript course** that runs entirely
inside the Termux terminal on Android. No internet connection is needed
after setup. No browser. No IDE. Just Termux and Node.js.

The course covers **16 lessons** from beginner fundamentals all the way
to building a fully functional **CLI Todo Application** as a final project.
Each lesson includes live code examples, explanations, quizzes, and
coding challenges — all executed in real-time using Node.js.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎓 **16 Lessons** | From variables to async/await and OOP |
| ▶️ **Live Code Execution** | Every example runs real Node.js code |
| 📝 **Quizzes** | Multiple-choice questions after each lesson |
| 💻 **Coding Challenges** | Write real code and get instant feedback |
| ⚡ **Playground Mode** | REPL and multi-line script runner |
| 🏆 **Challenge Mode** | Random missions to test your skills |
| 🔒 **Lesson Locking** | Complete lessons in order to unlock the next |
| 📊 **Progress Tracking** | Dashboard with rank, accuracy, and completion % |
| 💾 **Persistent Progress** | Your progress is saved between sessions |
| 🏅 **Rank System** | Earn ranks from Unranked to JS Legend |
| 🚀 **Final Project** | Build a real CLI Todo App (~300 lines of JS) |
| 🔄 **Reset Option** | Wipe progress and start fresh at any time |

---

## 🔧 Prerequisites

- **Android device** running Termux
- **Termux** (recommended: install from
  [F-Droid](https://f-droid.org/en/packages/com.termux/),
  NOT the Play Store version)
- **Node.js** (the script will install it automatically if missing)
- **Internet connection** (only for the initial Node.js installation)

> ⚠️ **Termux from Google Play Store is deprecated.**
> Use the F-Droid version for best compatibility.

---

## 📥 Installation

### Step 1 — Install Termux

Download and install Termux from F-Droid:
```
https://f-droid.org/en/packages/com.termux/
```

### Step 2 — Update Termux packages

```bash
pkg update && pkg upgrade -y
```

### Step 3 — Install Git (optional, for cloning)

```bash
pkg install git -y
```

### Step 4 — Get the script

**Option A: Clone with Git**
```bash
git clone https://github.com/suahco1/JsLesson.git
cd JsLesson
```

**Option B: Download directly**
```bash
curl -O https://raw.githubusercontent.com/suahco1/JsLesson/main/jJavascriptLesson.sh
```

**Option C: Create manually**
```bash
nano JavascriptLesson.sh
# Paste the script content, then save with Ctrl+X → Y → Enter
```

### Step 5 — Make executable and run

```bash
chmod +x JavascriptLesson.sh
./JavascriptLesson.sh
```

> The script will automatically detect and install Node.js if it is
> not already present on your system.

---

## 🚀 Usage

### Launch the course

```bash
./JavascriptLesson.sh
```

### Main Menu Options

```
0-15  →  Select a specific lesson
P     →  Playground (REPL or multi-line runner)
C     →  Challenge Mode (random coding missions)
R     →  Reset all progress
A     →  Run ALL lessons from start to finish
Q     →  Quit and show final summary
```

### Navigation inside lessons

```
ENTER       →  Continue to the next section
p or P      →  Open the Playground at any time
END (line)  →  Submit your code in a coding challenge
```

### Running the Final Project separately

After completing Lesson 15, the Todo App is saved to disk:

```bash
cd ~/JsLesson
node todo_app.js
```

---

## 📖 Course Curriculum

```
Lesson 0  │ Introduction & Course Overview
──────────┼──────────────────────────────────────────────────────────
Lesson 1  │ Variables & Data Types
          │  • var, let, const
          │  • Primitive types (String, Number, Boolean, null,
          │    undefined, BigInt, Symbol)
          │  • typeof operator
          │  • Type conversion (Number(), String(), Boolean())
          │  • Template literals
──────────┼──────────────────────────────────────────────────────────
Lesson 2  │ Operators
          │  • Arithmetic (+, -, *, /, %, **)
          │  • Comparison (==, ===, !=, !==, >, <, >=, <=)
          │  • Logical (&&, ||, !)
          │  • Assignment (=, +=, -=, *=, /=, %=, **=)
          │  • Nullish coalescing (??)
          │  • Optional chaining (?.)
          │  • Ternary operator
──────────┼──────────────────────────────────────────────────────────
Lesson 3  │ Strings & String Methods
          │  • String creation, length, character access
          │  • toUpperCase, toLowerCase
          │  • indexOf, includes, startsWith, endsWith
          │  • slice, substring, replace, replaceAll
          │  • trim, split, join, repeat, padStart, padEnd
          │  • Regular expressions (match, search, test)
──────────┼──────────────────────────────────────────────────────────
Lesson 4  │ Conditional Statements
          │  • if / else if / else
          │  • Nested conditions
          │  • switch statement with fall-through
          │  • Truthy and falsy values
──────────┼──────────────────────────────────────────────────────────
Lesson 5  │ Loops
          │  • for loop (basic, step, reverse, nested)
          │  • while loop
          │  • do-while loop
          │  • for...of (arrays, strings)
          │  • for...in (objects)
          │  • break, continue, labeled loops
──────────┼──────────────────────────────────────────────────────────
Lesson 6  │ Functions
          │  • Function declarations
          │  • Function expressions
          │  • Arrow functions (=>, single params, implicit return)
          │  • Default parameters
          │  • Rest parameters (...args)
          │  • Scope (global, local, block)
          │  • Closures
          │  • Higher-order functions & callbacks
          │  • IIFE
──────────┼──────────────────────────────────────────────────────────
Lesson 7  │ Arrays
          │  • Creation (literal, Array.from, Array.of)
          │  • Accessing elements (index, .at())
          │  • push, pop, shift, unshift
          │  • splice, slice, concat
          │  • indexOf, lastIndexOf, includes, find, findIndex
          │  • sort (string & numeric), reverse
          │  • flat, flatMap
──────────┼──────────────────────────────────────────────────────────
Lesson 8  │ Objects
          │  • Creating objects (literal notation)
          │  • Dot & bracket notation
          │  • Dynamic key access
          │  • Adding, deleting, checking properties
          │  • Methods & 'this'
          │  • Getters & Setters
          │  • Method chaining
          │  • Object.keys, values, entries, assign, freeze,
          │    fromEntries
          │  • Property shorthand & computed properties
          │  • Optional chaining with objects
──────────┼──────────────────────────────────────────────────────────
Lesson 9  │ Array Methods (Functional Programming)
          │  • forEach
          │  • map (transform)
          │  • filter (select)
          │  • reduce (accumulate)
          │  • every, some
          │  • Method chaining pipelines
          │  • flatMap
──────────┼──────────────────────────────────────────────────────────
Lesson 10 │ Destructuring & Spread Operator
          │  • Array destructuring (skip, defaults, rest, swap,
          │    nested)
          │  • Object destructuring (rename, defaults, nested, rest)
          │  • Function parameter destructuring
          │  • Spread with arrays (copy, combine, insert)
          │  • Spread with objects (copy, merge, override, remove)
          │  • Spread with Math functions
──────────┼──────────────────────────────────────────────────────────
Lesson 11 │ Classes & OOP
          │  • Class declaration & constructor
          │  • Instance methods & toString
          │  • Inheritance with extends
          │  • super() and super.method()
          │  • instanceof
          │  • Static properties & methods
          │  • Private fields & methods (#)
          │  • Getters & Setters in classes
──────────┼──────────────────────────────────────────────────────────
Lesson 12 │ Promises & Async/Await
          │  • Callbacks and callback hell
          │  • Promise creation (resolve, reject)
          │  • .then(), .catch(), .finally()
          │  • Promise chaining
          │  • Promise.all(), Promise.race()
          │  • async / await syntax
          │  • Parallel execution
          │  • try/catch with async
          │  • Retry pattern
          │  • Async generators (async function*)
──────────┼──────────────────────────────────────────────────────────
Lesson 13 │ Error Handling
          │  • try / catch / finally
          │  • Throwing custom errors
          │  • Built-in error types (TypeError, RangeError,
          │    SyntaxError)
          │  • Custom error classes (extends Error)
          │  • instanceof error checking
──────────┼──────────────────────────────────────────────────────────
Lesson 14 │ Modules & File I/O (Node.js)
          │  • CommonJS modules (require, module.exports)
          │  • Built-in modules: path, os
          │  • fs module: readFileSync, writeFileSync, appendFileSync
          │  • File stats (stat, existsSync, readdirSync)
          │  • Async fs (fs.promises)
          │  • JSON serialization (JSON.stringify, JSON.parse)
──────────┼──────────────────────────────────────────────────────────
Lesson 15 │ Final Project — CLI Todo Application
          │  • ~300-line production-style Node.js application
          │  • Classes: Todo, TodoList, TodoApp
          │  • Private fields, getters/setters, static methods
          │  • File persistence (JSON-based storage)
          │  • readline interface (interactive CLI)
          │  • CRUD operations (Add, List, Toggle, Remove)
          │  • Search and sort
          │  • Statistics with progress bar
          │  • Priority system (high / medium / low)
          │  • Color-coded terminal output
```

---

## 🏅 Gamification System

### Rank Progression

| Challenges Won | Rank |
|---|---|
| 0 | 🥚 Unranked |
| 1 - 4 | 🌟 Novice |
| 5 - 9 | 🎓 Adept |
| 10 - 19 | 💻 Senior Dev |
| 20 - 29 | 🥋 Grandmaster |
| 30 - 49 | 🏗️ Architect |
| 50+ | 👑 JS Legend |

### Progress Tracking

The dashboard shows:

- **Current rank** with icon
- **Course completion bar** — visual progress across all 16 modules
- **Accuracy percentage** — correct answers out of total exercises
- **Exercise counts** — correct / total

Progress is automatically saved to `~/.js_lesson_progress` after every
action and loaded on the next launch.

### Lesson Locking

Lessons unlock sequentially:

```
Lesson 0 (always available)
    ↓ complete
Lesson 1 unlocks
    ↓ complete
Lesson 2 unlocks
    ↓ ...and so on
```

This encourages learning the fundamentals before advancing.

---

## 📂 Project Structure

```
js-course-termux/
│
├── js_lesson.sh              ← Main course script (run this)
├── README.md                 ← This file
│
├── ~/js_lessons/             ← Created automatically on first run
│   ├── temp_lesson.js        ← Temporary file for running examples
│   ├── math_utils.js         ← Module created in Lesson 14
│   ├── test_module.js        ← Module test file from Lesson 14
│   ├── file_demo.js          ← File I/O demo from Lesson 14
│   ├── todo_app.js           ← Final project (created in Lesson 15)
│   └── todos.json            ← Todo data file (created by the app)
│
└── ~/.js_lesson_progress     ← Persistent progress file
```

### Progress File Format

```
TOTAL|42
CORRECT|38
WON|12
LESSON|0
LESSON|1
LESSON|2
...
```

---

## 🖥️ Screenshots

### Main Menu
```
╔════════════════════════════════════════════════════════╗
║     📚 COMPLETE JAVASCRIPT COURSE FOR TERMUX 📚      ║
╠════════════════════════════════════════════════════════╣
║                                                      ║
║   0)  📖 Introduction                                ║
║   1)  📖 Variables & Data Types                      ║
║   2)  🔒 Operators                                   ║
║  ...                                                 ║
╚════════════════════════════════════════════════════════╝

╔═══ USER DASHBOARD ═════════════════════════════════╗
║  Rank: 🌟 Novice
║  Course: [████░░░░░░░░░░░░░░░░] 20% (3/16 modules)
║  Accuracy: 85% (17/20 exercises)
╚════════════════════════════════════════════════════╝
```

### Code Example Display
```
┌─── CODE ──────────────────────────────────────────┐
│  const name = "Termux";
│  console.log(`Hello, ${name}!`);
└───────────────────────────────────────────────────┘

┌─── OUTPUT ─────────────────────────────────────────┐
│  Hello, Termux!
└───────────────────────────────────────────────────┘
```

### Coding Challenge
```
╔═══ CODING CHALLENGE ═══════════════════════════════╗
║  Write an arrow function 'square' that returns x*x
║  Expected output: 49
║  Hint: const square = x => x * x; console.log(square(7));
╚════════════════════════════════════════════════════╝

Write your JavaScript code (type END on a new line when done):
> const square = x => x * x;
> console.log(square(7));
> END

Your output: 49
✅ PERFECT! Your code works correctly!
```

---

## ❓ FAQ

**Q: Do I need an internet connection to use this course?**

A: Only for the initial installation of Node.js (`pkg install nodejs`).
After that, the entire course runs offline.

---

**Q: My progress was lost. What happened?**

A: Progress is stored in `~/.js_lesson_progress`. If Termux was
uninstalled or the home directory was wiped, this file is gone.
This is normal Android behavior — Termux storage is tied to the app.

---

**Q: Can I skip lessons?**

A: Lessons are locked by default to encourage sequential learning.
However, you can use option **A** from the main menu to run all lessons
in order, which will unlock everything.

---

**Q: The code examples show errors. What do I do?**

A: Make sure Node.js is properly installed:
```bash
node -v
# Should print something like: v20.x.x
```
If not, run:
```bash
pkg install nodejs -y
```

---

**Q: Can I use this on Linux or macOS instead of Termux?**

A: Yes! The script is standard Bash and only requires Bash and Node.js.
Replace the Termux-specific shebang path with `/bin/bash` if needed:
```bash
#!/bin/bash
```

---

**Q: How do I reset my progress?**

A: Select **R** from the main menu, then confirm with **y**.
Or manually delete the file:
```bash
rm ~/.js_lesson_progress
```

---

**Q: Where is the Todo App saved after Lesson 15?**

A: It is saved to:
```
~/js_lessons/todo_app.js
```
Run it anytime with:
```bash
node ~/js_lessons/todo_app.js
```

---

**Q: Can I contribute new lessons?**

A: Yes! See the [Contributing](#-contributing) section below.

---

## 🤝 Contributing

Contributions are welcome! Here is how to add a new lesson or fix a bug:

### Adding a New Lesson

1. Fork this repository
2. Add a new function following the existing pattern:

```bash
lesson_16_your_topic() {
    clear_screen
    print_header "📖 LESSON 16: YOUR TOPIC"

    print_subheader "16.1 Section Title"
    run_and_show 'console.log("Your JS code here");'

    press_enter
    clear_screen

    # Add quiz
    quiz "Question?" "correct_option_number" "opt1" "opt2" "opt3" "opt4"

    # Add coding challenge
    coding_challenge "Description" "expected output" "hint"

    show_progress
    press_enter
}
```

3. Register it in `main_menu()` and `handle_lesson()`
4. Update `total=16` in `show_progress()` to reflect the new count
5. Submit a Pull Request

### Reporting Issues

Please open an issue with:
- Your Termux version (`termux-info`)
- Node.js version (`node -v`)
- The lesson number where the problem occurs
- The error message you see

---

## 📜 License

```
MIT License

Copyright (c) Emmanuel Suah 2026

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be included
in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE
SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

---

<div align="center">

Made with ❤️ for the Termux community

**Happy Coding! 🚀**

</div>
```
