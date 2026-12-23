# Week 7: React Native
**Dates:** 17 February – 23 February 2027
**Submit by:** Friday 21 February, 5:00 PM
**Prerequisite:** Week 6 PRs merged
**Labs this week:** 2

---

## Lab 1 — React Native: Screen Clone & Navigation
**Topic:** Expo · View · Text · StyleSheet · React Navigation Stack · Flexbox

### What you will learn
- Expo project setup and structure
- Core components: `View`, `Text`, `Image`, `TouchableOpacity`
- `StyleSheet` and Flexbox in React Native
- React Navigation Stack navigator

### Assignment
Build a 2-screen React Native app using Expo:

**Screen 1 — Home:**
- App logo/name at the top
- A welcome message
- A "Browse Products" button that navigates to Screen 2

**Screen 2 — Products List:**
- A list of 5 hardcoded products (name, price, category)
- Each item shows a category badge
- A back button

**Requirements:**
- Use Expo (not bare React Native)
- React Navigation Stack navigator
- `StyleSheet` only — no Tailwind or NativeWind
- Must run on Android (tested with Expo Go)

**Stretch goal:** Add a simple bottom tab bar with Home and Products tabs.

### How to submit
1. Branch: `week-07/lab-01/your-name`
2. Add project to: `week-07-react-native/lab-01/your-name/`
3. PR must include a screenshot from Expo Go on a real device or emulator

---

## Lab 2 — React Native: FlatList & Live Data
**Topic:** fetch() in React Native · FlatList · ActivityIndicator · Pull-to-Refresh

### What you will learn
- `fetch()` in React Native
- `FlatList` for performant large lists
- `ActivityIndicator` for loading states
- Pull-to-refresh with `onRefresh` and `refreshing`
- Error and empty states in React Native

### Assignment
Extend your Lab 1 app with live data:

1. Replace hardcoded products with live data from `https://fakestoreapi.com/products`
2. Display them in a `FlatList` with pull-to-refresh
3. Show `ActivityIndicator` while fetching
4. Show an error message with a "Retry" button if the fetch fails
5. Show "No products" if the list is empty
6. Tapping a product navigates to a detail screen showing image, price, rating, and description

**Requirements:**
- `FlatList` with `keyExtractor` and `renderItem`
- Pull-to-refresh (`onRefresh` + `refreshing` props)
- All 3 states handled: loading / error / empty
- Detail screen shows the product image

**Stretch goal:** Add a search bar above the `FlatList` that filters by product name in real time.

### How to submit
1. Branch: `week-07/lab-02/your-name`
2. Add project to: `week-07-react-native/lab-02/your-name/`
3. PR must include a screen recording showing pull-to-refresh and the error state (turn off Wi-Fi to trigger it)
