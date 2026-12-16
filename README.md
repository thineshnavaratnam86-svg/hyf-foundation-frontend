# hyf-foundation-frontend

# HYF Foundation Frontend

A collection of frontend practice mini-apps built with **HTML**, **CSS**, and **JavaScript** as part of my web development training at HackYourFuture[span_0](start_span)[span_0](end_span).

## Projects Included.

### 1. House Oracle (`house.html`, `house.css`, `house.js`, `oracle-2.svg`)

- Validates user name input and displays a friendly prompt if left empty.
- Randomly assigns one of four houses (`Gryffindor`, `Hufflepuff`, `Ravenclaw`, `Slytherin`).
- Tracks `lastHouse` in state so the **Try Again** button can pick a different house on retry.

### 2. hyfBay (`hyfBay.html`, `hyfBay.css`, `hyfBay.js`, `hyfBayHelpers.js`)

- Generates dynamic product listings (name, price in DKK, and rating) via `getAvailableProducts()`.
- Filters products live by search keyword and maximum price (`DKK`).
- Sorts filtered results by featured order, price (low-to-high or high-to-low), or rating (high-to-low).
- Renders product cards dynamically and shows a clear message when no items match.

---

## How You Handle These Projects

- **Keep files modular:** You split structure (`.html`), styling (`.css`), logic (`.js`), and helper/mock data (`hyfBayHelpers.js`) into separate files instead of mixing everything together.
- **Handle edge cases and UI states:** In _House Oracle_, you trim whitespace, block empty submissions, and toggle the **Try Again** button (`hidden`); in _hyfBay_, you handle empty search results cleanly and copy the filtered array (`[...filteredProducts]`) before sorting so you don't mutate the filtered list unexpectedly.
- **Build step by step:** You start with clear, readable core logic and DOM updates before adding extra polish.

---

## Why You Are Doing These Projects

- **Strengthen core frontend fundamentals:** Practice DOM selection, event listeners (`click`, `input`, `change`), array methods (`.filter()`, `.sort()`, `.forEach()`), and CSS layout (`flexbox`, custom properties).
- **Build trainee experience step by step:** As a trainee at HackYourFuture, each small app reinforces practical problem-solving habits you can carry into larger projects and technical interviews.
- **Create a clear portfolio record:** Grouping these exercises in one well-documented repository makes it easy to show your progress and thought process.

Would you like to expand this into a full `README.md` with sections for features, future improvements, and learning takeaways?

## Project Structure

```text
hyf-foundation-frontend/
├── house.css
├── house.html
├── house.js
├── hyfBay.css
├── hyfBay.html
├── hyfBay.js
├── hyfBayHelpers.js
├── oracle-2.svg
└── README.md

```
