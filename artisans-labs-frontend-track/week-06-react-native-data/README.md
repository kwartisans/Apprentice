# Week 6: React Native Data
**Dates:** 10 February – 16 February 2027
**Submit by:** Friday 14 February, 5:00 PM

## What you will learn
- fetch() in React Native
- FlatList for large lists
- Loading and error states in RN
- useEffect in React Native context

## Assignment: Product Store in React Native
Extend your Week 5 app:

1. Replace hardcoded products with live data from `https://fakestoreapi.com/products`
2. Display them in a FlatList with pull-to-refresh
3. Show a loading spinner (ActivityIndicator) while fetching
4. Show an error message with a "Retry" button if fetch fails
5. Show "No products" if the list is empty
6. Tapping a product navigates to a detail screen showing the image, price, rating and description

**Requirements:**
- FlatList with `keyExtractor` and `renderItem`
- Pull-to-refresh with `onRefresh` and `refreshing` props
- All 3 states handled: loading / error / empty
- Detail screen shows all fields from the API response

**Stretch goal:** Add a search bar above the FlatList that filters by product name in real time

## How to submit
1. Branch: `week-06/your-name`
2. Update: `week-06-react-native-data/your-name/`
3. PR must include a screen recording showing pull-to-refresh and error state (turn off Wi-Fi to test)
