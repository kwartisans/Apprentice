# Week 7: React Native Features
**Dates:** 17 February – 23 February 2027
**Submit by:** Friday 21 February, 5:00 PM

## What you will learn
- TextInput and form handling
- AsyncStorage for local persistence
- expo-image-picker for camera/gallery
- Keyboard handling

## Assignment: User Profile Screen
Add a Profile screen to your app:

1. A form with: Full name, Email, Bio (multiline)
2. A profile photo picker (camera or gallery using expo-image-picker)
3. A Save button that persists all fields to AsyncStorage
4. On app restart, the saved data loads automatically
5. A Clear button that resets everything

**Requirements:**
- Use AsyncStorage (`@react-native-async-storage/async-storage`)
- Form must handle keyboard (use `KeyboardAvoidingView`)
- Profile photo must display after selection
- Validate: name and email cannot be empty on Save

**Stretch goal:** Add a "Copy profile link" button that copies a formatted string to clipboard using `expo-clipboard`

## How to submit
1. Branch: `week-07/your-name`
2. Update: `week-07-react-native-features/your-name/`
3. PR must include a screen recording showing: fill form → save → close app → reopen → data persists
