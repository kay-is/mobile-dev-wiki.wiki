- a splash image iPhone 5 in the right size before approval (TODO: add image)

- Remove black bars on iPhone X with a _storyboard_ splash screen (the default React-Native one)

- Prevent iPad installations with _HealthKit_ capabilities (via Xcode), they don't have to be used in the app.

- In-App Purchases
  - Sandbox
    - Only works on physical device
    - Create a new sandbox user in iTunes connect
      1. Logout any Apple-ID
      2. Open the app
      3. Try to buy something
      4. Login new created sandbox user
      5. Make purchase (won't work every time)
      6. Next test: goto _a._

- When one version was approved you can't upload another build for it, you need to change the version string.