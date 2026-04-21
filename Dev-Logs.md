# 📓 Development Logs

### April 2026: UI Optimization
* **Issue**: Input fields were overlapping on mobile devices.
* **Solution**: Implemented a Media Query `@media (max-width: 600px)` to switch the `flex-direction` from `row` to `column`.
* **Result**: UI is now 100% responsive on iOS and Android.

### March 2026: Theme Implementation
* Added a persistent Dark Theme as the default state using `data-theme="dark"`.