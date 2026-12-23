# Week 1: JavaScript Foundations
**Dates:** 6 January – 12 January 2027
**Submit by:** Friday 10 January, 5:00 PM

## What you will learn
- ES6+ syntax: arrow functions, destructuring, spread/rest
- Array methods: map, filter, reduce, find
- Async/await and Promises
- fetch() and working with JSON APIs

## Assignment: Data Transformer
Build a JavaScript script (Node.js or browser console) that:

1. Fetches products from `https://fakestoreapi.com/products`
2. Filters products where `rating.rate` is greater than 4.0
3. Sorts them by `price` ascending
4. Returns a formatted array with only: `{ id, title, price, category }`
5. Logs the result to the console

**Requirements:**
- Use async/await (no .then chains)
- Use at least one each of: map, filter, sort
- Handle the error case (what if fetch fails?)
- No libraries — vanilla JavaScript only

**Stretch goal:** Add a function that groups products by their `category`.

## How to submit
1. Fork this repo
2. Create a branch: `week-01/your-name`
3. Add your solution file: `week-01-javascript-foundations/solution.js`
4. Open a Pull Request with a screenshot of your console output
