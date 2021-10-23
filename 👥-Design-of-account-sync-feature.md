## Major components

- Account login via [Firebase Authentication](https://firebase.google.com/docs/auth)
- Document storage via [Firebase Cloud Firestore](https://firebase.google.com/docs/firestore)
- Separation of state into account data (list of schedule terms, schedule versions) and view state (current schedule term, current schedule version, light/dark mode)

### Separation of state

- Separate state into:
  - Account state
  - UI state (excl. light/dark mode)

### Account login

- Using Firebase UI Web for React: https://github.com/firebase/firebaseui-web-react
- Goal: local state, upon first login it gets uploaded to Firebase
  - If logged out, local state remains

### Document storage


