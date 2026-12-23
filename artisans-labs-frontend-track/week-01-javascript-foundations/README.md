# Week 1: JavaScript Foundations
**Dates:** 6 January – 12 January 2027
**Submit by:** Friday 10 January, 5:00 PM
**Labs this week:** 2

---

## Lab 1 — Character Counter: Functionality
**Topic:** JavaScript Essentials · DOM Manipulation · Event Handling

### What you will learn
- DOM manipulation and querying elements
- Event handling and listener attachment
- String methods (length, split, trim)
- Real-time UI updates as the user types

### Assignment
Build the JavaScript functionality for a character counter text input:

1. Attach an event listener to a textarea
2. Count and display: character count, word count, sentence count
3. Update counts in real time as the user types
4. Show a warning message when the character count exceeds 200
5. Display an estimated reading time (words ÷ 200 words/min)

**Requirements:**
- Vanilla JavaScript only — no libraries or frameworks
- Counts must update on every keystroke (use `input` event)
- Warning must appear/disappear dynamically without page reload
- Code must be clean and well-structured

**Stretch goal:** Add a "Copy text" button that copies the textarea content to the clipboard.

### How to submit
1. Fork this repo
2. Branch: `week-01/lab-01/your-name`
3. Add your files to: `week-01-javascript-foundations/lab-01/your-name/`
4. PR must include a screenshot showing the counter updating in real time

---

## Lab 2 — Character Counter: UI Development
**Topic:** UI Essentials · HTML & CSS · Semantic Markup

### What you will learn
- Semantic HTML structure
- CSS layout (Flexbox or Grid)
- Styling interactive components
- Connecting a UI to JavaScript functionality

### Assignment
Build the HTML and CSS for the character counter from Lab 1:

1. A clean, centered layout with a textarea and a character limit indicator
2. A stats bar showing character count, word count, and reading time
3. A warning banner that appears in red when the limit is exceeded
4. Responsive layout that works on mobile and desktop

**Requirements:**
- Semantic HTML (`<main>`, `<section>`, `<label>`, `<output>`)
- No CSS frameworks — plain CSS only
- Must be visually connected with your Lab 1 JavaScript
- Warning state must have distinct visual styling

**Stretch goal:** Add a progress bar that fills as the character limit approaches.

### How to submit
1. Branch: `week-01/lab-02/your-name`
2. Add your files to: `week-01-javascript-foundations/lab-02/your-name/`
3. PR must include a screenshot of both the default and warning states
