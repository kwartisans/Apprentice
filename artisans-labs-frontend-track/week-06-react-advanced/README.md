# Week 6: React Advanced
**Dates:** 10 February – 16 February 2027
**Submit by:** Friday 14 February, 5:00 PM
**Prerequisite:** Week 5 PRs merged
**Labs this week:** 2

---

## Lab 1 — Advanced Dessert Shop: Hooks, Context & Performance
**Topic:** useReducer · Context API · Custom Hooks · useMemo · useCallback · TypeScript

### What you will learn
- `useReducer` for predictable state updates
- Context API to eliminate prop drilling
- `useMemo` and `useCallback` for performance optimisation
- Custom hooks to encapsulate logic
- Converting a React project to TypeScript

### Assignment
Refactor your Week 5 Dessert Shop using advanced React patterns:

**Task 1 — CartContext:**
- Create a `CartContext` with actions: `ADD_ITEM`, `REMOVE_ITEM`, `CLEAR_CART`
- Replace all prop drilling with `useContext`

**Task 2 — useReducer:**
- Replace `useState` in the cart with `useReducer`
- Each action must have a typed `type` and `payload`

**Task 3 — Persistence:**
- Save the cart to `localStorage` via `useEffect` on every cart change
- Reload the saved cart on first render

**Task 4 — Performance:**
- `useMemo` for the cart total calculation
- `useCallback` for event handler functions passed down to children

**Task 5 — Custom hooks:**
- `useCart()` — returns cart state and dispatch actions
- `useLocalStorage<T>()` — a generic hook for reading/writing `localStorage`

**Requirements:**
- Convert all `.jsx` files to `.tsx` with proper interfaces — zero `any` types
- `tsc --noEmit` must pass
- Cart state must survive a page refresh

**Stretch goal:** Add `React.memo` to `DessertCard` and confirm it prevents unnecessary re-renders.

### How to submit
1. Branch: `week-06/lab-01/your-name`
2. Add project to: `week-06-react-advanced/lab-01/your-name/`
3. PR description must include `tsc --noEmit` output showing 0 errors

---

## Lab 2 — Global State Management with Context API & Reducers
**Topic:** Context API · useReducer · Global State · Multi-route Apps

### What you will learn
- Designing a global state shape for a multi-entity app
- Dispatching typed actions from anywhere in the component tree
- Keeping state consistent across different routes
- Persisting global state to `localStorage`

### Assignment
Build a Kanban Board app with global state via Context + useReducer:

1. **Global context:** Boards, columns, and tasks as the main state entities
2. **Reducer actions:** Add/update/delete tasks; move tasks between columns; create/remove columns and boards
3. **Component integration:** `BoardView`, `TaskList`, and `TaskCard` read from and dispatch to the global context — zero prop drilling
4. **Persistence:** Save the full state to `localStorage` and reload on mount
5. **Routing:** Use React Router v6 — `/boards`, `/boards/:id`, `/boards/:id/tasks/:taskId`

**Requirements:**
- All state lives in the global context — no component-level `useState` for board/task data
- Immutable reducer updates (spread, not mutation)
- Zero TypeScript errors
- State must persist across page refreshes

**Stretch goal:** Add a light/dark theme toggle stored in the same global context.

### How to submit
1. Branch: `week-06/lab-02/your-name`
2. Add project to: `week-06-react-advanced/lab-02/your-name/`
3. PR must include a screen recording showing tasks being moved between columns and state surviving a refresh
