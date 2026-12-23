# Week 5: React Fundamentals & HTTP
**Dates:** 3 February – 9 February 2027
**Submit by:** Friday 7 February, 5:00 PM
**Prerequisite:** Week 4 PRs merged
**Labs this week:** 2

---

## Lab 1 — Dessert Shop App
**Topic:** React Fundamentals · JSX · Components · Props · useState · Events

### What you will learn
- JSX and component structure
- Props and PropTypes
- `useState` for local state
- Event handling in React
- Conditional rendering and list rendering

### Assignment
Build a mini dessert shop in React (Vite):

**Task 1 — DessertCard component:**
- Displays image, name, and price
- An "Add to Cart" button
- Fallback UI for missing data (no image, no price)

**Task 2 — DessertList component:**
- Maps a dessert data array into a responsive grid of `DessertCard` components
- At least 6 hardcoded desserts

**Task 3 — Cart state:**
- `useState` for cart items
- Add items; prevent duplicates; show item count in a header badge

**Task 4 — Cart component:**
- Lists each cart item with its price
- Running total at the bottom
- Remove individual item and "Clear Cart" buttons
- A checkout summary modal (can be a simple `<div>` overlay)

**Task 5 — App integration:**
- Compose `DessertList`, `DessertCard`, and `Cart` together in `App`
- Cart is visible alongside the product list

**Requirements:**
- At least 4 components
- All props typed with PropTypes
- `useState` only — no external state libraries
- Plain CSS or CSS modules — no Tailwind

**Stretch goal:** Add a quantity selector (+/–) on each cart item.

### How to submit
1. Branch: `week-05/lab-01/your-name`
2. Add project to: `week-05-react-fundamentals/lab-01/your-name/`
3. PR must include a screenshot of the shop with items in the cart

---

## Lab 2 — Data Fetching, Effects & Async States
**Topic:** useEffect · fetch · Loading/Error/Empty States · React Router v6

### What you will learn
- `useEffect` and the component lifecycle
- Fetching data from a public API
- Handling loading, error, and empty states
- React Router v6 for navigation between pages

### Assignment
Build a product explorer that fetches from `https://fakestoreapi.com/products`:

1. Display products as cards (image, title, price, category, rating)
2. Show a loading spinner while fetching
3. Show a clear error message with a Retry button if the fetch fails
4. Show "No products found" if the list is empty
5. Clicking a card navigates to `/products/:id` — a detail page showing all product fields

**Requirements:**
- Use `useEffect` for the fetch (no external data-fetching library)
- Handle all 3 states: loading / error / data
- Use React Router v6 for navigation
- Product images must display on both the card and the detail page

**Stretch goal:** Add a search bar that filters products by name in real time.

### How to submit
1. Branch: `week-05/lab-02/your-name`
2. Add project to: `week-05-react-fundamentals/lab-02/your-name/`
3. PR must include a screen recording (Loom or GIF) showing the loading state, a card click, and the detail page
