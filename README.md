# Quizzy

A desktop True/False trivia game built with Python and Tkinter. Quizzy fetches
live questions from the [Open Trivia Database](https://opentdb.com/) and gives
instant visual feedback after every answer.

Started as a project in the "100 Days of Python" course (day 34) and extended
afterwards.

<!-- Screenshot: add docs/screenshot.png, then replace this line with
![Quizzy screenshot](docs/screenshot.png) -->

## Features

- Fetches 10 True/False questions from the Open Trivia Database API on startup
- Question canvas turns green for a correct answer and red for a wrong one
- Live score display
- Moves on to the next question automatically after one second
- Final screen with your total score
- Decodes HTML entities from the API (for example `&quot;`) so text displays correctly

## Requirements

- Python 3
- Tkinter (included with most Python installations)
- Internet access (the questions are loaded from the API when the app starts)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/axeOfAbrahamLincoln/quizzy.git
   cd quizzy
   ```
2. Create and activate a virtual environment (optional, but recommended):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

```bash
python main.py
```

Read the statement in the window and click the **True** or **False** button.
After the last question, your final score is shown.

## Project structure

```text
.
├── main.py              # Entry point: builds the questions and starts the app
├── data.py              # Requests questions from the Open Trivia Database API
├── question_model.py    # Question class (text and correct answer)
├── quiz_brain.py        # Quiz state: current question, score, answer checking
├── ui.py                # Tkinter window, buttons and visual feedback
├── requirements.txt     # Python dependencies
└── images/
    ├── true.png         # Icon for the True button
    └── false.png        # Icon for the False button
```

## How it works

1. `data.py` sends a request to `https://opentdb.com/api.php` with the
   parameters in `API_PARAMS` (10 questions, type `boolean`) and exposes the
   parsed results as `question_data`.
2. `main.py` turns each result into a `Question` object and passes the list to
   `QuizBrain`.
3. `QuizBrain` keeps track of the current question and the score:
   - `still_has_questions()` checks whether questions remain
   - `next_question()` returns the next `Question`
   - `check_answer(u_answer, correct_answer)` compares the answers and updates the score
4. `QuizUserInterface` in `ui.py` builds the window and reacts to the buttons.
   It colors the canvas, updates the score, and shows the next question or the
   final result.

## Roadmap

Planned improvements for the next version, mainly around code quality:

- Clearer and more consistent naming across the modules
- Less duplicated code between the True and False button handlers
- Move the API request into a function and decode HTML entities when the
  questions are created, instead of inside the UI
- Type hints
- Smoother end-of-quiz behavior
- Ideas: a restart button, categories and difficulty selection, unit tests for
  `QuizBrain`

## Credits

- Question data from the [Open Trivia Database](https://opentdb.com/),
  licensed under CC BY-SA 4.0
- Button icons: <!-- add the source here, or replace the icons with your own -->