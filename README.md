# Terminal-Based Quiz Application in PHP

A simple command-line quiz app written in PHP. It asks 10 general knowledge questions, accepts user input from the terminal, and prints the final score with feedback.

## Features

- Runs directly in the terminal
- Includes 10 pre-defined quiz questions
- Evaluates answers and calculates score
- Shows a result message based on performance

## Requirements

- PHP 7.0 or later
- Terminal access (Linux, macOS, or Windows with PHP in PATH)

## How to Run

1. Open a terminal.
2. Go to the project directory:

   ```bash
   cd /home/nullx-b/Terminal-Based-Quiz-Application-in-PHP
   ```

3. Run the script:

   ```bash
   php quiz_app.php
   ```

4. Enter your answer for each question when prompted.

## Project Structure

- `quiz_app.php` - Main PHP script containing questions, input handling, score evaluation, and output.

## Notes

- Answer checking is case-sensitive and must match the expected answer exactly.
- The app currently uses hardcoded questions and answers inside `quiz_app.php`.

## Example Output

```text
1.What is 5+2?
Your Answer: 7
...

You scored 8 out of 10
Very Good effort!
```
