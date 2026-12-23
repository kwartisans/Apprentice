# Week 3: React Intermediate
**Dates:** 20 January – 26 January 2027
**Submit by:** Friday 24 January, 5:00 PM

## What you will learn
- useEffect and the component lifecycle
- Fetching data from an API
- Loading, error and empty states
- React Router (basic navigation)

## Assignment: Product Explorer
Build a React app that:

1. Fetches products from `https://fakestoreapi.com/products`
2. Displays them as cards (title, price, category, rating)
3. Shows a loading spinner while fetching
4. Shows an error message if fetch fails
5. Shows "No products found" if the list is empty
6. Clicking a card navigates to a detail page `/products/:id` showing all fields including the product image

**Requirements:**
- Use useEffect for the fetch
- Handle all 3 states: loading / error / data
- Use React Router v6 for navigation
- Display the product image on both the card and the detail page

**Stretch goal:** Add a search bar that filters products by name in real time

## How to submit
1. Branch: `week-03/your-name`
2. Add project to: `week-03-react-intermediate/your-name/`
3. PR must include a screen recording (Loom or GIF) showing navigation
