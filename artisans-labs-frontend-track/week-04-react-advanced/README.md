# Week 4: React Advanced
**Dates:** 27 January – 2 February 2027
**Submit by:** Friday 31 January, 5:00 PM

## What you will learn
- Context API for global state
- Custom hooks
- TypeScript basics in React
- Code refactoring

## Assignment: Refactor with TypeScript + Context
Take your Week 3 project and:

1. Convert all `.jsx` files to `.tsx`
2. Add TypeScript interfaces for all props and API response shapes
3. Move fetch logic into a custom hook: `useProducts()`
4. Add a theme context (light/dark) with a toggle button

**Requirements:**
- Zero TypeScript errors (`tsc --noEmit` must pass)
- `useProducts` hook must return: `{ data, loading, error, refetch }`
- Theme toggle must persist to localStorage
- No `any` types allowed

**Stretch goal:** Add a `useFetch<T>` generic hook that works for any API endpoint

## How to submit
1. Branch: `week-04/your-name`
2. Update your Week 3 folder or create: `week-04-react-advanced/your-name/`
3. PR must show `tsc --noEmit` output with 0 errors in the description
