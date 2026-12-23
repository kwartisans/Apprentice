# Week 3: React Intermediate
**Dates:** 20 January – 26 January 2027
**Submit by:** Friday 24 January, 5:00 PM

## What you will learn
- useEffect and the component lifecycle
- Fetching data from an API
- Loading, error and empty states
- React Router (basic navigation)

## Assignment: Mbaza Topics Explorer
Build a React app that:

1. Fetches topics from `https://mbaza-topics.vercel.app/`
2. Displays them as cards (name + questionsCount)
3. Shows a loading spinner while fetching
4. Shows an error message if fetch fails
5. Shows "No topics found" if the list is empty
6. Clicking a card navigates to a detail page `/topics/:id` showing all fields

**Requirements:**
- Use useEffect for the fetch
- Handle all 3 states: loading / error / data
- Use React Router v6 for navigation
- Match the layout as closely as possible to Mbaza's design language

**Stretch goal:** Add a search bar that filters topics by name in real time

## How to submit
1. Branch: `week-03/your-name`
2. Add project to: `week-03-react-intermediate/your-name/`
3. PR must include a screen recording (Loom or GIF) showing navigation
