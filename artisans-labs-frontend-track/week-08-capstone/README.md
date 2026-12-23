# Week 8: Capstone
**Dates:** 24 February – 2 March 2027
**Submit by:** Sunday 2 March, 11:59 PM
**Labs this week:** 2

---

## Lab 1 — React Native: User Profile & Persistence
**Topic:** TextInput · Forms · AsyncStorage · expo-image-picker · KeyboardAvoidingView

### What you will learn
- Form handling with `TextInput` in React Native
- `AsyncStorage` for local data persistence
- `expo-image-picker` for camera and gallery access
- `KeyboardAvoidingView` for keyboard-aware layouts

### Assignment
Add a Profile screen to your Week 7 app:

1. A form with: Full name, Email, Bio (multiline `TextInput`)
2. A profile photo picker (camera or gallery via `expo-image-picker`)
3. A Save button that persists all fields to `AsyncStorage`
4. On app restart, saved data loads automatically
5. A Clear button that resets all fields and the photo

**Requirements:**
- Use `@react-native-async-storage/async-storage`
- Wrap the form in `KeyboardAvoidingView`
- Profile photo must display after selection
- Validate: name and email cannot be empty on Save

**Stretch goal:** Add a "Copy profile link" button that copies a formatted string to clipboard using `expo-clipboard`.

### How to submit
1. Branch: `week-08/lab-01/your-name`
2. Add project to: `week-08-capstone/lab-01/your-name/`
3. PR must include a screen recording: fill form → save → close app → reopen → data persists

---

## Lab 2 — Capstone: Full React Native App
**Topic:** Everything — APIs · Navigation · Context · TypeScript · AsyncStorage · Forms

### What you will build
A complete, polished React Native app that demonstrates everything from the 8 weeks.

### Requirements
Your app must include ALL of the following:

**Data:**
- At least one live API integration (Fake Store API or another real public API)
- `FlatList` with pull-to-refresh
- Loading, error, and empty states

**Navigation:**
- At least 3 screens with React Navigation
- Tab navigator OR drawer navigator (not just Stack)

**State:**
- At least one custom hook
- Context API for at least one piece of global state (theme or user preferences)

**Persistence:**
- `AsyncStorage` saving at least one user preference

**TypeScript:**
- Full TypeScript with zero `any` types

**Quality:**
- No console errors or warnings
- Works on Android (tested on a real device or emulator)
- A `README.md` in your project folder explaining what the app does

### Presentation (Friday 28 February)
15-minute live review with Audace:
- 5 min: walk through the code structure
- 5 min: live demo on your phone
- 5 min: Q&A — be ready to explain any line of code

### How to submit
1. Branch: `week-08/lab-02/your-name`
2. Add project to: `week-08-capstone/lab-02/your-name/`
3. PR must include a 2-minute Loom video walking through the app
