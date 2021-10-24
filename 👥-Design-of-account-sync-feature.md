## Major components

- Account login via [Firebase Authentication](https://firebase.google.com/docs/auth)
- Document storage via [Firebase Cloud Firestore](https://firebase.google.com/docs/firestore)
- Separation of state into schedule data (list of schedule terms, schedule versions) and view state (current schedule term, current schedule version, light/dark mode)

### Separation of state & schedule data v2

- [x] Separate state into:
  - schedule data
  - UI state (not including light/dark mode since that is a separate local storage key)
    - This uses a new hook, `useLocalStorageNoSync`, which is based on https://usehooks.com/useLocalStorage. This does not sync changes across tabs, unlike `useLocalStorageState` (from https://github.com/astoilkov/use-local-storage-state), which is used in the schedule data.
- [x] Add schedule data v2:
  ```
  // Version 2 schedule data (2021-10-23)
  // ===================================
  //  - addition of unique keys for schedule versions
  //  - addition of createdAt fields for schedule versions
  //    to provide natural, reconcilable, sort order
  //  - removal of all `currentIndex` and `currentTerm` fields
  //    (instead to be stored in separate ui state)
  ```

### Account login: :heavy_check_mark: (for the most part)

- [x] Using Firebase UI Web for React: https://github.com/firebase/firebaseui-web-react
- [x] Goal: local state, upon first login it gets uploaded to Firebase
  - If logged out, local state remains
  - (need to add some sort of reconciliation functionality)
- [x] Add `AccountContext` to app that contains state of login, and is loaded under the `AppDataLoader`
- [x] Add UI to top right with auth state, and shift around items in the header to make room
- [x] Make the UI usable on mobile displays
- [x] Clean up app skeletons to not need each variant and instead change based on props
- [x] Add dark mode theming to email flow
- [ ] (future) Fix the tooltip upon copying CRNs to use a sane approach

#### Image: logged out

![logged out](https://i.imgur.com/Xulu596.png)

#### Image: logged in

![logged in](https://i.imgur.com/StArwsc.png)

#### Image: log in modal

![log in modal](https://i.imgur.com/uF0R61Q.png)

### Document storage

- [x] Use a single document-per-user's account data with the full JSON stored
- [x] Upon initial login, upload this
- [x] Any updates cause a write, transparently to the rest of the stack
- [x] Fix Firestore console warning
- [ ] (future) add production Firebase app, security
- [ ] (future) TODO disable firebase integration when running locally without credentials

#### Image: account sync working between browsers

![account sync working between browsers](https://i.imgur.com/jPsqks3.png)
